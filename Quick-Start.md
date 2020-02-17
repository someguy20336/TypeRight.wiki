1. Find ["TypeRight" in Nuget](https://www.nuget.org/packages/TypeRight) and install it (generally to the web project, but it could be for any)
2. (Optional) If you haven't already, install the [VS Extension](https://marketplace.visualstudio.com/items?itemName=someguy20336.TypeRight) for a better experience.  This extension is not required for the whole thing to work, but it does add some benefits.
   - Better script generating performance since it integrates directly with the Visual Studio data model
   - Some helper commands to install the package, generate scripts on demand, and add the config file
   - Down the road, this extension may become more useful... but that is TBD
3. Add or update the typeRightConfig.json file in the root of your Web Project.  Default recommended configuration is located in the [configuration](../Configuration) section of the wiki.
4. Add the `ScriptObject` attribute to any classes or interfaces you want to extract to a TypeScript file
   - If you aren't a fan of polluting your classes with attributes, you can use the assembly attribute `ScriptObjectsAttribute` to provide a list of types to extract.  Example: `[assembly: ScriptObjects(typeof(Class1), typeof(Class2), ...)]`
5. Add the `ScriptEnum` attribute to any enums you want to extract to a TypeScript file (or use the `ScriptObjects ` attribute)
6. Add the `ScriptAction` attribute to any Controller Actions (methods) that you want to extract to TypeScript files.
   - Make sure you have some fetch wrappers defined ([Example](https://github.com/someguy20336/TypeRight/wiki/Configuration#recommended-configuration))
7. Build the project.  The following TypeScript files will now be created
   - One containing all the classes, interfaces, and enums output to the location specified in the **serverObjectsResultFilepath** config option (default "./Scripts/ServerObjects.ts")
   - One for each controller with extracted actions. The output path follows the pattern `<project Root>\Scripts\<Controller Name>\<Controller Name>Actions.ts`
