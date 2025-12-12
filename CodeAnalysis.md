**DAYBREAK** introduces APIs for defining expected and guaranteed behavior in your code, allowing for more flexible error checking and catching issues before they make it to production.

Most contracts take the form of attributes in `Daybreak.Common.CodeAnalysis` and are not evaluated at runtime in non-developer contexts to avoid incurring performance hits during loading. If you are a developing a mod, developer mode is already enabled and these checks will apply.

# Cloneability Contracts

Contracts around the cloneability of `ILoadable`s (specifically `ModType<,>`s and `GlobalType<,>`s.

## `ExpectCloneableAttribute`

Ensures a given type is either cloneable or not cloneable depending on the value of `isCloneable`. An exception will be thrown at load-time otherwise.

It may be used when you are known to be relying on cloneable behavior, such as when not explicitly cloning properties:

```cs
[ExpectCloneable]
public sealed class KillCountExclusion : GlobalNPC
{
    public override bool InstancePerEntity => true;

    /// <summary>
    ///     Whether this NPC is exempt from having its kill counted toward the
    ///     total kill count in a world, meaning it won't contribute to banner
    ///     drops or increment the Tally Counter count.
    /// </summary>
    public bool DoesntCountKill { get; set; } = false;
}
```