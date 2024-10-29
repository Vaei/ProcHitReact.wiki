# Overview <img align="right" width=256, height=256 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon256.png">

## Difficulty Level
> [!TIP]
> **Incredibly Easy** :relieved:
> <br>If you can install a plugin, add a component to an actor, then call a function on it, you can use ProcHitReact!

## Minimum Engine Version

> [!Important]
> Supports UE5.2+

> [!TIP]
> However, there is no content, and will likely work with earlier versions

> [!WARNING]  
> Earlier versions have not been tested
## Classes

> [!NOTE]
> There are many other classes and structs used by ProcHitReact, only those responsible for the core functionality are presented here
### HitReactComponent

This component is added to an actor, and handles the overall processing of Hit Reacts. For most users, this is all you need to know about.

> [!IMPORTANT]
> For most users, this is the only part of the system you need to be aware of

> [!TIP]
> This component's details panels has a lot of properties you can customize
> <br>You can subclass to implement further functionality or override existing functionality

### FHitReact

The core logic processor of individual hit react applications.

### FAlphaInterp

A ridiculously powerful interpolation handler struct for all the settings you could possibly want. Used by FHitReact to interpolate blend weights, and UHitReactComponent to toggle the system on and off smoothly.