#  1. TO create new project
>> `dotnet new webapi -n folder_name`

>> In View HTML is Stored (.cshtml)
>> In wwwroot Folder css & js stored
>> In Data folder we can create database context class to interact with database
>> In Models folder we can create model classes to represent data
>> In Controllers folder we can create controller classes to handle HTTP requests, we call services logic here
>> In Services folder we can create service classes to handle business logic (Contain business logic and data processing, reusable across controllers.)
>> Properties Folder contain launchSettings.json (to configure how the application is launched)

# 2. Why a namespace?
>> `A namespace is a way to organize code and prevent naming conflicts in larger projects. It allows you to group related classes, interfaces, and functions together under a common name, making it easier to manage and maintain the codebase.`
>> `It makes your code easier to organize and readable.`
>>`It prevents name conflicts when two classes have the same name but live in different parts of your project`

# 3. Why a class for each file?
>> `A class for each file promotes modularity, reusability, and maintainability in code. It allows developers to encapsulate related functionality and data within a single unit, making it easier to understand and manage.`

# 4. Why use get and set instead of public fields
>> `Using get and set accessors instead of public fields provides better control over how data is accessed and modified. It allows for encapsulation, validation, and the ability to change the internal implementation without affecting external code that uses the class.`
>> `get and set in C# properties allow reading and writing class data while keeping it encapsulated. { get; set; } , So validation can be added during setting a value.`

| Syntax                                       | Purpose                                       |
| -------------------------------------------- | --------------------------------------------- |
| `{ get; set; }`                              | Automatic property for reading/writing values |
| `{ get; private set; }`                      | Readable outside, writable only inside class  |


# 5. Primary Key & Foreign Key in Entity Framework
>>
```csharp
[Key]                // Marks Id as primary key explicitly
public int Id { get; set; }
```

```csharp   
    // Foreign key
    public int UserId { get; set; }  

    // Navigation property
    [ForeignKey("UserId")]
    public User? User { get; set; }

```

⭐# 6. What is IActionResult? What are its types?
>> `IActionResult is an interface in ASP.NET Core that represents the result of an action method in a controller.`
>>` It allows for flexibility in returning different types of responses, such as views, JSON data, or status codes.`

| IActionResult Type        | Description                                      |
|--------------------------|--------------------------------------------------|
| Ok()                     | Returns a 200 OK response with optional data     |
| NotFound()               | Returns a 404 Not Found response                 |
| BadRequest()             | Returns a 400 Bad Request response               |
| Created()                | Returns a 201 Created response with resource URI |
| NoContent()              | Returns a 204 No Content response                |

# 6.1 When to use IActionResult vs specific return types?
>> `Use IActionResult when you need flexibility in the response type, such as returning different status codes or content types based on conditions.`
>> `Use specific return types (like string, int, or custom objects) when the action method consistently returns a single type of data without varying response types.`

# 6.1.1 Differenc between IActionResult and ActionResult<T>?
>> `IActionResult is a non-generic interface that represents the result of an action method, allowing for various response types.`
>> `ActionResult<T> is a generic class that combines the functionality of IActionResult with a specific return type T, enabling you to return both a specific data type and various HTTP status codes.`

# 6.2 What are Action Results in ASP.NET Core?
>> `Action Results in ASP.NET Core are classes that implement the IActionResult interface and represent the outcome of an action method in a controller.`
>>

⭐# 6.2 What are the different types of Action Results in ASP.NET Core?
>> `Different types of Action Results in ASP.NET Core include:`
| Action Result Type       | Description                                      |
|--------------------------|--------------------------------------------------|
| ViewResult               | Renders a view as HTML                            |
| JsonResult               | Returns JSON-formatted data                      |
| RedirectResult           | Redirects to a specified URL                      |
| FileResult               | Returns a file to the client                      |
| ContentResult            | Returns plain text or other content types         |

# 7. What is Interface ?
>> `An interface in C# is a contract that defines a set of methods, properties, events, or indexers that a class must implement.`

# 8. What is Dependency Injection?
>> `Dependency Injection (DI) is a design pattern used to implement Inversion of Control (IoC) where the control of creating and managing dependencies is transferred from the class itself to an external component or framework.`
>> `It promotes loose coupling, easier testing, and better maintainability of code by allowing dependencies to be injected into a class rather than being hard-coded within it.`

