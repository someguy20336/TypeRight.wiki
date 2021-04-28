# Configuration

In order to properly function, a config file must exist in the web csproj root directory named "typeRightConfig.json". The schema will be added to the JSON file if you create it from the extension (right click project >> Add Config File).  If you created the file manually, you can add the `$schema` property to your json file with the link to the raw schema. It is located under `/src/TypeRight.Core/Configuration` (example below).

It is recommended that you use the schema for the version you are on.  The extension has a convenient option for upgrading the `typeRightConfig.json` file if the schema is out of date.  You can do this by right clicking the `typeRightConfig.json` file >> TypeRight >> Upgrade Config action.

For example, if you were on version 1.1, your schema url will look like `https://raw.githubusercontent.com/someguy20336/TypeRight/v1.1.0/src/TypeRight.Core/Configuration/typeRightConfig-schema.json`

Starting in version 1.3, your schema url will look like (with the "tool" namespace): `https://raw.githubusercontent.com/someguy20336/TypeRight/tool/v1.3.0/src/TypeRight.Core/Configuration/typeRightConfig-schema.json`

## Recommended configuration
This is the recommended simplest configuration for ASP.NET Core projects using version 0.12 or above:

```JSONC
{
    // This schema is used for intellisense in visual studio
    "$schema": "https://raw.githubusercontent.com/someguy20336/TypeRight/tool/v1.3.0/TypeRight.Core/Configuration/typeRightConfig-schema.json",
    // set to "true" to enable script generation, or false to disable it
    "enabled": boolean,
    // The relative path from the csproj to the default objects result path
    "serverObjectsResultFilepath": string,
    // Configure a single fetch wrapper function
    "fetchConfig": {
        // The name of the function (i.e. "fetchWrapper")
        "name": string,
        // The relative filepath from the csproj to the typescript file containing this function.
        "filePath": string,
        // The return type of the function. Typically "Promise<$returnType$>"
        "returnType": string,
        // This would be used to append any additional imports that otherwise wouldn't automatically be added (i.e. your return type)
        "imports": [
            {
                // The array of items to import.  For example ["MyClass", "myFunction", ... ]
                items: string[],
                // The relative filepath from the csproj to the file containing these items
                path: string
            }
        ],
        // This defines the parameters to your fetch function
        // Three built in types are "url", "body", and "requestMethod"
        // Otherwise, define an object with a { "name": string, "type": string, "optional": boolean }
	"parameters": [
             // see comment above
        ]
    },


    // This is being deprecated as of v1.3.0
    // It is used to configure your fetch function for different HTTP request methods, meaning one fetch wrapper per method.
    // This kind of sucks, hence deprecation
    "actionConfigurations": [
        {
            // The name of the method
	    "fetchFunctionName": string,
            // relative file path to the typescrtip file with this function
	    "fetchFilePath": string,
            // Any extra parameter for the action, appended to the default parameters
            "parameters": [
                "name": string,
                "type": string,
                "optional: boolean
            ],
            // The return type of the fetch function, typically "Promise<$returnType$>"
	    "returnType": string,
            // Any additional imports that may be required from the return type or additional parameters
	    "imports": [
                {
                    // The array of items to import.  For example ["MyClass", "myFunction", ... ]
                    items: string[],
                    // The relative filepath from the csproj to the file containing these items
                    path: string
                }
            ],
            // The request method to use ("POST", "GET", "DELETE", etc) or "default"
	    "method": string
        },	
    ]
}
```

The action configuration depends on you writing some wrappers around fetch/ajax/etc.  Here are some examples:

```TypeScript
export function callPost<T>(url: string, data: any): Promise<T> {

	return new Promise<T>((resolve, reject) => {
		fetch(url, {
			method: "POST",
			headers: {
				"Content-Type": "application/json; charset=utf-8",
			},
			body: JSON.stringify(data),
		}).then((resp) => {

			if (resp.ok) {
				resp.json().then(val => {
					resolve(val);
				});
			} else {
				reject();
			}

		}).catch(reason => {
			reject();
		});
	});
}

export function callGet<T>(url: string): Promise<T> {
	return new Promise<T>((resolve, reject) => {
		fetch(url, {
			method: "GET"
		}).then((resp) => {

			if (resp.ok) {
				resp.json().then(val => {
					resolve(val);
				});
			} else {
				reject();
			}

		}).catch(reason => {
			reject();
		});
	});
}
```

