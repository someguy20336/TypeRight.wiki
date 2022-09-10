## Scripts stop generating

You will most likely see a message like this in the build

> Script generation skipped: generation in progress

If so, it means the tool hard crashed or something while generating the scripts and is now stuck. In the `obj` folder of the (most likely) web project that references the NuGet package, look for a `scriptGenLock` file and delete it. This file is generated before build and deleted after build so the MsBuild task doesn't have to duplicate the work of the extension in the case that you have both installed.