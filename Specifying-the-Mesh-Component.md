# Overview <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> By default we just grab the first skeletal mesh component we find on the owner
> <br>For `ACharacter`, this is performant because it overrides `FindComponentByClass`
> <br>This guide is for those who are not using `ACharacter`, or want to simulate a different mesh

Make a blueprint or C++ class derived from `UHitReactComponent`.

Override `PreActivate`. Cast to the owner that owns the mesh we want to use, and cache the owner.

![UnrealEditor-Win64-DebugGame_2025-03-17_20-19-59](https://github.com/user-attachments/assets/32a9a350-eb4c-4fd8-bbf7-589f99f081e4)

Override `GetMeshFromOwner`, check if our cached owner IsValid, then get and return the relevant mesh

![UnrealEditor-Win64-DebugGame_2025-03-17_20-21-06](https://github.com/user-attachments/assets/18962efb-bb85-43f0-8d6f-38ec0a55973e)

> [!CAUTION]
> Avoid casting in `GetMeshFromOwner()` because it is called on Tick