The configuration for these would be:
```JSONC
{
	// ...
	"actionConfigurations": [
		{
			"fetchFunctionName": "callPost",
			"fetchFilePath": "RELATIVE PATH TO THIS TYEPSCRIPT FILE",
			"parameters": [],
			"returnType": "Promise<$returnType$>",
			"imports": null,
			"method": "default"
		},
		{
			"fetchFunctionName": "callGet",
			"fetchFilePath": "RELATIVE PATH TO THIS TYEPSCRIPT FILE",
			"parameters": [],
			"returnType": "Promise<$returnType$>",
			"imports": null,
			"method": "get"
		}	
	]
}
```

## Configuration properties

| Option   | Type | Applies to version | Description|
|----------|------|-------|-----------|
|enabled   |boolean | [1.0.0,) | a boolean flag for whether script generation is enabled |
| baseUrl | string | [1.1.0,) | The base URL for your site.  This is useful only in the case that you are running your site as an IIS sub application.  This URL will be appended to the beginning of every controller action.  For example, if you publish a site under an IIS subfolder of `api`, but don't include `api` at the beginning of every route, this setting will be of use. |
| queryParams | object or string | [1.1.0,) | Query parameters to add to every request.  [See the controller actions page](https://github.com/someguy20336/TypeRight/wiki/Extracting-Controller-Actions#query-parameters) for example |
| propNameCasingConverter | `camel` or `none` | [1.2.0,) | Set to `camel` to use camel casing for property names.  Default is `none`, which doesn't change casing at all.  In all cases, `JsonPropertyName` or `JsonProperty` will override the name. |
|serverObjectsResultFilepath | string |[1.0.0,) | The relative path (from the perspective of the csproj root) to which the classes, interfaces, and enums should be printed out to.  By default, this value is "./Scripts/ServerObjects.ts" |
|actionConfigurations| Array of ActionConfiguration | [1.0.0,) | (Note: this describes version 0.9.0) This is an array of "Action Configuration" object (below).  You can add multiple configurations, but you should have (at most) one for each request method (Get, Post) and you should also specify the default |
|~~modelBindingType~~ | "singleParam", "multiparam" | [0.0.0 , 1.0.0] | The type of model binding to use.  This affects how the MVC method is invoked in the autogenerated script.  The options are described below |

Action Configuration

| Name | Type | Description |
|----- | ------- | ------- |
|fetchFunctionName | string | The name of the function that will be fetching data for you.  The first two parameters must be a string url and your data (as an object), but the rest of the parameters can be configured via the `parameters` property.  |
|fetchFilePath| string | The relative path to the file that contains your `fetchFunctionName` |
|parameters | Array of objects| This is an array of optional additional parameters you want to pass to your fetch function.  The objects have 3 properties: `name`, `type` (the string type of the parameter), and `optional` (boolean) |
|returnType| string | The optional return type of the auto-generated routine.  Default is `void`.  It has a replaceable token of `$returnType$` to sub in the return type of the MVC action  This should probably match the return type of your fetch function.  For example, you might return a Promise from your fetch function, so you could put a value of `Promise<$returnType$>` in this property |
|imports | Array of objects | This optional property allows you to add some more imports that might be required for your parameters or return types.  Each object has the following properties: `items` (string array of the names of the items ot import), `useAlias` (set to true to have an alias assigned for you - i.e. `import * as alias from X`), and `path` (relative path to the file).|
|method | "get", "post", "put", "default" | This is the request method for this action configuration. |

### Model Binding Types:
**NOTE**: This feature will not be included in v1.0.0 as "singleParam" really seems to be the recommended approach.

- singleParam - Use this if your POST web methods will consist of a single parameter marked with `FromBody`.  This is the recommended approach and is the method that is officially supported by default in ASP.NET Core MVC ([see documentation](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/model-binding?view=aspnetcore-2.1))
  - Example: `public IActionResult DoSomething([FromBody] DoSomethingModel model)`
- multiParam - Use this if your POST web methods consist of several parameters that need to be deserialized from JSON.  Apparently this worked before (possibly old ASP.NET), but isn't natively supported by .NET Core.
    - Example: `public ActionResult DoSomething(int a, SomeClass b, bool flag)` 
