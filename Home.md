# Overview <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Procedural physics-driven hit reactions for skeletal meshes!

Browse this Wiki using the sidebar to learn how to make use of ProcHitReact.

[About the Author](https://vaei.github.io/)

## Difficulty Level
> [!TIP]
> **Incredibly Easy** :relieved:
> <br>Add a component, assign the `AvailableProfiles` you want to use, and call `HitReact()` on it -- Too easy!

## Minimum Engine Version

> [!Important]
> Supports UE5.3+

## Structure

![firefox_2025-03-17_14-13-35](https://github.com/user-attachments/assets/f8154e57-2fb5-4964-9563-2baa86c18173)

## Classes

> [!NOTE]
> There are many other classes and structs used by ProcHitReact, only those responsible for the core functionality are presented here

### UHitReact

This component is added to an actor, and handles the overall processing of Hit Reacts. For most users, this is all you need to know about.

The details panels has properties you use to customize the global Hit React behaviour and make profiles or bone data available for use.

You can subclass to implement further functionality or override existing functionality.

### FHitReactPhysics

The core logic processor of individual hit react applications.

### FHitReactPhysicsState

A powerful and customizable state-based interpolation handler struct. Used by FHitReactPhysics to interpolate blend weights.