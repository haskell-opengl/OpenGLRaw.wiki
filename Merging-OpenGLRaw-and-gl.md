# Motivation
Currently there are 2 similar, but different Haskell packages available for the raw access to OpenGL, [OpenGLRaw](https://github.com/haskell-opengl/OpenGLRaw/) and [gl](https://github.com/ekmett/gl). While competition is good and healthy, especially in the Open Source world, the situation is a bit confusing for users: Which package should they use? And why should 2 different teams duplicate their effort for something functionally equivalent? To improve the situation, this proposal aims to merge those packages, basically making it possible to deprecate `gl` afterwards. The result will be a new version of `OpenGLRaw` containing "the best of both worlds", at the cost of not being backwards-compatible with neither `OpenGLRaw` nor `gl`. This is a price one has to pay to get a clean slate after a long time, and it's a small one considering the fact that previous versions are still available on Hackage.

# Differences and how to resolve them

## Haskell API

* `OpenGLRaw` maps C's `void*` to polymorphic pointers like `Ptr a`, while `gl` maps them to the more restrictive `Ptr ()`. _Resolution:_ Use polymorphic pointers, there is already an [issue](https://github.com/ekmett/gl/issues/2) for `gl` to do exactly this.

* The types of the OpenGL tokes are slightly different, too: `OpenGLRaw` uses the more exact types from the OpenGL registry, i.e. one of `GLbitfield`, `GLenum`, `GLubyte`, `GLuint`, or `GLuint64`, while `gl` always uses `(Num a, Eq a) => a`. OpenGL is actually a bit sloppy regarding its types, but the generality provided by `Num` doesn't help: A survey of the uses of `fromIntegral` in the `OpenGL` package shows that basically all conversions are either due to the type of the value returned by some `glGetFOO` or by an impedance mismatch between OpenGL's types and `Int` (forced by some other library). In both cases, the more liberal type of the tokens wouldn't have helped. _Resolution:_ Use the more exact types, any kind of conversions should be explicit.
* `OpenGLRaw` has types per OpenGL version (see e.g. [Core45](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-Core45.html#g:1)), `gl` always exposes all of them (see [Types](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Types.html)). `OpenGLRaw`’s approach is following the spec more closely, e.g. `GLsizeiptr` is only mentioned in OpenGL >= 1.5. _Resolution:_ Use `OpenGLRaw`’s approach.
* The `gl` package exposes OpenGL ES APIs, too, but this is wrong for several reasons (_Proposal:_ Do not expose OpenGL ES stuff, this should live in a separate package):
  * The token values can be API-dependent, and there is actually one example of this: `GL_ACTIVE_PROGRAM_EXT` has the value 0x8259 under OpenGL ES 2, while it has the value 0x8B8D under OpenGL. While this was actually a specification glitch, it is out in the wild now and ignoring it doesn’t it make go away.
  * OpenGL versions of extensions can be completely unrelated to their OpenGL ES versions, see e.g. `GL_EXT_separate_shader_objects`.
  * API entry points for OpenGL ES have to be retrieved via EGL, while OpenGL entry points must be retrieved via GLX/WGL/…, i.e. window-system-specific ways. Perhaps in some bright future EGL will be the one and only way (see e.g. the [EGL_KHR_create_context](https://www.khronos.org/registry/egl/extensions/KHR/EGL_KHR_create_context.txt)) extension, but this is not the case at the moment.

[_Edward Kmett:_ I was actually in the process of going further in `gl` and starting to roll in WebGL support! So this may be a bit of a sticking point.]

[_Sven Panne:_ Until EGL unifies everything, offering both WebGL an "normal" OpenGL in a single package won't really work. The current EGL won't give you OpenGL-only entry points, and there is no guarantee that GLX/WGL/... will return the right entry points for WebGL. Annoying, but that's how it is today.]

* Extensions in `OpenGLRaw` come in 2 versions when needed (core and compatibility, see e.g. [VertexType2101010RevCore](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-ARB-VertexType2101010RevCore.html) and [VertexType2101010RevCompatibility](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-ARB-VertexType2101010RevCompatibility.html)), while `gl` ignores that distinction. _Resolution:_ Do it like `OpenGLRaw`, the OpenGL registry clearly makes it explicit that extensions are profile-dependent in general.

* The top-level module in `gl` exports only the latest core profile, while the corresponding module in `OpenGLRaw` exports the latest compatibility profile plus all extensions. _Resolution:_ Do it like `OpenGLRaw` it will probably break less stuff and it will probably be more stable API-wise.

## Module names

* `gl` uses an additional `Ext` level below `Graphics.GL` for modules containing extensions, but this is superfluous and only makes things more verbose. The extensions are already grouped by their vendor IDs, which form their own sub-namespaces. _Resolution:_ Simply drop `Ext`.

* `OpenGLRaw` uses the module name `VersionXY` for OpenGL versions without profiles, while `gl` uses `StandardXY`. _Proposal:_ Use `VersionXY`, it’s more consistent with the OpenGL CPP defines.

* Although formally OpenGL 3.2 introduced the notion of profiles, the OpenGL registry already does it for 3.0 and 3.1, too. `OpenGLRaw` follows the registry, while `gl` does not. The differences are small, though, only `GL_INDEX`, `GL_TEXTURE_LUMINANCE_TYPE`, and `GL_TEXTURE_INTENSITY_TYPE`. _Resolution:_ Follow the registry.

## Haddock Documentation
* `OpenGLRaw` links to all possible man page versions of an API entry, while `gl` only links to the latest one, compare e.g. the documentation for `glCreateProgram` in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glCreateProgram) and in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glCreateProgram). Note that the latest man page might document stuff which is not supported in previous versions and therefore it can be quite misleading. The documentation for an entity is always the same, regardless of the version. This is caused by the fact that the various modules basically consist of re-exports only, which is necessary to mix versions and extensions. _Resolution:_ Use `OpenGLRaw`’s man page links, so the user can choose the right one.

* `OpenGLRaw` documents each parameter directly in the signature, while `gl` does it in a more separated way, compare e.g. the documentation for `glGetDebugMessageLog` in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Compatibility43.html#v:glGetDebugMessageLog) and in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core43.html#v:glGetDebugMessageLog). The former way avoids the mental matching of parameters and their corresponding documentation and is more direct. _Resolution:_ Use `OpenGLRaw`’s way of parameter documentation.

* `gl` repeatedly expands enumerant groups in the documentation, while `OpenGLRaw` just mentions the group names, compare e.g. the documentation for `glGetTexLevelParameterfv` in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glGetTexLevelParameterfv) and in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glGetTexLevelParameterfv). The problem with enumerant groups in the registry is that they are highly incomplete, inconsistent and poorly maintained, but most importantly: They should better depend on the OpenGL version, which they don’t, so mentioning the individual enumerants is wrong and misleading in general (OpenGL versions both remove and add tokens/functions). Nevertheless, people seem to like it. _Resolution:_ Change the group names into links to separately documented enumerant groups (grouping together aliases), getting rid of the duplication and visual overload.

## Internals

The differences are not really relevant for users of the package, they are just here for reference.
* Both `OpenGLRaw` and `gl` generate most of the binding from the XML API description from the OpenGL registry. `OpenGLRaw` has the resulting Haskell files checked in, while `gl` dynamically generates them during build time. Having the generated files checked in removes the need to build various XML-related packages, so it’s more convenient and faster for people just wanting to use OpenGL. Furthermore, when the OpenGL registry has changed, one has to look at the generated files anyway: The cabal file needs an update, perhaps needing some kind of version bump. Note that `gl` ships the build artifacts, too, but the library user nevertheless needs several (useless) `hxt`-related packages. _Resolution:_ Continue to check in the generated files.

* `OpenGLRaw` uses a git submodule for an OpenGL registry mirror to get `gl.xml`, while `gl` uses a checked-in version. _Resolution:_ Use a git submodule, it’s a bit more explicit. Perhaps a note in the README about the git magic involved might be nice.

# Acknowledgement
Thanks to Edward Kmett and Gabríel Arthúr Pétursson for their work on `gl`, thereby urging me to do things I would have been too lazy to do otherwise... :wink: