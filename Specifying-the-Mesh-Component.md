# Overview <img align="right" width=128, height=128 src="https://github.com/Vaei/PhysicsHitReact/blob/main/Resources/Icon128.png">

> [!IMPORTANT]
> By default we just grab the first skeletal mesh component we find on the owner
> <br>For `ACharacter`, this is reasonably performant because it overrides `FindComponentByClass`
> <br>This guide is for those who are not using `ACharacter`, or want to simulate a different mesh

Make a blueprint or C++ class derived from `UHitReactComponent`.

# Caching

Override `PreActivate`.

Cast to the owner that owns the mesh we want to use, and cache the owner.

# Mesh Selection

Override `GetMeshFromOwner`, check if our cached owner IsValid, then get and return the relevant mesh

> [!WARNING]
> Avoid casting in `GetMeshFromOwner()` because it is called on Tick