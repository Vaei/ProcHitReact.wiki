# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> For demonstrating ProcHitReact implementation for a Non-Unreal Skeleton
> <br>And for adding flavour to existing hit react _animations_

> [!WARNING]
> You do not need ActionRPG, you should use this as reference only
> <br>Updating ActionRPG to UE5.3 is not covered
> <br>[This guide may help you](https://dev.epicgames.com/community/learning/tutorials/d8Ra/unreal-engine-updating-action-rpg-from-ue4-to-ue5)

> [!NOTE]
> This guide assumes you have [installed the HitReact plugin](https://github.com/Vaei/ProcHitReact/wiki/How-to-Use) to ActionRPG and enabled it before starting

## Create a profile

Create a new Data Asset from `UHitReactProfile` and call it `HRP_EnemyCharacter`.

To make it very noticeable, set `BlendHoldTime` to `0.3` and `MaxBlendWeight` to `1.0`. Save the new profile.

## Add the component

Open `Content/Blueprints/BP_EnemyCharacter` and add a `HitReact` component.

Select the new `HitReact` component and add `HRP_EnemyCharacter` to the `AvailableProfiles` array.

## Blacklist root and pelvis

Simulating root never makes sense, and simulating the pelvis means every single body gets simulated which is rarely what we want. Clear the existing `BlacklistedBones` array and add `b_MF_Root` and `b_MF_Pelvis` to this array.

> [!TIP]
> If you attempt to simulate the pelvis, it will simulate the closest spine bone instead
> <br>It does not fail to apply a hit react just because its blacklisted!

## Testing

> [!TIP]
> The enemies have hit react animations already. We can still leverage ProcHitReact to add flavour.

Open `Content/Blueprints/NPC/NPC_GoblinBP` and find the `Event On Damaged`. We can reuse a lot of this for HitReact

After the `Set Actor Rotation` node, call `HitReact()` on the `HitReact` component.

We are going to apply a radial impulse slightly in front of the character's chest, to push it's body back.

![UnrealEditor_2025-03-17_12-34-39](https://github.com/user-attachments/assets/d97ff829-9b91-4df4-9f14-1ec6d2cfcd5a)

## Conclusion

And now if we PIE, we can see the extra effect of the impulse.

> [!IMPORTANT]
> The physics asset is very stiff so results are not pronounced
> <br>Recommend editing `Content/Enemy/Enemy_Gruntling_Guardian/Enemy_Gruntling_Guardian_PhysicsAsset`

> [!NOTE]
> This project is VFX heavy with camera shake, so the result can be hard to see

> [!TIP]
> We could connect the `Impulse Scalar` with a normalized damage amount, or force applied if that exists in our game, but it doesn't here