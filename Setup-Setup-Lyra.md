# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> Starting from a new Lyra project on UE5.4

Add `ProcHitReact` to the `Plugins` folder in the new Lyra project. Compile the project. Then open it.

Open `/ShooterCore/Game/B_Hero_ShooterMannequin`

Add a `HitReact` component

![image](https://github.com/user-attachments/assets/392fb29f-ae62-4204-b82f-ca4d48d853f1)

Open `/Game/GameplayCueNotifies/GCNL_Character_DamageTaken`

Insert a `Sequence`

![image](https://github.com/user-attachments/assets/fe30c1da-213b-478f-a794-a85e8469fb6c)

Use `Get Component by Class` to get the `Hit React Component` from the `My Target` actor.

> [!TIP]
> This isn't very performant
> <br>Consider creating an interface that returns the `HitReactComponent`
> <br>Your interface could even return a `FHitReactParams` and `FHitReactImpulseParams` based on a gameplay tag to support per-character params
> <br>Alternatively, add `HitReactComponent` in C++ and override `FindComponentByClass` to return it, the same method `ACharacter` uses for returning the `Mesh` without the performance cost

We want to apply the impulse near the bone that was hit, but we offset from it slightly so we don't apply it immediately on top of the bone; we want it to push the bone away from the projectile's vector.

![image](https://github.com/user-attachments/assets/41e42f8f-fd09-4cb2-a9df-71fddf23a0d5)

> [!NOTE]
> All showcase content, and all tutorials, use radial impulses because they are _just so good_
> <br>You can use Linear Impulses and Angular Impulses too, so feel free to experiment

> [!TIP]
> For your own game, you could consider choosing a profile based on whether we have a weapon or not
> <br>![image](https://github.com/user-attachments/assets/41a9f2ec-1b95-4cec-9edf-9764ebd796c3)

Lyra does not use `NormalizedMagnitude`, otherwise we could consider connecting it to `ImpulseScalar` on the `HitReact` node. We could do a `NormalizeToRange` instead while considering that the pistol's shot deals 18 damage to the body and a grenade deals about 100 damage for a clean hit. However, that is beyond the scope of this guide.

## Testing

Create a new Basic level for testing.

![image](https://github.com/user-attachments/assets/46145d9b-f28e-42eb-ae4c-74ec23c1ffec)

In `World Settings`, set `GameMode Override` to `B_LyraGameMode` and `Default Gameplay Experience` to `B_BasicShooterTest`.

![image](https://github.com/user-attachments/assets/3a9967ad-ac5b-4219-be4c-a442620a643f)

Use the settings highlighted in blue to play in the editor with 2 players.

![image](https://github.com/user-attachments/assets/a3396fab-3269-4ea0-af56-2baa5482fa59)
