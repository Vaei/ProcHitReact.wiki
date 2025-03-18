# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

TODO outdated screenshots and information

# The Right Method

> [!IMPORTANT]
> Where your Hit React is triggered from in a multiplayer game can differ depending on the use-case and project setup

Here are some examples:
* Play hit react when getting hit by a weapon (melee or rifle, etc.)
  * If your project uses GAS then the server applies a gameplay cue that contains a location and normal and possibly a bone and calls `HitReact()`
  * Otherwise the event that notifies all net roles that the server has applied damage will call `HitReact()` but this is now entirely project-dependent and up to you to determine the correct method
* Play hit react when landing from a significant height
  * `ACharacter::OnLanded()` event is net predicted and occurs on all net roles, and can call `HitReact()`
* Play hit react when running into a wall
  * `ACharacter::MoveBlockedBy()` event is net predicted and occurs on all net roles, and can call `HitReact()` but is not available to BP

# Gameplay Cues

> [!IMPORTANT]
> This is the ideal place to trigger a HitReact if using GAS and the need for a HitReact stems from an ability event

> [!TIP]
> In the simplest terms, a Gameplay Cue is used to send cosmetic events, and are replicated to simulated proxies by default
> <br>If you don't know what a Gameplay Cue is [then read here for a full explanation](https://github.com/tranek/GASDocumentation?tab=readme-ov-file#concepts-gc)

This is the gameplay cue used to create the overview video!

![UnrealEditor-Win64-DebugGame_2024-10-26_19-31-44](https://github.com/user-attachments/assets/effe2a64-f938-465b-b8be-043b10d98c55)

For the sake of completeness:

![image](https://github.com/user-attachments/assets/70acd6d2-8451-4aa5-bc3c-b334d9b24052)

The gameplay cue was triggered via the [PushPawn](https://github.com/Vaei/PushPawn) push ability.

```cpp
// Get the AvatarActor
AActor* AvatarActor = ActorInfo ? ActorInfo->AvatarActor.Get() : nullptr;
APawn* Pushee = Cast<APawn>(AvatarActor);
if (!Pushee)
{
	return true;
}

// Prepare the HitReact parameters
const FGameplayEventData& EventData = *TriggerEventData;

// Get the push direction from the event data, round to reduce network traffic
static constexpr bool bForce2D = true;
const FVector PushDirection = UPushStatics::GetPushDirectionFromEventData(EventData, bForce2D);

// Get the push strength if we want to scale the impulse, round to reduce network traffic
// const float Strength = UPushStatics::GetPushStrength(Pushee, PushParams);
// const float RoundedStrength = FMath::RoundToFloat(Strength * 10.f) / 10.f;

// Set up the impulse parameters for the HitReact
FGameplayCueParameters CueParams { TriggerEventData->ContextHandle };
CueParams.Instigator = Pushee;
CueParams.Normal = PushDirection;
// CueParams.RawMagnitude = RoundedStrength;  // You could use this to scale the impulse strength if you want

// Execute the GameplayCue
ActorInfo->AbilitySystemComponent->ExecuteGameplayCue(HitReactCueTag, CueParams);
```

Blueprint equivalent example:

![UnrealEditor-Win64-DebugGame_2024-10-26_20-11-05](https://github.com/user-attachments/assets/3a4e25e2-a36b-4074-959d-55f7eba525b1)

# Triggers

> [!CAUTION]
> This method is not recommended and primarily exists for extraordinary use-cases
> <br>Generally there should be no need for this because hit reacts should typically occur from events that are already replicated or even predicted

**You do not need this guide unless you have a reason to perform hit reactions with a complete data set**

> [!TIP]
> All pertinent types have network serialization built in and are capable of being replicated

> [!WARNING]
> Sending all of this data frequently could be heavy in terms of net bandwidth cost

These data types are included with net serialization that can be used as triggers for hit reacts:
* `FHitReactInputParams` bone simulation properties
* `FHitReactTrigger : public FHitReactInputParams` all impulse properties
* `FHitReactTrigger_Linear : public FHitReactInputParams` linear impulse properties
* `FHitReactTrigger_Angular : public FHitReactInputParams` angular impulse properties
* `FHitReactTrigger_Radial : public FHitReactInputParams` radial impulse properties

These data types have an associated trigger function:
* `FHitReactTrigger` ➜ `UHitReact::HitReactTrigger()`
* `FHitReactTrigger_Linear` ➜ `UHitReact::HitReactTrigger_Linear()`
* `FHitReactTrigger_Angular` ➜ `UHitReact::HitReactTrigger_Angular()`
* `FHitReactTrigger_Radial` ➜ `UHitReact::HitReactTrigger_Radial()`