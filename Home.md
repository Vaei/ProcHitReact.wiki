# Overview <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

## Difficulty Level
> [!TIP]
> **Incredibly Easy** :relieved:
> <br>Add a component, assign the `AvailableProfiles` you want to use, and call `HitReact()` on it -- Too easy!

## Minimum Engine Version

> [!Important]
> Supports UE5.3+

## Classes

> [!NOTE]
> There are many other classes and structs used by ProcHitReact, only those responsible for the core functionality are presented here

### UHitReact

This component is added to an actor, and handles the overall processing of Hit Reacts. For most users, this is all you need to know about.

> [!TIP]
> This component's details panels has a lot of properties you can customize
> <br>You can subclass to implement further functionality or override existing functionality

### FHitReactPhysics

The core logic processor of individual hit react applications.

### FHitReactPhysicsState

A powerful and customizable state-based interpolation handler struct. Used by FHitReactPhysics to interpolate blend weights.