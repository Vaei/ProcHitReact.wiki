# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> ProcHitReact has aggressive optimization out of the box and will disable it's own tick when not required

ProcHitReact implements `TRACE_CPUPROFILER_EVENT_SCOPE()` where appropriate, so you will get meaningful traces to observe in Unreal Insights

This is the video showing what was traced:

https://github.com/user-attachments/assets/0057ee13-6ee3-4c71-8cda-728124f0381e

Roughly ~60 hit reacts applied simultaneously, all of which modify the blend weights of each bone below the simulated bone ( `spine_03` )

The result is ~200μs on the heaviest frames

![UnrealInsights_2025-03-14_12-03-04](https://github.com/user-attachments/assets/fa7a912e-643d-4305-816b-642271f731c2)

> [!NOTE]
> Typical general use of HitReact is ~150-300μs per tick
> <br>However, this cost is entirely removed when no HitReact is currently active

> [!WARNING]
> These tests were performed in editor and not in packaged builds
> <br>Packaged builds should incur notably cheaper frame costs