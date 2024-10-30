# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

# Where to Apply Hit React

Your Hit React should be applied from an event that resulted in _something happening_, whether that is taking damage, walking into someone, or landing after a long fall.

In situations where replication is involved, those events should still be available to all roles, and contain sufficient data to compute everything the Hit React application requires, whether its via GameplayCues or your own implementation. See [Replicating Hit Reacts](https://github.com/Vaei/ProcHitReact/wiki/Replicating-Hit-Reacts) for details.

# Great Results

Whether Hit React's defaults work well for you will depend on how your physics asset is setup. It was setup for the `PA_Mannequin` profile included with Manny and Quinn from the Third Person Template.

Adjusting the constraints can make a huge difference. Hit React supports constraint profiles as well as physical animation profiles, if you add a physical animation component to your character.

## Take Shot

The take shot profiles are setup more as twitch responses to being shot than actual hit reacts. This pairs very well with generic hit react animations.

If you want to substitute actual hit react animations with ProcHitReact, then you may want to make a profile for this purpose. Experiment with the existing profiles and see which one gets you as close to your ideal as possible, and duplicate it or modify it. `HitReact.Profile.BumpPawn` may be a good starting point.

# Disabling Hit React

You can smoothly enable and disable the Hit React System globally.

Bind to the `OnHitReactToggleStateChanged` event from the `HitReactComponent`. Call `ToggleHitReactSystem()`.

When the state changes, the event will fire. This allows you to respond to the system completing its disable or enable request when working with interpolation.

If you are not using interpolation to disable/enable, you can generally assume it succeeded immediately.

# Bone Remapping

When using a linear impulse, if we get shot in the arm, generally the desired result would be to simulate the `upperarm_l` and apply the impulse to the `hand_l`.

We can use bone remapping to achieve this.

On the HitReact component, modify the profile you want to setup for this.

For SimulatedBoneMapping, remap `hand_l` and `lowerarm_l` onto `upperarm_l`

For ImpactBoneMapping, remap `upperarm_l` and `lowerarm_l` onto `hand_l`

Now when getting shot in any of those 3 bones, they will apply the impulse to the `hand_l` and simulate from `upperarm_l`.

> [!TIP]
> There are plenty of potential variations to this, feel free to experiment!