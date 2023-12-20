## Scripts stop generating

(The below only applies to versions before 3.2)

You will most likely see a message like this in the build

> Script generation skipped: generation in progress

If so, it means the tool hard crashed or something while generating the scripts and is now stuck. In the `obj` folder of the (most likely) web project that references the NuGet package, look for a `scriptGenLock` file and delete it. This file is generated before build and deleted after build so the MsBuild task doesn't have to duplicate the work of the extension in the case that you have both installed.

## Scripts don't contain documentation from referenced projects
If you have the following:
- 2 projects, A and B
- Project A references B
- Project A references the TypeRight package
- You try to extract a class from project B in `ScriptObjects`

Then it is possible that the class from project B will not have documentation extracted along with it.  If this is important to you, you need to make sure the project generates the documentation file:
```xml
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <!-- If you would like to now ignore the warnings generated due to no docs on public members -->
  <NoWarn>{other warnings you are already ignoring};CS1591</NoWarn>
</PropertyGroup>
```
