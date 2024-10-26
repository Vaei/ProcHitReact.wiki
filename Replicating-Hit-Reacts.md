# <img align="right" width=128, height=128 src="https://github.com/Vaei/PhysicsHitReact/blob/main/Resources/Icon128.png">

TODO -- THIS IS NOT READY

> [!IMPORTANT]
> If a hit react is triggered as a result of a gameplay ability, we need this to play on simulated proxies, which means we generally must send via Gameplay Cue
> <br>In the simplest terms, a Gameplay Cue is used to send visual instructions to everyone
> <br>If you don't know what a Gameplay Cue is [then read here for a full explanation](https://github.com/tranek/GASDocumentation?tab=readme-ov-file#concepts-gc)

# FGameplayEffectContext

We need a way to pass data required for HitReact into a GameplayCue

> [!NOTE]
> Physics Hit React avoids creating a dependency on GameplayAbilities
> <br>This means it cannot include a `FGameplayEffectContext` for you

> [!TIP]
> You can [grab the helper plugin](https://github.com/Vaei/PhysicsHitReactAbilityHelper) included for those who are uncomfortable with C++
> <br>
> <br>Otherwise, just copy and paste [the header file]() into your own project
> <br>Don't forget to change the `PHYSICSHITREACTABILITYHELPER_API` macro to your project's API macro