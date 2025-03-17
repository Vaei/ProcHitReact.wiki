# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Limitations are often imposed largely as a result of engine design rather than plugin design

# Physical Animation Profiles & Constraint Profiles

These profiles are assigned using `ApplyPhysicalAnimationProfileBelow()` and `SetConstraintProfileForAll()`

Each `HitReact()` call will overwrite the last. There is no stacking nor averaging available.