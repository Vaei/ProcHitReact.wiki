# <img align="right" width=128, height=128 src="https://github.com/Vaei/PhysicsHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Sometimes we don't choose a bone specifically, and take it from a `FHitResult` instead
> <br>This means any and all bones could potentially be simulated if they have a physics body in the physics asset

> [!NOTE]
> When we pass a bone name to `HitReact()` we're telling it to simulate the body attached to the bone, not the bone itself
> <br>So if we don't have a body, we need to handle that

> [!CAUTION]
> Do not simulate the pelvis, it will move the entire mesh and end up offset from the capsule
> <br>Same for the root

We remap both pelvis and spine_01 to spine_02

And we blacklist the root

> [!TIP]
> Because the default UE5 Manny/Quinn Physics Assets do not have bodies for spine_01, we remap pelvis to spine_02 instead of spine_01