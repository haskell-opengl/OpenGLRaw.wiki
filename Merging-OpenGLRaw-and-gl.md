# Motivation
Currently there are 2 similar, but different Haskell packages available for the raw access to OpenGL, [OpenGLRaw](https://github.com/haskell-opengl/OpenGLRaw/) and [gl](https://github.com/ekmett/gl). While competition is good and healthy, especially in the Open Source world, the situation is a bit confusing for users: Which package should they use? And why should 2 different teams duplicate their effort for something functionally equivalent? To improve the situation, this proposal aims to merge those packages, basically making it possible to deprecate `gl` afterwards. The result will be a new version of `OpenGLRaw` containing "the best of both worlds", at the cost of not being backwards-compatible with neither `OpenGLRaw` nor `gl`. This is a price one has to pay to get a clean slate after a long time, and it's a small one considering the fact that previous versions are still available on Hackage.

# Differences and how to resolve them

## Haskell API
* `OpenGLRaw` exposes OpenGL tokens as plain old Haskell values, e.g. `gl_LINES = 0x0001` while `gl` uses bidirectional pattern synonyms, e.g. `pattern GL_LINES = 0x0001`. While it is a tiny bit more convenient to use and visually resembles the original OpenGL C API slightly more, the `PatternSynonyms` extension is only available in GHC >= 7.8.1 (released April 2014). _Proposal:_ This is a tough call, it’s basically backwards compatibility vs. ease of use. Perhaps we should use pattern synonyms?

[Edward Kmett: the pattern synonyms were a very deliberate choice on the behalf of `gl`, because they can be used naked in pattern position. This can generate both more efficient and more readable code.]

* The types of the OpenGL tokes are slightly different, too: `OpenGLRaw` uses the more exact types from the OpenGL registry, i.e. one of `GLbitfield`, `GLenum`, `GLubyte`, `GLuint`, or `GLuint64`, while `gl` always uses `(Num a, Eq a) => a`. _Proposal:_ Use the more exact types, any kind of conversions should be explicit.

[Edward Kmett: The main concern is where the spec gets sloppy and uses the same synonym at different types.]

* `OpenGLRaw` has types per OpenGL version (see e.g. [Core45](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-Core45.html#g:1)), `gl` always exposes all of them (see [Types](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Types.html)). `OpenGLRaw`’s approach is following the spec more closely, e.g. `GLsizeiptr` is only mentioned in OpenGL >= 1.5. _Proposal:_ Use `OpenGLRaw`’s approach.

[Edward Kmett: No objection.]

* The `gl` package exposes OpenGL ES APIs, too, but this is wrong for several reasons (_Proposal:_ Do not expose OpenGL ES stuff, this should live in a separate package):
  * The token values can be API-dependent, and there is actually one example of this: `GL_ACTIVE_PROGRAM_EXT` has the value 0x8259 under OpenGL ES 2, while it has the value 0x8B8D under OpenGL. While this was actually a specification glitch, it is out in the wild now and ignoring it doesn’t it make go away.
  * OpenGL versions of extensions can be completely unrelated to their OpenGL ES versions, see e.g. `GL_EXT_separate_shader_objects`.
  * API entry points for OpenGL ES have to be retrieved via EGL, while OpenGL entry points must be retrieved via GLX/WGL/…, i.e. window-system-specific ways. Perhaps in some bright future EGL will be the one and only way (see e.g. the [EGL_KHR_create_context](https://www.khronos.org/registry/egl/extensions/KHR/EGL_KHR_create_context.txt)) extension, but this is not the case at the moment.

[Edward Kmett: I was actually in the process of going further in `gl` and starting to roll in WebGL support! So this may be a bit of a sticking point.]

* Extensions in `OpenGLRaw` come in 2 versions when needed (core and compatibility, see e.g. [VertexType2101010RevCore](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-ARB-VertexType2101010RevCore.html) and [VertexType2101010RevCompatibility](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-ARB-VertexType2101010RevCompatibility.html)), while `gl` ignores that distinction. _Proposal:_ Do it like `OpenGLRaw`, the OpenGL registry clearly makes it explicit that extensions are profile-dependent in general.

[Edward Kmett: My only objection to being more anal retentive here is that it means that the easy checks mentioned below that you want to remove, that I want to keep become much harder.]

* `OpenGLRaw` exposes `GLhalf` as a synonym for `CUShort`, while `gl` depends on the `half` package’s `Half` type. This is very handy, but it will add another dependency. Nevertheless, it’s only a small package with few common language extensions. _Proposal:_ Use `Half`.
* `gl` exposes [extensions](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Internal-Proc.html#v:extensions) and various related values like [gl_EXT_cull_vertex](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Ext-EXT-CullVertex.html#v:gl_EXT_cull_vertex). The problem is that the set of supported extensions is context-dependent in general, so their types are wrong: They must live in the `IO` monad. The `OpenGLRaw` package doesn’t have this functionality exposed directly, but the `OpenGL` package has, see [StringQueries](https://github.com/haskell-opengl/OpenGL/blob/master/src/Graphics/Rendering/OpenGL/GL/StringQueries.hs). _Proposal:_ Expose the list of extensions and a query for a specific extension with the right type directly in the raw layer.

[Edward Kmett: This was actually a conscious design decision in `gl` forced by actually using the library in the wild. Common code for `gl` sets up the OpenGL universe once at the top of the program, but then you often have code that picks what to do based on these flags. Removing these flags or exiling them to IO means that this pattern doesn't work and code that has to vary its behavior on the presence or absence of different flags becomes much much uglier.]


## Module names

* The module prefix used by `OpenGLRaw` is `Graphics.Rendering.OpenGL.Raw`, while `gl` uses the shorter `Graphics.GL`. `OpenGLRaw`’s prefix is overly long and dates back many years, to a time when there was consensus that this might be a good idea. Nowadays `gl`’s choice looks much saner. Nevertheless, it’s desirable to distinguish the raw binding from any higher-level packages building on it, like `OpenGL`. _Proposal:_ Use `Graphics.GL.Raw` as the prefix.

[Edward Kmett: We went with the overly terse name because of a limitation in building haddocks on Windows not being able to handle anything longer than the very short names we took. I have no particular objection there.]

* `gl` uses an additional `Ext` level below `Graphics.GL` for modules containing extensions, but this is superfluous and only makes things more verbose. The extensions are already grouped by their vendor IDs, which form their own sub-namespaces. _Proposal:_ Simply drop `Ext`.

[Edward Kmett: Ext was chosen to keep the names for Standard, etc. from mixing in between a bunch of extensions]

* `OpenGLRaw` uses the module name `VersionXY` for OpenGL versions without profiles, while `gl` uses `StandardXY`. _Proposal:_ Use `VersionXY`, it’s more consistent with the OpenGL CPP defines. (no strong preference, though)
* Although formally OpenGL 3.2 introduced the notion of profiles, the OpenGL registry already does it for 3.0 and 3.1, too. `OpenGLRaw` follows the registry, while `gl` does not. The differences are small, though, only `GL_INDEX`, `GL_TEXTURE_LUMINANCE_TYPE`, and `GL_TEXTURE_INTENSITY_TYPE`. _Proposal:_ Follow the registry.

[Edward Kmett: No particular objection]

## Haddock Documentation
* `OpenGLRaw` links to all possible man page versions of an API entry, while `gl` only links to the latest one, compare e.g. the documentation for `glCreateProgram` in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glCreateProgram) and in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glCreateProgram). Note that the latest man page might document stuff which is not supported in previous versions and therefore it can be quite misleading. The documentation for an entity is always the same, regardless of the version. This is caused by the fact that the various modules basically consist of re-exports only, which is necessary to mix versions and extensions. _Proposal:_ Use `OpenGLRaw`’s man page links, so the user can choose the right one.

[Edward Kmett: No objection]

* `OpenGLRaw` documents each parameter directly in the signature, while `gl` does it in a more separated way, compare e.g. the documentation for `glGetDebugMessageLog` in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Compatibility43.html#v:glGetDebugMessageLog) and in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core43.html#v:glGetDebugMessageLog). The former way avoids the mental matching of parameters and their corresponding documentation and is more direct. _Proposal:_ Use `OpenGLRaw`’s way of parameter documentation.

[Edward Kmett: No objection]

* `gl` repeatedly expands enumerant groups in the documentation, while `OpenGLRaw` just mentions the group names, compare e.g. the documentation for `glGetTexLevelParameterfv` in [gl] (https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glGetTexLevelParameterfv) and in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glGetTexLevelParameterfv). The problem with enumerant groups in the registry is that they are highly incomplete, and much more importantly: They should better depend on the OpenGL version, which they don’t, so mentioning the individual enumerants is wrong and misleading in general (OpenGL versions both remove and add tokens/functions). _Proposal:_ Mention only the group names, just like `OpenGLRaw`, the information in the OpenGL registry is relatively useless and broken.

[Edward Kmett: I actually would break the other way on this one. The expansions are one of the things I receive the most happy comments from users about. Right now users are confronted with an opaque enumerant group and have no way to proceed at all unless they are intimiately familiar with the API. This was a very conscious decision on the behalf of `gl`.]

## Internals

The differences are not really relevant for users of the package, they are just here for reference.
* Both `OpenGLRaw` and `gl` generate most of the binding from the XML API description from the OpenGL registry. `OpenGLRaw` has the resulting Haskell files checked in, while `gl` dynamically generates them during build time. Having the generated files checked in removes the need to build various XML-related packages, so it’s more convenient and faster for people just wanting to use OpenGL. Furthermore, when the OpenGL registry has changed, one has to look at the generated files anyway: The cabal file needs an update, perhaps needing some kind of version bump. _Proposal:_ Continue to check in the generated files.

[Edward Kmett: I have no real objection there. Note: We technically do ship our build artifacts in `gl`, just directly in the autogen folder.]

* `OpenGLRaw` uses a git submodule for an OpenGL registry mirror to get `gl.xml`, while `gl` uses a checked-in version. _Proposal:_ Use a git submodule, it’s a bit more explicit.

[Edward Kmett: I confess I'm not a huge fan of git submodules, I can never remember the workflow, but I don't care enough to fight about it.]

# Acknowledgement
Thanks to Edward Kmett and Gabríel Arthúr Pétursson for their work on `gl`, thereby urging me to do things I would have been too lazy to do otherwise... :wink:
