# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

## Ticking

HitReactComponent ticks, but it automatically handles it's own Wake and Sleep state to prevent ticking when no hit reacts are in progress.

## Profiling
ProcHitReact implements `TRACE_CPUPROFILER_EVENT_SCOPE()` where appropriate, so you will get meaningful traces to observe in Unreal Insights.
