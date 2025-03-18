# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> This guide will walk you through the most basic implementation of ProcHitReact

> [!NOTE]
> This guide assumes you have [installed the HitReact plugin](https://github.com/Vaei/ProcHitReact/wiki/How-to-Use) and enabled it before starting

# Setup

Open `Content/ThirdPerson/Blueprints/BP_ThirdPersonCharacter`

Add the `BP_HitReact` component and rename it to `HitReact`

> [!TIP]
> This is a `UHitReact` component that is already setup for UE5 skeletons

Add a `Debug Key H` to your character's Event Graph and call `HitReact()` on the `HitReact` component from there.

Connect the three struct inputs with `Make` params node.

Assign `HRP_Flop` to the `Profile` input for Params.

> [!NOTE]
> If this is empty, make sure to `Show Plugin Content`

![2025-03-17_16-53-33](https://github.com/user-attachments/assets/ef91a1fe-b156-47de-a916-3b39385a8c03)

> [!TIP]
> Flop is a generic testing profile intended to make the character's hit reaction as noticeable as possible

Assign `spine_03` as the `SimulatedBoneName`

> [!TIP]
> `ImpulseBoneName` is optional and `SimulatedBoneName` will be used if blank

Add a `Make` params to `Radial Impulse` and check `Apply Impulse`

Add this setup to apply the radial impulse 50.0cm in front of the character's `spine_03` bone:

![UnrealEditor_2025-03-17_17-00-39](https://github.com/user-attachments/assets/aa0f3542-d886-4074-8ade-e708c3be1a0b)

> [!TIP]
> You don't need to connect anything for impulses that you won't use
> <br>Radial impulses get fantastic results and are easy to use
> <br>Use `p.HitReact.Draw 1` to see where the radial impulse is applied

# Completed Setup

![UnrealEditor-Win64-DebugGame_2025-03-19_08-35-24](https://github.com/user-attachments/assets/b08328fd-d6e6-4273-a1f0-b7704bd45298)

# Testing

Now to test! Play in editor and press `H` and you will see the character flop!

> [!TIP]
> Once you have completed your project's setup, consider removing every profile from `AvailableProfiles` and every bone data from `AvailableBoneData` that you won't be using so that it doesn't load along with the character