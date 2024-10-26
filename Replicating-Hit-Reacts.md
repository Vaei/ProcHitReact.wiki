# <img align="right" width=128, height=128 src="https://github.com/Vaei/PhysicsHitReact/blob/main/Resources/Icon128.png">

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

For example, if we have a generic hit react that occurs when characters walk into each other, we would declare a `FHitReactApplyParams OnWalkIntoCharacterParams;`.

Then all we would send when walking into another character, is an event `OnWalkIntoCharacter` along with `FHitReactImpulseWorldParams` which would then call `HitReact(OnWalkIntoCharacterParams)` for us.

> [!TIP]
> You could also send additional data along with the event, such as a magnitude, for anything that isn't constant

> [!TIP]
> When working with blueprints, use the `SetHitReactApplyWorldParams` node to conveniently update the `FHitReactApplyParams` with a new `FHitReactImpulseWorldParams`
> <br>See also, `SetHitReactApplyWorldLinearDirection`, `SetHitReactApplyWorldAngularDirection`, `SetHitReactApplyWorldRadialLocation`

# Gameplay Cues

> [!IMPORTANT]
> If a hit react is triggered as a result of a gameplay ability, we need this to play on simulated proxies, which means we generally must send via Gameplay Cue
> <br>In the simplest terms, a Gameplay Cue is used to send visual instructions to everyone
> <br>If you don't know what a Gameplay Cue is [then read here for a full explanation](https://github.com/tranek/GASDocumentation?tab=readme-ov-file#concepts-gc)