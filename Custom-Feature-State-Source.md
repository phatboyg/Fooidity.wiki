##Build Cache Provider

Build an implementation of `ICodeFeatureStateCacheProvider` for context free providers. This has two methods, `GetDefaultState` and `Load`. The `Load` method is your way to build out the data that represents that features are on or off. `GetDefaultState' - I have no idea what it does just yet.

You're feature provider should return an enumeration of `ICachedCodeFeatureState` which has an `Enabled` property and an `Id` property to identify the feature.

Once I did that I registered it into the AutoFac container along with the `CodeFeatureStateCache` like so

```
 cb.RegisterType<CodeFeatureStateCache>()
    .As<ICodeFeatureStateCache>()
    .As<IReloadCache>()
    .As<IUpdateCodeFeatureCache>()
    .SingleInstance();

cb.RegisterType<MyCustomCodeFeatureStateCacheProvider>()
    .As<ICodeFeatureStateCacheProvider>();

//register features
 cb.RegisterCodeSwitch<MyFeature>();
 cb.RegisterSwitchedType<MyFeature, IConsoleWriter, RedConsoleWriter, BlueConsoleWriter>();
``` 