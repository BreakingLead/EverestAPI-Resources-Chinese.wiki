# Known Issues
These are some code features and techniques that may seem useful for code mods, but that can cause various issues if used (usually related to cross-platform compatibility).

## [`readonly struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct#readonly-struct)
The `readonly` modifier can be added to `struct` definitions to mark them as immutable.  
**This crashes on MacOS for unknown reasons.**

Marking individual members of a `struct` as `readonly` is fine however.

## [`IntPtr` "base.base." hack](https://stackoverflow.com/a/32562464)
This is a hacky way to call a "base base method", for use in `override` methods where skipping the direct `base.` method call is desired. (f.e. when inheriting from a vanilla class).  
**This crashes on MacOS for unknown reasons.**

The recommended practice is to make use of the `MonoModLinkTo` attribute as shown [here](https://github.com/EverestAPI/ExampleMod/blob/8c0b712816d3e9423862cd1a0edf2ded48f7b9c6/Examples/ExtendingVanilla.cs#L21-L30)

## [`dynamic`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/types/using-type-dynamic)
The `dynamic` type can be used to bypass static type checking, which is useful for accessing private types and members.  
**This crashes on unix because it is not supported by [mono](https://www.mono-project.com/)**

Use [`DynamicData`](Making-Code-Mods#accessing-private-fieldspropertiesmethods) or [Reflection](https://docs.microsoft.com/en-us/dotnet/framework/reflection-and-codedom/reflection) instead.

## [`DynamicData`](https://github.com/MonoMod/MonoMod/blob/master/MonoMod.Utils/DynamicData.cs) on [`struct`](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/struct) with getters
Creating a `DynamicData` instance with a struct containing getters/properties will throw a `System.InvalidProgramException` on mono, this might be a [MonoMod bug](https://github.com/MonoMod/MonoMod/issues/84).

Until it gets fixed, you need to use [reflection](https://learn.microsoft.com/en-us/dotnet/api/system.reflection) to access the members.

Just Don't Use Them™

## Tuple Deconstruction

The tuple deconstruction syntax `(int a, int b) = (1, 2);`, including when used to deconstruct tuples of values in loops, **crashes on mono**.
Instead, retrieve the tuple's members individually.