⭐# 9.  Action Parameters in ASP.NET Core. And Types of Action Parameters
>> `Action parameters are the inputs that an action method in a controller can accept. These parameters can be used to capture data from the incoming HTTP request, such as query strings, route data, form data, or JSON payloads.`
>> `Types of Action Parameters:`
| Action Parameter Type    | Description                                      |
|--------------------------|--------------------------------------------------|
| Query String Parameters  | Captured from the URL query string  (api/todos/search?name=milk → name = "milk"        |
| Route Parameters         | Captured from the URL route           ( /api/todos/5 → id = 5  | (public IActionResult SearchTodos(string? name)
| Form Data Parameters     | Captured from form submissions               |([FromForm] IFormFile file
| Body Parameters          | Captured from the request body (e.g., JSON)  (public IActionResult CreateTodo([FromBody] Todos newTodo)


 # 10. What is Razor?
>> `Razor is a markup syntax to create dynamic web pages. It allows developers to write C# code in HTML using simple syntax, enabling the generation of dynamic content on the server side before sending it to the client's browser.`
>> `File Extension is .cshtml`
>> `Use @ for C# code in HTML`
>> `We can also use conditional statements and loops  in Razor views to control the rendering of HTML based on data or logic.`
```html
 @foreach (var todo in Model)
    {
        <li>
            @todo.Name
                @if (todo.Completed)
                {
                    <span class="completed">- Completed ✅</span>
                }
                else
                {
                    <span class="pending">- Pending ⏳</span>
                }
        </li>
    }
```

@page: `Automatically makes the page routable.`
@model: `Give access of model class to access property`   `@Model gives access to object passed from the controller.`
@using: `Lets you import namespaces in the Razor view/page.`
asp-for :` is a Razor Tag Helper that binds HTML elements to model properties. It automatically sets attributes like name and id`
asp-controller:`It tells the Razor engine which controller the link or form should point to.`
asp-action : 

⭐# 11. What is Entity Framework ?
>> `It is and ORM(Object Relational Mapper), that allow developer to interact with database using C# code insted of writing complex SQL queries.`
two different approaches in Entity Framework
[ Code-first Approache
[ Database-first Approache
```js //(package to add for EF)
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.Tools
```
⭐\\ Note :`Scaffold-DbContext in Entity Framework Core, and it’s used in Database-First approach to generate models and DbContext from an existing database.`


# 12. DbContext Class
>> `A DbContext class is the main bridge between your C# code and the database.`It use EntityFrameworkCore

# 13 . Tilde (~) Symbol in ASP.NET Core
>> `Represents the root of the web application.`

⭐# 14. Where css is stored ? How to use css files?
>> `In wwwroot folder`
>>  `Link in _Layout.cshtml (global)`
>> `You use   @section Styles  when you want CSS only for that single view.`

#  15. DbSet<TodoItem>todo.
>> `To create a table in database for TodoItem model class.`

# 16. DB Connection ;
>> `In appsettings.json file`
```csharp
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=your-supabase-host.supabase.co;Port=5432;Database=postgres;Username=postgres;Password=YOUR_SUPABASE_DB_PASSWORD;Pooling=true;Trust Server Certificate=true"
  }
}
```

⭐# 17. what is builder & app?
>>`builder is an object that helps you configure your application BEFORE it starts running.`
>> `app is an object that represents your running application AFTER it has been configured.`

# 18. IEnumerable<T>
>> `IEnumerable<T> is an interface in C# that represents a read-only collection of items that can be iterated using foreach.`

# 19. Authentication in ASP.NET Core
>>  `Use Use ASP.NET Core Default JWT Authentication, configure JWT authentication in Program.cs.`

⭐# 20. generic class
>>`A generic class is a class that is defined with a type parameter <T>.`
>> `It allows you to create classes that can work with any data type while providing type safety.`
```csharp
public class Box<T>
{
    public T Value { get; set; }
}
```
```csharp
Box<int> b1 = new Box<int>();
Box<string> b2 = new Box<string>();
```

⭐# 21. ASP.NET Core Full Form
>> `Active Server Pages .NET Core`

⭐# 22. C# compiled or runtime?
>> `C# is a compiled language. but it runs with the help of a runtime (CLR (Common Language Runtime ()).`
Your C# code is first compiled into:-> IL (Intermediate Language) -> JIT (Just-In-Time) Compiler converts IL → machine code at runtime.

>> `C# is a compiled language that compiles to Intermediate Language (IL). At runtime, the CLR uses Just-In-Time (JIT) compilation to convert IL to machine code and execute it.`   

⭐# 23. Major Components of the .NET Framework
[1. CLR(Common Language Runtime) : `CLR is the runtime environment that executes .NET applications`
[2. BCL (Base Class Library) :`BCL is the set of reusable classes that help us avoid writing common functionality from scratch`
[3. CTS (Common Type System) : `CTS defines how data types are declared, used, and managed in the .NET Framework.`
[4. CLS (Common Language Specification) : `CLS ensures that code written in one .NET language can be used in another.`
[5. FCL (Framework Class Library) : `FCL is a comprehensive collection of reusable classes, interfaces, and value types that provide a wide range of functionalities for .NET applications.`

# 24 . EXE vs DLL
>> `An EXE(Executable File) is a executable file that can run independently`
>> `while DLL(Dynamic Link Library) is a reusable library that contains code but cannot run on its own.`

# 25. What is CTS?
>> `It is a rule according which data should declare and used in the code.`

# 26. What is CLS?
>> `“It is a set of rules that allow different .NET languages to work together.”` 
>> `CLS stands for Common Language Specification. It is a set of rules that ensures all .NET languages can work together.`

# 27. What is JIT?
>> `JIT is Just In Time Compiler that use CLR ( Common Language Runtime) to convert IL (Intermediate Language) code into machine code at runtime.`

# 28. difference between managed and unmanaged code?
>> Code that runs under the supervision of the CLR   ,   Required .Net Framework
>> Code that runs directly on the OS without CLR     ,   Not Required .Net Framework

# 29. What is MSIL?
>> `MSIL stands for Microsoft Intermediate Language. Same as IL (Intermediate Language). 

# 30. What is Garbage Collection?
>> `Garbage Collection (GC) is an automatic memory management feature in .NET that helps reclaim memory occupied by objects that are no longer in use.`
>> `Garbage collector frees the unused code objects in the memory.`

⭐# 31. Assembly in .NET
>>`An assembly is a compiled code library (EXE or DLL) in .NET that contains IL(Intermediate Language) code, metadata, manifest, and resources.`
[1. Private Assembly : `Used by a single application and stored in the application's directory.`
[2. Shared Assembly : `Can be used by multiple applications and stored in the Global Assembly Cache (GAC).`


# 32. ASP vs AP.NET
| Feature          | ASP              | ASP.NET                              |
| ---------------- | ---------------- | ------------------------------------ |
| Execution        | Interpreted      | Compiled                             |
| Language         | VBScript/JScript | C#, VB.NET, F#                       |
| Performance      | Slower           | Faster                               |
| Architecture     | Procedural       | Object-Oriented, MVC/Web API         |
| Error Handling   | Weak             | Strong (try/catch, debugging)        |
| State Management | Limited          | Built-in (Session, Cache, ViewState) |

# 33. What is the order of the events in a page life cycle?
Page_PreInit
Page_Init
Page_InitComplete
Page_PreLoad
Page_Load
Page_LoadComplete
Page_PreRender
Render


------------------------------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------------------------------
 # What is the difference between ref and out keywords? in c#
Passes a variable by reference.
The variable must be initialized before passing it to the method.

also, passes variable as ref
Not required to be initialized before passing to the method.

>>A property in C# is a class member that provides controlled access to private fields using get and set accessors.” {get; set;}

>>const is a compile-time constant that cannot change and is static by default, while readonly can be assigned at runtime in a constructor and is immutable afterward.”

>>A jagged array is an array of arrays in C#.

>>“CopyTo() copies elements into an existing array, while Clone() creates a new array with the same elements.”

>>is checks if an object is of a certain type, while as safely casts it to that type returning null if it fails.”

>> A tuple is a data structure that can store multiple values in a single object.

>>“An indexer in C# allows objects to be accessed like arrays,

>>Abstract class
Partial class
Sealed class
Static class

>>An extension method allows you to add new methods to an existing class,

>>A partial class allows a single class to be split across multiple files.

>>Early binding resolves method calls at compile time and is faster, while late binding resolves them at runtime and is more flexible.”

>>“Reflection in C# allows a program to inspect and manipulate its own metadata at runtime, including types, methods, and properties.”

>>LINQ (Language Integrated Query) is a feature in C# that allows querying of data from different sources

>>A virtual method is a method in a base class that can be overridden in derived classes to provide custom behavior.