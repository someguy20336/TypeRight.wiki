Since all of the `ScriptObject`s and `ScriptEnum`s will be objects that you are passing back and forth between web service calls, it would make sense to strongly type those web service, too.  Currently, TypeRight only works with MVC actions.  To create a script for MVC Actions, add the `ScriptAction` attribute to the method call.  The output for these types of scripts will by default be:


## Configuring your fetch function

### Fetch Config

And example fetch config might be:

```json
"fetchConfig": {
  "filePath": "./Scripts/CallServiceStuff.ts",
  "name": "fetchWrapper",
  "returnType": "Promise<$returnType$>",
  "parameters": [
    "requestMethod",
    "url",
    "body",
    {
  	  "name": "abort",
  	  "type": "AbortSignal",
  	  "optional": true
    }
  ]
}
```

That configuration would be for a function that looks like this:
```typescript
export function fetchWrapper<T>(httpMethod: string, url: string, body: any, abortSignal: AbortSignal): Promise<T> { /* ... */ }
```

### (Deprecated) Action config
Let's take a look at an example.  First, say I have this configuration for "actionConfig"

```JSON
...
"actionConfig": [{
	"fetchFunctionName": "callPost",
	"fetchFilePath": "./Scripts/CallServiceStuff.ts",
	"parameters": [
		{
			"name": "abort",
			"type": "AbortSignal",
			"optional": true
		}
	],
	"returnType": "Promise<$returnType$>",
	"imports": null,
        "method": "default"
}]
...
```


And say we have this controller:

```C#

public class MyDefaultController : Controller 
{
  public ActionResult Index() 
  {
    // Do things
  }
  
  [ScriptAction]
  public JsonResult GetSomeData(RequestModel request)
  {
    // Do things
    
    return Json(new MySecondClass())
  }
}

```

Assuming `RequestModel` and `MySecondClass` have been attributed with `ScriptObject`, the resulting TypeScript will look something like this:

```TypeScript

export function GetSomeData(request: RequestModel, abort?: AbortSignal): Promise<MySecondClass> {
      return callPost("/MyDefault/GetSomeData", request, abort);
}

```

Now here is where the configuration comes into play.  

- The parameters of the method are configurable.  Here, I added the AbortSignal parameter.  At a minimum, your ```fetchFunctionName``` must begin with  (url: string, data: any, ...)
  - The url you get will be in the form: `/<Controller Name>/<Action Name>`.  If you use Areas, it will be `/<Area Name>/<Controller Name>/<Action>`. If you use use the `RouteAttribute`, it will use the route template specified (see below). These routes will have query parameters when applicable.
  - The data you get will be a dictionary of keys (parameter names) and values
- The return type is configurable.  Here, my ```callPost``` method returns a promise object for the result object.

## Action Return Types
You will notice that the return type of the function will automatically pull the return type of the endpoint call in C# code.  It does this by:
- Finding the first return statement
- If the return statement is the function "Json(...)", it will pull the type from the first parameter
- Otherwise, it is whatever the return type of the method is
  - `ActionResult<T>` will use `T`
  - `Task<T>` will use `T`.  If `T` is `ActionResult<T2>`, `T2` is used

## Script Output
By default, your controllers will create scripts following this convention:

`<project Root>\Scripts\<Controller Name>\<Controller Name>Actions.ts`

You can change that with `ScriptOutput`.  The path in `ScriptOutput` is **relative to the controller**.

```csharp
[ScriptOutput("..\..\Scripts\CustomOutput.ts")]
public class SomeController { /* ... */ }
```

## Routes
The Route attribute is only (currently) supported on the Controller level.  For example, if you specify this route:

```C#
[Route("api/[controller]")]
public class TestController {
```
The resulting actions will be generated with a URL similar to this:

`fetch("/api/Test/Action",...)`

Actions will append onto the route defined by the controller for any route template defined in an `Http[Verb]` attribute.  So given the following class:

```C#
[Route("api/[controller]")]
public class TestController {

[HttpGet("thing/{thingId}/otherthing")]
public string GetOtherThingForThing(string thingId) { ... }
...

}
```

Will generate the following fetch (where thingId is passed in as a parameter to the function):
`fetch("/api/Test/thing/${thingId}/otherthing")`

Currently, if you are using ApiControllers, you MUST define the routes via the verb attributes.  This tool does not do all the route matching MVC does, so the more explicit you are, the better.  So in short:
 - Define the base route on the controller level
 - Complete the route via the Http Verb attribute on the action

## Parameter binding
Currently, only `FromBodyAttribute` and `FromQueryAttribute` are supported (`FromRoute` is implicitly supported when the value shows up in the template).  **For best results, use these attributes**, as the tool doesn't quite fully emulate model binding in ASP.NET Core.

This example action (for the controller above in the Routes section):

`public string TestAction([FromQuery] string id, [FromBody] MyModel model)`

Will create a script that looks like this:
```TypeScript
export function TestAction(id: string, model: MyModel): void {
	fetch(`/api/Test/TestAction?id=${id}`, model);
}

```

## ActionResult<T>
For ApiControllers, it is common to have a result of `ActionResult<T>`.  This tool will use `T` as the output type in the API call.  If `T` is a type included in your extracted types, it will identify and import it.  For example, this:

```C#
// Code

[ScriptAction]
public ActionResult<string> DoThing()
{
   return "hey";
}

[ScriptAction]
public ActionResult<MyExtractedType> DoThing()
{
   // thing
}

// More Code
```

will generate this:
```TypeScript
export function DoThing(): Promise<string> {
	// Fetch 
}

export function DoThing(): Promise<MyExtractedType> {
	// Fetch 
}

```

## Query Parameters

The query params setting will append some query parameters to every request.  This can be helpful if you have something you need with every request (such as an API version or api token).

Examples:

Just a string
```json
{
   "queryParams": "param1=val&param2=val2"
}
```

Will generate this:
```TypeScript
export function TestAction(): void {
	fetch(`/api/Test/TestAction?param1=val1&param2=val2}`);
}

```

An object:
```json
{
   "queryParams": {
      "param1": "val1",
      "param2": "val2"
   }
}
```

Will generate this
```TypeScript
export function TestAction(): void {
	fetch(`/api/Test/TestAction?param1=val1&param2=val2}`);
}

```

## Api Versioning
Api Versioning using the standard [Microsoft library](https://github.com/microsoft/aspnet-api-versioning) can be done in one of two ways:

- Using query parameters to add the `api-version` query parameter to every request
- Url Routing
  - If the token `{v:apiVersion}` is found in the url (really just the `:apiVersion` constraint), it will be replaced with the last `ApiVersion` attribute
  - `MapToVersion` is not currently supported

## Overriding parameter types
(Available in v1.2.0)

Given the following action:

```csharp

public string DoThing([FromQuery, ModelBinder(typeof(ConvertToIntBinder))] int val) 
{
   // do things
}
```

In some cases, a parameter may logically be a `string` or an `int`, but using some ASP.NET Core Model Binding magic, all input is converted to an int.  Previously, the action would generate in typescript as a `number`, but that wouldn't capture the fact that it could be a `string`:

```typescript
export function DoThing(val: number) { }
```

To override this type or specify multiple types, use the new `ScriptParamTypesAttribute` on the parameter:
```csharp

public string DoThing(
   [FromQuery, ModelBinder(typeof(ConvertToIntBinder)), ScriptParamTypes(typeof(int), typeof(string))] int val
) 
{
   // do things
}
```

Will result in:
```typescript
export function DoThing(val: number | string) { }
```

## Action Names
Two things affect the name of the generated action:

- `nameCasingConverter` will control whether an action is generated in camel case or not by default
- `ScriptAction` has a named parameter for overriding with a custom name

Example: given that `nameCasingConverter` option is `camel`, the following:
```csharp

public ActionResult GetThing() { /* ... */ }

[ScriptAction(Name = "OverrideName")]
public ActionResult GetOtherThing() { /* ... */ }

```

Generates this:
```typescript

export function getThing() { /* ... */ }

export function overrideName() { /* ... */ }
```