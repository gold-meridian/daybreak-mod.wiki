**DAYBREAK** makes heavy use of several fundamental concepts which are detailed here. The important ones are well-established programming concepts, and this wiki is not designed to teach you programming.

## Disposable Scopes

> [!TIP]
> See the [Microsoft Learn article on `using` statements](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using).

DAYBREAK many utilities (namely related to rendering) which enforce their APIs through scoped contexts. To achieve these, we make use of `IDisposable` objects within `using` statements. This allows us to reliably perform initialization in the object's constructor (including impure mutations of outside state) and deinitialization in a `Dispose` method which will be called automatically. Unless specifically warned against, it is allowed to not call `Dispose` (whether manually or through a `using` statement) until later in your program's execution. Exercise caution with this liberty.

As an example, you can define a [`SpriteBatchScope`](features/rendering/SpriteBatchScope) (which defines a scope in which a SpriteBatch's `Begin`/`End` state is saved and restored) as so:
```cs
using (new SpriteBatchScope(Main.spriteBatch)) // or: Main.spriteBatch.Scope()
{
    // call begin here and do your rendering
}
```

This `using` statement defines its own scope and calls `Dispose` at the end.

If you expect your scope to last until the end of the method (or another outside scope), you can define it like so:
```cs
using var s = Main.spritebatch.Scope(...);

// call begin here and do your rendering
```

You may need your scope to extend outside of the given scope (such as in the case of beginning the scope in one hook and ending it in another hook, extracting state, or chopping up delegates inside IL edits). You can do so by calling `Dispose` manually. When doing so, ensure `Dispose` is *always* called by wrapping the context in which you dispose of it in a [`try`-`finally`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements) block.

```cs
SpriteBatchScope sbScope;

void HookOne()
{
    sbScope = Main.spriteBatch.Scope();

    // call begin here and do your rendering
}

void HookTwo()
{
    try
    {
        // maybe some more rendering
    }
    finally
    {
        // Dispose of the scope and immediately free it.
        sbScope.Dispose();
        sbScope = null;
    }
}