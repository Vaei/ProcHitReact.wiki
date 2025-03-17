# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> This guide shows how to set up HitReacts that trigger from Gameplay Cues
> <br>Gameplay Cues are designed for visual effects that are replicated to everyone
> <br>They contain the data necessary for us to trigger a hit react making them the ideal place in most production-tier games

> [!NOTE]
> This guide assumes you have [installed the HitReact plugin](https://github.com/Vaei/ProcHitReact/wiki/How-to-Use) to ActionRPG and enabled it before starting

# Hit React Component

Add `ProcHitReact` to the `Plugins` folder in the new Lyra project. Compile the project. Then open it.

Open `ShooterCore/Game/B_Hero_ShooterMannequin`

Add a `BP_HitReact` component

> [!TIP]
> The blueprint version is already setup for UE5 Manny and Quinn

# Physics Setup

The physics asset in Lyra is extremely rigid, generally with a mere 10 degrees of freedom. Even if we setup Hit React for it, we would barely notice it doing anything.

Open the physics asset `Content/Characters/Heroes/Mannequin/Rig/PA_Mannequin`

Create a new constraint profile with significantly higher swing and twist limits.

Lyra also has linear constraints unlocked, so select them all `Ctrl+Shift+A` and set all `Linear Limits` to `Locked`. However, the `pelvis` to `calf_l` and `calf_r` constraints should be unlocked, so select those and set them back to `Free`.

> [!NOTE]
> Constraint profile creation is not covered by this guide

# Profile

We will be using the `HRP_Shot` profile. This gives us a response when we get shot that layers over the existing hit reaction animations.

Either modify `HRP_Shot` directly, or duplicate it, and assign the new constraint profile you just made to the `ConstraintProfile` property.

Set the `MaxBlendWeight` to `1.0` temporarily for testing purposes.

# Gameplay Cue

Open `Content/GameplayCueNotifies/GCNL_Character_DamageTaken`

Locate `On Burst` and insert a `Sequence`

![image](https://github.com/user-attachments/assets/2d480017-d5a4-4f5b-94d4-100610bc6cb0)

Use `Get Component by Class` to get the `UHitReact` component from the `Target` actor.

> [!TIP]
> This isn't very performant!
> <br>Consider creating an interface that returns the `UHitReact` component if working in Blueprint
> <br>If working in C++ then override `FindComponentByClass` to return the `UHitReact` component
> <br>This is the same method `ACharacter` uses for returning the `Mesh` without the performance cost

We want to apply the impulse near the bone that was hit, but we offset from it slightly so we don't apply it immediately on top of the bone; we want it to push the bone away from the projectile's vector.

![image](https://github.com/user-attachments/assets/43182d90-9389-44c4-a625-dec08b86832d)

For the first test we want to use the `HitReact.Profile.Flop` profile so we can tell if it works at all, before changing to the intended profile `HitReact.Profile.TakeShot.NoArms`

We also apply an `Impulse` of `1500.0` to see the results with certainty, then we can dial it back to a good value later.

![image](https://github.com/user-attachments/assets/86723f96-4de2-4108-b1fa-f580a0985250)

> [!NOTE]
> All showcase content, and all tutorials, use radial impulses because they are _just so good_
> <br>You can use Linear Impulses and Angular Impulses too, so feel free to experiment

> [!TIP]
> For your own game, you could consider choosing a profile based on whether we have a weapon or not

Lyra does not use `NormalizedMagnitude`, otherwise we could consider connecting it to `ImpulseScalar` on the `HitReact` node. We could do a `NormalizeToRange` instead while considering that the pistol's shot deals 18 damage to the body, a rifle 12, and a grenade deals about 100 damage for a clean hit. However, that is beyond the scope of this guide.

## Testing

Create a new Basic level for testing.

![image](https://github.com/user-attachments/assets/46145d9b-f28e-42eb-ae4c-74ec23c1ffec)

In `World Settings`, set `GameMode Override` to `B_LyraGameMode` and `Default Gameplay Experience` to `B_BasicShooterTest`.

![image](https://github.com/user-attachments/assets/3a9967ad-ac5b-4219-be4c-a442620a643f)

Use the settings highlighted in blue to play in the editor with 2 players.

![image](https://github.com/user-attachments/assets/a3396fab-3269-4ea0-af56-2baa5482fa59)

When we shoot the other player using the `HitReact.Profile.Flop` we can see that it is working as expected

![image](https://github.com/user-attachments/assets/b2071ebf-f93b-4b3a-8be9-759d84fcb029)
