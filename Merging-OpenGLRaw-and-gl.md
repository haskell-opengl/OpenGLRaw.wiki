# Motivation
Currently there are 2 similar, but different Haskell packages available for the raw access to OpenGL, [OpenGLRaw](https://github.com/haskell-opengl/OpenGLRaw/) and [gl](https://github.com/ekmett/gl). While competition is good and healthy, especially in the Open Source world, the situation is a bit confusing for users: Which package should they use? And why should 2 different teams duplicate their effort for something functionally equivalent? To improve the situation, this proposal aims to merge those packages, basically making it possible to deprecate `gl` afterwards. The result will be a new version of `OpenGLRaw` containing "the best of both worlds", at the cost of not being backwards-compatible with neither `OpenGLRaw` nor `gl`. This is a price one has to pay to get a clean slate after a long time, and it's a small one considering the fact that previous versions are still available on Hackage.

# Differences and how to resolve them

## Haskell API
* `OpenGLRaw` exposes OpenGL tokens as plain old Haskell values, e.g. `gl_LINES = 0x0001` while `gl` uses bidirectional pattern synonyms, e.g. `pattern GL_LINES = 0x0001`. While it is a tiny bit more convenient to use and visually resembles the original OpenGL C API slightly more, the `PatternSynonyms` extension is only available in GHC >= 7.8.1 (released April 2014). _Proposal:_ This is a tough call, it’s basically backwards compatibility vs. ease of use. Perhaps we should use pattern synonyms?

[_Edward Kmett:_ the pattern synonyms were a very deliberate choice on the behalf of `gl`, because they can be used naked in pattern position. This can generate both more efficient and more readable code.]

[_Sven Panne:_ Using pattern synonyms and dropping support for GHC < 7.8 is fine with me. For people using an older GHC, Hackage still has the old OpenGLRaw versions and should find a build plan for them, so older stuff continues to work.]

* The types of the OpenGL tokes are slightly different, too: `OpenGLRaw` uses the more exact types from the OpenGL registry, i.e. one of `GLbitfield`, `GLenum`, `GLubyte`, `GLuint`, or `GLuint64`, while `gl` always uses `(Num a, Eq a) => a`. _Proposal:_ Use the more exact types, any kind of conversions should be explicit.

[_Edward Kmett:_ The main concern is where the spec gets sloppy and uses the same synonym at different types.]

[_Sven Panne:_ Looking at my OpenGL package there are not that many places where the spec is sloppy, but I could live with more general types, too. But then I would propose `(Integral a, Bits a) => a` for `bitmask` enums and `(Integral a) => a` for the rest.]

* `OpenGLRaw` has types per OpenGL version (see e.g. [Core45](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-Core45.html#g:1)), `gl` always exposes all of them (see [Types](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Types.html)). `OpenGLRaw`’s approach is following the spec more closely, e.g. `GLsizeiptr` is only mentioned in OpenGL >= 1.5. _Resolution:_ Use `OpenGLRaw`’s approach.

* The `gl` package exposes OpenGL ES APIs, too, but this is wrong for several reasons (_Proposal:_ Do not expose OpenGL ES stuff, this should live in a separate package):
  * The token values can be API-dependent, and there is actually one example of this: `GL_ACTIVE_PROGRAM_EXT` has the value 0x8259 under OpenGL ES 2, while it has the value 0x8B8D under OpenGL. While this was actually a specification glitch, it is out in the wild now and ignoring it doesn’t it make go away.
  * OpenGL versions of extensions can be completely unrelated to their OpenGL ES versions, see e.g. `GL_EXT_separate_shader_objects`.
  * API entry points for OpenGL ES have to be retrieved via EGL, while OpenGL entry points must be retrieved via GLX/WGL/…, i.e. window-system-specific ways. Perhaps in some bright future EGL will be the one and only way (see e.g. the [EGL_KHR_create_context](https://www.khronos.org/registry/egl/extensions/KHR/EGL_KHR_create_context.txt)) extension, but this is not the case at the moment.

[_Edward Kmett:_ I was actually in the process of going further in `gl` and starting to roll in WebGL support! So this may be a bit of a sticking point.]

[_Sven Panne:_ Until EGL unifies everything, offering both WebGL an "normal" OpenGL in a single package won't really work. The current EGL won't give you OpenGL-only entry points, and there is no guarantee that GLX/WGL/... will return the right entry points for WebGL. Annoying, but that's how it is today.]

* Extensions in `OpenGLRaw` come in 2 versions when needed (core and compatibility, see e.g. [VertexType2101010RevCore](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-ARB-VertexType2101010RevCore.html) and [VertexType2101010RevCompatibility](https://hackage.haskell.org/package/OpenGLRaw-2.5.3.0/docs/Graphics-Rendering-OpenGL-Raw-ARB-VertexType2101010RevCompatibility.html)), while `gl` ignores that distinction. _Proposal:_ Do it like `OpenGLRaw`, the OpenGL registry clearly makes it explicit that extensions are profile-dependent in general.

[_Edward Kmett:_ My only objection to being more anal retentive here is that it means that the easy checks mentioned below that you want to remove, that I want to keep become much harder.]

[_Sven Panne_: Part of the whole effort _is_ to be a bit pedantic, otherwise one could offer `Compatibility45` only (basically the union of all things "OpenGL") and be done with it. Furthermore, the simple checks are far too simple IMHO and deny reality. Furthermore, we can still offer the easy checks: Just implement the check in the (e.g.) core version and re-export it in the compatibility version.]

* `OpenGLRaw` exposes `GLhalf` as a synonym for `CUShort`, while `gl` depends on the `half` package’s `Half` type. This is very handy, but it will add another dependency. Nevertheless, it’s only a small package with few common language extensions. _Proposal:_ Use `Half`.
* `gl` exposes [extensions](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Internal-Proc.html#v:extensions) and various related values like [gl_EXT_cull_vertex](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Ext-EXT-CullVertex.html#v:gl_EXT_cull_vertex). The problem is that the set of supported extensions is context-dependent in general, so their types are wrong: They must live in the `IO` monad. The `OpenGLRaw` package doesn’t have this functionality exposed directly, but the `OpenGL` package has, see [StringQueries](https://github.com/haskell-opengl/OpenGL/blob/master/src/Graphics/Rendering/OpenGL/GL/StringQueries.hs). _Proposal:_ Expose the list of extensions and a query for a specific extension with the right type directly in the raw layer.

[_Edward Kmett:_ This was actually a conscious design decision in `gl` forced by actually using the library in the wild. Common code for `gl` sets up the OpenGL universe once at the top of the program, but then you often have code that picks what to do based on these flags. Removing these flags or exiling them to IO means that this pattern doesn't work and code that has to vary its behavior on the presence or absence of different flags becomes much much uglier.]

[_Sven Panne:_ Granted, the interface offered by `gl` is more convenient, but it is wrong in general. If you have code deciding what to do depending on the available extensions, it has to live in the `IO` monad. At some point you have to use `IO` anyway (otherwise nothing will be rendered), so I doubt that requiring `IO` is a problem in practice. My point is: I don't want to oversimplify things, making general stuff impossible just for the sake of simple programs and demos.]

[_Edward Kmett:_ Let me put it this way. You're making a cut here at the wrong thing. If you want multiple contexts in the same program then the entire enterprise we have here is flawed! The entire package we have right now only works if you only ever load up an OpenGL context once and use it. 

To get an environment that works with multiple OpenGL contexts e.g. starting up a core profile, then tearing it down and starting up a compatibility profile, you need entirely separate memoization of all of the functions for every OpenGL context, because if you try to deference _ANY_ opengl operation while in the wrong context we'll memoize an error, and there is no guarantee that if we shutdown the context and start another that we'd get the same thing at all for _anything_ we memoize.

So unless you want the entire API to be IO (.... -> IO ()) you are stuck with some sort of state in your deferencing of OpenGL. We're already thoroughly compromised on this front. There is nothing new about these extensions. If you try to use any of our OpenGL operations before the GL context is up and running you destroy it forever.

The difference is that there is a heck of a lot of utility in being able to write code that looks like

foo | gl_AMD_occlusion_query_event = ...

because once that flag is statically known it can start forwarding through, and we can share the rather convoluted set up of the set of extensions once when it is first forced upon us, and which users otherwise [get wrong constantly](https://github.com/ekmett/gl/issues/11).

Otherwise you are asking every user of the package to come up with their own ad hoc mechanism to half memoize what extensions are available to them, and forcing them to pass that around as some form of environment. This complicates the user experience and gives no real additional safety in the presence of multiple contexts due to the issues above.]

[_Sven Panne:_ The OpenGL entry points returned by `glXGetProcAddress`, `eglGetProcAddress`, `dlsym`, and `NSAddressOfSymbol` _are_ context-independent, only `wglGetProcAddress` on Windows (surprise! :wink:) is an exception: The entry points retrieved via it are unique per pixel format, but are otherwise context-independent in practice, too (otherwise there would be no way to retrieve `wgl` extensions, see the corresponding [OpenGL Wiki entry](https://www.opengl.org/wiki/Load_OpenGL_Functions). Hopefully all this insanity will be cleaned up in the future, there is already a new [ABI proposal](https://github.com/aritger/linux-opengl-abi-proposal) on the way. Perhaps we end up with `eglGetProcAddress` only, let's see...

I still think that the convenience argument is bogus. The body of `foo` in your example is probably in the `IO` monad anyway. Furthermore, threading around some kind of environment through your rendering code is perfectly normal in non-toy programs, even swapping out whole parts of your rendering engine depending on the available extensions. But anyway, I won't fight too hard for this, let's hear the opinions from other people, too. Finally, one could add something like `getExtensions :: IO (Set String)` in addition to `extensions :: Set String`, too, so the library user can choose.]

## Module names

* The module prefix used by `OpenGLRaw` is `Graphics.Rendering.OpenGL.Raw`, while `gl` uses the shorter `Graphics.GL`. `OpenGLRaw`’s prefix is overly long and dates back many years, to a time when there was consensus that this might be a good idea. Nowadays `gl`’s choice looks much saner. Nevertheless, it’s desirable to distinguish the raw binding from any higher-level packages building on it, like `OpenGL`. _Proposal:_ Use `Graphics.GL.Raw` as the prefix.

[_Edward Kmett:_ We went with the overly terse name because of a limitation in building haddocks on Windows not being able to handle anything longer than the very short names we took. I have no particular objection there.]

[_Sven Panne:_ Hopefully we will get a GHC 7.10.3 out, which will be able to use command files, so thing would be fine again regardless of the name length.]

* `gl` uses an additional `Ext` level below `Graphics.GL` for modules containing extensions, but this is superfluous and only makes things more verbose. The extensions are already grouped by their vendor IDs, which form their own sub-namespaces. _Proposal:_ Simply drop `Ext`.

[_Edward Kmett:_ Ext was chosen to keep the names for Standard, etc. from mixing in between a bunch of extensions]

[_Sven Panne:_ I don't really have a strong opinion here, although I still think that `Ext` is superfluous and that `Graphics.GL.Ext.EXT.Foo` looks like a hiccup. :wink:]

* `OpenGLRaw` uses the module name `VersionXY` for OpenGL versions without profiles, while `gl` uses `StandardXY`. _Proposal:_ Use `VersionXY`, it’s more consistent with the OpenGL CPP defines. (no strong preference, though)
* Although formally OpenGL 3.2 introduced the notion of profiles, the OpenGL registry already does it for 3.0 and 3.1, too. `OpenGLRaw` follows the registry, while `gl` does not. The differences are small, though, only `GL_INDEX`, `GL_TEXTURE_LUMINANCE_TYPE`, and `GL_TEXTURE_INTENSITY_TYPE`. _Resolution:_ Follow the registry.

## Haddock Documentation
* `OpenGLRaw` links to all possible man page versions of an API entry, while `gl` only links to the latest one, compare e.g. the documentation for `glCreateProgram` in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glCreateProgram) and in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glCreateProgram). Note that the latest man page might document stuff which is not supported in previous versions and therefore it can be quite misleading. The documentation for an entity is always the same, regardless of the version. This is caused by the fact that the various modules basically consist of re-exports only, which is necessary to mix versions and extensions. _Resolution:_ Use `OpenGLRaw`’s man page links, so the user can choose the right one.

* `OpenGLRaw` documents each parameter directly in the signature, while `gl` does it in a more separated way, compare e.g. the documentation for `glGetDebugMessageLog` in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Compatibility43.html#v:glGetDebugMessageLog) and in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core43.html#v:glGetDebugMessageLog). The former way avoids the mental matching of parameters and their corresponding documentation and is more direct. _Resolution:_ Use `OpenGLRaw`’s way of parameter documentation.

* `gl` repeatedly expands enumerant groups in the documentation, while `OpenGLRaw` just mentions the group names, compare e.g. the documentation for `glGetTexLevelParameterfv` in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glGetTexLevelParameterfv) and in [OpenGLRaw](https://hackage.haskell.org/package/OpenGLRaw-2.5.2.1/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glGetTexLevelParameterfv). The problem with enumerant groups in the registry is that they are highly incomplete, inconsistent and poorly maintained, but most importantly: They should better depend on the OpenGL version, which they don’t, so mentioning the individual enumerants is wrong and misleading in general (OpenGL versions both remove and add tokens/functions). Nevertheless, people seem to like it. _Resolution:_ Change the group names into links to separately documented enumerant groups, getting rid of the duplication and visual overload. A new version of OpenGL containing that change is already on Hackage, compare e.g. the documentation for `glGetTexLevelParameterfv` in [gl](https://hackage.haskell.org/package/gl-0.7.7/docs/Graphics-GL-Core32.html#v:glGetTexLevelParameterfv) and in [OpenGLRaw](http://haddock.stackage.org/nightly-2015-09-19/OpenGLRaw-2.5.4.0/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glGetTexLevelParameterfv) (The [Hackage docs](https://hackage.haskell.org/package/OpenGLRaw-2.5.4.0/docs/Graphics-Rendering-OpenGL-Raw-Core32.html#v:glGetTexLevelParameterfv) are broken due to a buggy Haddock version). Note that the alias computation for enumerants still needs some love, but it's basically working, and it's something not in `gl`.

## Internals

The differences are not really relevant for users of the package, they are just here for reference.
* Both `OpenGLRaw` and `gl` generate most of the binding from the XML API description from the OpenGL registry. `OpenGLRaw` has the resulting Haskell files checked in, while `gl` dynamically generates them during build time. Having the generated files checked in removes the need to build various XML-related packages, so it’s more convenient and faster for people just wanting to use OpenGL. Furthermore, when the OpenGL registry has changed, one has to look at the generated files anyway: The cabal file needs an update, perhaps needing some kind of version bump. Note that `gl` ships the build artifacts, too, but the library user nevertheless needs several (useless) `hxt`-related packages. _Resolution:_ Continue to check in the generated files.

* `OpenGLRaw` uses a git submodule for an OpenGL registry mirror to get `gl.xml`, while `gl` uses a checked-in version. _Resolution:_ Use a git submodule, it’s a bit more explicit. Perhaps a note in the README about the git magic involved might be nice.

# Acknowledgement
Thanks to Edward Kmett and Gabríel Arthúr Pétursson for their work on `gl`, thereby urging me to do things I would have been too lazy to do otherwise... :wink: