# Motivation
Currently there are 2 similar, but different Haskell packages for the raw access to OpenGL, [OpenGLRaw](https://github.com/haskell-opengl/OpenGLRaw/) and [gl](https://github.com/ekmett/gl). While competition is good and healthy, especially in the Open Source world, the situation is a bit confusing for users: Which package should they use? And why should 2 different teams duplicate their effort for something functionally equivalent? To improve the situation, this proposal aims to merge those packages, basically deprecating `gl` afterwards. The result will be a new version of OpenGLRaw containing "the best of both worlds", at the cost of not being backwards-compatible with neither `OpenGLRaw` nor `gl`. This is a price one has to pay to get a clean slate after a long time, and it's a small one considering the fact that previous versions are still available on Hackage.

# Differences

