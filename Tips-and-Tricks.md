# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

# Where to Apply Hit React

A hit react generally should be applied from the event that resulted in _something happening_, whether that is taking damage, walking into someone, or landing after a long fall.

A hit react generally should not be an event all on it's own, but of course this is possible too if you need to do so.

# Bone Remapping

When using a linear impulse, if we get shot in the arm, generally the desired result would be to simulate the `upperarm_l` and apply the impulse to the `hand_l`.

We can use bone remapping to achieve this.

On the HitReact component, modify the profile you want to setup for this.

For SimulatedBoneMapping, remap `hand_l` and `lowerarm_l` onto `upperarm_l`

For ImpactBoneMapping, remap `upperarm_l` and `lowerarm_l` onto `hand_l`

Now when getting shot in any of those 3 bones, they will apply the impulse to the `hand_l` and simulate from `upperarm_l`.

> [!TIP]
> There are plenty of potential variations to this, feel free to experiment!