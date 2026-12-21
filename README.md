[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://stand-with-ukraine.pp.ua)

A refined version of the original [EmbeddedResourceAccessGenerator](https://github.com/ChristophHornung/EmbeddedResourceGenerator) by [ChristophHornung](https://github.com/ChristophHornung)

## Recommended for new projects

Use [ProjectFiles](https://github.com/SimonCropp/ProjectFiles) for strongly typed access to embedded resources and files copied to the build output. It provides one package and organizes the generated API by directory. Check its SDK and C# requirements before migrating.

### Migrate to ProjectFiles

1. Remove the `Raffinert.EmbeddedResourceAccessGenerator`, `Raffinert.ContentItemAccessGenerator`, and `Raffinert.NoneItemAccessGenerator` references your project uses, then run `dotnet add package ProjectFiles`.
2. Keep your `EmbeddedResource` items and the `CopyToOutputDirectory` settings on your `Content` and `None` items. Rebuild to generate the `ProjectFiles` API.
3. Replace enum members with the corresponding properties under `ProjectFiles`. This example uses the assets from the quick start below.

   ```csharp
   using ProjectFilesGenerator;

   string text = await ProjectFiles.Assets.Messages.welcome_txt.ReadAllTextAsync();
   string path = ProjectFiles.Assets.settings_json.Path;
   string json = await ProjectFiles.Assets.settings_json.ReadAllTextAsync();
   ```

Replace `GetStream()` with `OpenRead()`. Copied file paths are relative to the output directory. Resolve them against `AppContext.BaseDirectory` if your app runs with a different working directory.

Migrate `GetMatches` and `[FromPattern]` call sites separately. Use an explicit list of generated properties for embedded fixtures, or enumerate copied files in the output directory. In xUnit, expose the resulting cases through `[MemberData]`.

## Quick start

Choose the generator that matches how your project includes the file:

| Package | MSBuild item | Generated API | Requirement |
| --- | --- | --- | --- |
| `Raffinert.EmbeddedResourceAccessGenerator` | `EmbeddedResource` | `EmbeddedResources` / `EmbeddedResource` | The file is compiled into the assembly. |
| `Raffinert.ContentItemAccessGenerator` | `Content` | `Contents` / `Content` | `CopyToOutputDirectory` is `Always` or `PreserveNewest`. |
| `Raffinert.NoneItemAccessGenerator` | `None` | `Nones` / `None` | `CopyToOutputDirectory` is `Always` or `PreserveNewest`. |

Install the package that corresponds to the item type:

```bash
dotnet add package Raffinert.EmbeddedResourceAccessGenerator
```

For example, declare an embedded resource:

```xml
<ItemGroup>
  <EmbeddedResource Include="Assets\Messages\welcome.txt" />
</ItemGroup>
```

After building, access it through the generated enum:

```csharp
string text = EmbeddedResource.Assets_Messages_welcome_txt.ReadAllText();
```

For files deployed beside the application, use `Content` (or `None`) and set an output-copy policy:

```xml
<ItemGroup>
  <Content Include="Assets\settings.json"
           CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

```csharp
string path = Content.Assets_settings_json.GetContentFilePath();
string json = Content.Assets_settings_json.ReadAllText();
```

> **Compatibility:** Remove the original `EmbeddedResourceAccessGenerator` before installing any generator from this repository.

## Project improvements

Improvements in the EmbeddedResourceAccessGenerator:

* Fixed a bug when the generator generates code for all AdditionalFiles, not EmbeddedResources only. This means that the original EmbeddedResourceAccessGenerator is incompatible with all three generators and must be removed before adding those generators.
* Removed properties from the EmbeddedResources class, because it's an anti-pattern to create disposable resources on every get property access.
* The GetReader method now creates the StreamReader with the option leaveOpen: false. It disposes the stream together with the StreamReader.
* Added synchronous and asynchronous extension methods ReadAllText, ReadAllTextAsync, ReadAllBytes, ReadAllBytesAsync.
* Added `GetMatches` method for filesystem globbing support (be careful - it supports only string literals).
* Added `[FromPattern]` xUnit attribute for use with the `[Theory]` attribute.
* Added `GetFileInfo` method to Content and None generators.

# EmbeddedResourceAccessGenerator
[![NuGet version (Raffinert.EmbeddedResourceAccessGenerator)](https://img.shields.io/nuget/v/Raffinert.EmbeddedResourceAccessGenerator.svg?style=flat-square)](https://www.nuget.org/packages/Raffinert.EmbeddedResourceAccessGenerator/)

The Raffinert.EmbeddedResourceAccessGenerator is a code generator to allow easy access to all
embedded resources.

## Usage
Get the nuget package [here](https://www.nuget.org/packages/Raffinert.EmbeddedResourceAccessGenerator).

After referencing the `Raffinert.EmbeddedResourceAccessGenerator` nuget the code generation will
automatically create a class `EmbeddedResources` in the root namespace of the project.

### Accessing Embedded Resources

E.g. for a `Test.txt` embedded resource in the `TestAsset` folder:

- Via enum access through the `EmbeddedResource` enum:

```csharp
// Via the generated extension methods on the enum
using Stream s = EmbeddedResource.TestAsset_Test_txt.GetStream();
using StreamReader sr = EmbeddedResource.TestAsset_Test_txt.GetReader();
string text = EmbeddedResource.TestAsset_Test_txt.ReadAllText();
string textAsync = await EmbeddedResource.TestAsset_Test_txt.ReadAllTextAsync(CancellationToken.None);
byte[] bytes = EmbeddedResource.TestAsset_Test_txt.ReadAllBytes();
byte[] bytesAsync = await EmbeddedResource.TestAsset_Test_txt.ReadAllBytesAsync(CancellationToken.None);
```

### Using `GetMatches` for Pattern Matching

```csharp
var matches = EmbeddedResources.GetMatches("**/*e?/*");
foreach (var resource in matches)
{
    Console.WriteLine(resource);
}
```


### xUnit integration

```csharp
[Theory]
[EmbeddedResources.FromPattern("**/*")]
public void PrintEmbeddedResource(EmbeddedResource file)
{
    testOutputHelper.WriteLine(file.ToString());
}
```


# ContentItemAccessGenerator
[![NuGet version (Raffinert.ContentItemAccessGenerator)](https://img.shields.io/nuget/v/Raffinert.ContentItemAccessGenerator.svg?style=flat-square)](https://www.nuget.org/packages/Raffinert.ContentItemAccessGenerator/)

The Raffinert.ContentItemAccessGenerator is a code generator to allow easy access to all
content files with **CopyToOutputDirectory attribute specified as Always or PreserveNewest**.

## Usage
Get the nuget package [here](https://www.nuget.org/packages/Raffinert.ContentItemAccessGenerator).

After referencing the `Raffinert.ContentItemAccessGenerator` nuget the code generation will
automatically create a class `Contents` in the root namespace of the project.

### Using `GetMatches` for Pattern Matching

```csharp
var matches = Contents.GetMatches("**/*?t/*");
foreach (var content in matches)
{
    Console.WriteLine(content);
}
```


### xUnit integration

```csharp
[Theory]
[Contents.FromPattern("**/cont*")]
public void PrintContentPath(Content file)
{
    testOutputHelper.WriteLine(file.GetContentFilePath());
}
```


# NoneItemAccessGenerator
[![NuGet version (Raffinert.NoneItemAccessGenerator)](https://img.shields.io/nuget/v/Raffinert.NoneItemAccessGenerator.svg?style=flat-square)](https://www.nuget.org/packages/Raffinert.NoneItemAccessGenerator/)

The Raffinert.NoneItemAccessGenerator is a code generator to allow easy access to all
none item files with **CopyToOutputDirectory attribute specified as Always or PreserveNewest**.

## Usage
Get the nuget package [here](https://www.nuget.org/packages/Raffinert.NoneItemAccessGenerator).

After referencing the `Raffinert.NoneItemAccessGenerator` nuget the code generation will
automatically create a class `Nones` in the root namespace of the project.

### Using `GetMatches` for Pattern Matching

```csharp
var matches = Nones.GetMatches("**/*");
foreach (var none in matches)
{
    Console.WriteLine(none);
}
```

### xUnit integration

```csharp
[Theory]
[Nones.FromPattern("**/*test.txt")]
public void PrintNonePath(None file)
{
    testOutputHelper.WriteLine(file.GetNoneFilePath());
}
```

## Motivation
Instead of using magic strings in the resource access code that may point to non-existent
resources, this generator guarantees resources to exist and code to not compile when they are
removed.

Grouping the resources via their path adds path-specific enums, e.g., to easily write tests
for all embedded resources in a subfolder.

Also, it saves quite a bit of typing effort.


## Filesystem Globbing Support

For pattern matching in `GetMatches` and `FromPattern` xUnit attribute, all three generators use embedded sources from 
the [DotNet.Glob](https://github.com/dazinator/DotNet.Glob) library, which is licensed under MIT.
