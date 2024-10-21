# <img align="right" width=128, height=128 src="https://github.com/Vaei/PhysicsHitReact/blob/main/Resources/Icon128.png">

## Disabling Tick

> [!IMPORTANT]
> Hit React Component ticks. Consider disabling the tick when not needed.

To smoothly disable it: Bind to the `OnHitReactToggleStateChanged` event. Call `ToggleHitReactSystem()`.

When the state changes to disabled, after interpolating out completes, call `Deactivate()` to stop ticking. You can call `Activate()` again in the future.

If you don't need it to be smooth, just call `Deactivate()`.

## Profiling
Physics Hit React implements `TRACE_CPUPROFILER_EVENT_SCOPE()` where appropriate, so you will get meaningful traces to observe in Unreal Insights.
