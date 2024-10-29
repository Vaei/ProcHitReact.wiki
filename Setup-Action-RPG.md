# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> For demonstrating ProcHitReact implementation for a Non-Unreal Skeleton

> [!WARNING]
> You do not need ActionRPG, you should use this as reference only
> <br>Updating ActionRPG to UE5.4 is not covered

Navigate to `Content/Enemy/Enemy_Gruntling_Guardian/`

Open `SK_Exodus_Gruntling_PhysicsAsset` for reference.

Set `Show All Bones`

![image](https://github.com/user-attachments/assets/a7e6dfd0-48d4-4914-b5c8-c96ef8a15cb5)

Navigate to `Content/Blueprints/`

Open `BP_EnemyCharacter` and add `HitReact` component.

![image](https://github.com/user-attachments/assets/263defc0-1832-40de-8924-f168b91996f5)

Select `HitReact` component and clear all `Profiles`

![image](https://github.com/user-attachments/assets/7923abcb-7803-4d05-a715-fd77ddce5419)

Add a new profile. Set it to `HitReact.Profile.Default`

![image](https://github.com/user-attachments/assets/d3333fbf-9706-46ac-b1d8-d0b21806467a)

Expand `Value`, then `Simulated Bone Mapping`.

We can see the root bone is `b_MF_Root`, so add it to `BlacklistBones`.

Clear the `Remap Bones`. Then add an entry for the `b_MF_Pelvis` and remap it to `b_MF_Spine_01`

> [!WARNING]
> We must remap the pelvis, otherwise it will offset the entire mesh
> <br>And we must blacklist the root for the same reason

And now, look at the physics asset, any bones without a shape that we may want to simulate should be remapped to one with a shape.

> [!TIP]
> If they don't have a shape, then we probably can't hit them with a trace or sweep
> <br>We do this if we expect to be able to specify a bone name that doesn't actually have a shape
> <br>We could skip this entirely, but it would be sensible to add the spine

Add an entry to `Remap Bones` for `b_MF_Spine_02` and remap it to `b_MF_Spine_03`

## Testing

The enemies have hit react animations already. We can still leverage ProcHitReact to add flavour.

Open up `NPC_GoblinBP` and find the `Event On Damaged`. We can reuse a lot of this for HitReact

After the `Set Actor Rotation` node, call `HitReact()` on the `HitReact` component.

We are going to apply a radial impulse slightly in front of the character's chest, to push it's body back.

![image](https://github.com/user-attachments/assets/bd4c4cf5-3cc3-4e6d-a7a9-250c628e1462)

And now if we PIE, we can see the extra effect of the impulse. This project is VFX heavy with camera shake, so the result can be hard to see.

> [!TIP]
> We could connect the `Impulse Scalar` with a normalized damage amount, or force applied if that exists in our game, but it doesn't here.

> [!TIP]
> Consider pairing hit react with hit react animations as well
> <br>This can add extra flavour on top of your animations



TODO : Remove

### Gameplay Cue

> [!TIP]
> A gameplay cue is a cosmetic/visual replicated event from within the ability system
> <br>They can be triggered by abilities and gameplay effects, and more
> <br>[Read about them in detail here](https://github.com/tranek/GASDocumentation?tab=readme-ov-file#concepts-gc)

We start with the Axe when playing ActionRPG. When landing a hit, it applies `GE_PlayerAxeMelee`

Open up `GE_PlayerAxeMelee`, add an element to `Gameplay Cues`, set `Magnitude Attribute` to `RPGAttributeSet.Damage`, and the `Gameplay Cue Tags` to `GameplayCue.TakeHit.Melee.Hammer`

Create the folder `Content/GameplayCueNotifies` and create a `GameplayCueNotify_Burst (GCN Burst)` blueprint.

Open it up and change the `Gameplay Cue Tag` to `GameplayCue.TakeHit.Melee.Hammer`

Override `On Burst`. Use `Get Component by Class` on the `Target` to look for `Hit React Component`. If its valid, call `Hit React` on it.

From here, we could do a trace to find the correct bone to hit. Or we could have passed this information to the gameplay cue if we didn't initiate it from a Gameplay Effect. But for the sake of simplicity, we will simply apply a radial impulse to the chest of the actor who got hit.

Its a bit messy showing everything in one place, we would ordinarily make functions to condense the math and add the 