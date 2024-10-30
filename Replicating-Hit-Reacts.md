# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

TODO outdated screenshots

# Introduction

> [!IMPORTANT]
> If we want to trigger a hit react from the server to play on simulated proxies, we will need to send that data somehow

> [!TIP]
> All pertinent types have network serialization built in and are capable of being replicated

If we want to send all of the data required to call `UHitReactComponent::HitReact()` then all we need to do is replicate `FHitReactApplyParams`, because `HitReact()` takes that data, and nothing more and nothing less.

> [!WARNING]
> However, sending all of this data could potentially be heavy
> <br>Consider exposing this struct somewhere persistent during editor time
> <br>Then simply send the event to play the hit pertaining to that data

# Implementation

> [!NOTE]
> The only data that needs to change during runtime is held in `FHitReactImpulseWorldParams` which is declared as `FHitReactApplyParams::WorldSpaceParams`
> <br>`FHitReactImpulseWorldParams` contains 3 vectors, one for each impulse type
> <br>If you do not change the vectors that aren't relevant to the impulse type(s) being applied, it should not occur additional cost via replication

For example, if we have a generic hit react that occurs when characters walk into each other, we would declare a `FHitReactApplyParams OnWalkIntoCharacterParams;` and a corresponding function or event that we can call.

![UnrealEditor-Win64-DebugGame_2024-10-26_20-14-31](https://github.com/user-attachments/assets/c57ac72b-0d37-442a-884a-e86135010aeb)

> [!TIP]
> You could also send additional data along with the event, such as a magnitude, for anything that isn't constant

> [!TIP]
> When working with blueprints, use the `SetHitReactApplyWorldParams` node to conveniently update the `FHitReactApplyParams` with a new `FHitReactImpulseWorldParams`
> <br>See also, `SetHitReactApplyWorldLinearDirection`, `SetHitReactApplyWorldAngularDirection`, `SetHitReactApplyWorldRadialLocation`

# Gameplay Cues

> [!IMPORTANT]
> If a hit react is triggered as a result of a gameplay ability, we need this to play on simulated proxies using Gameplay Cues
> <br>ProcHitReact is fully tested and confirmed functional with Gameplay Cues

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

# Gameplay Effects

Sometimes we don't want to pass parameters to a GameplayCue, and instigate them from a GameplayEffect instead. Here is an example of how a melee hit could be applied from a GameplayEffect.

![image](https://github.com/user-attachments/assets/9ed32777-83c8-4f38-b572-0222e94694c9)
