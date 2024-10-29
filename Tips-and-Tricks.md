# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

# Where to Apply Hit React

Your Hit React should be applied from an event that resulted in _something happening_, whether that is taking damage, walking into someone, or landing after a long fall.

In situations where replication is involved, those events should still be available to all roles, and contain sufficient data to compute everything the Hit React application requires, whether its via GameplayCues or your own implementation. See [Replicating Hit Reacts](https://github.com/Vaei/ProcHitReact/wiki/Replicating-Hit-Reacts) for details.

# Bone Remapping

When using a linear impulse, if we get shot in the arm, generally the desired result would be to simulate the `upperarm_l` and apply the impulse to the `hand_l`.

We can use bone remapping to achieve this.

On the HitReact component, modify the profile you want to setup for this.

For SimulatedBoneMapping, remap `hand_l` and `lowerarm_l` onto `upperarm_l`

For ImpactBoneMapping, remap `upperarm_l` and `lowerarm_l` onto `hand_l`

Now when getting shot in any of those 3 bones, they will apply the impulse to the `hand_l` and simulate from `upperarm_l`.

> [!TIP]
> There are plenty of potential variations to this, feel free to experiment!