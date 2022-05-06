* If using a mesh for a **Force Surface**, it must be from a **mesh collider**, not from any other mesh component.

* **Force Surfaces** can become very resource intensive with high-poly meshes. It is recommended to **use low-poly meshes** when possible. One option could be to use a low-poly mesh for the Force Surface and a high-poly mesh above it for collision.

* **Force Surfaces** provide better results with meshes that have **smoothed normals**. If you are using the same mesh for collision as your display mesh and it doesn't have smoothed normals, it might be better to make two versions of the mesh with different normals.

* Be careful of priority when using the **Force Global** provider. It is recommended that you **set the priority to 0** on global providers. Default priority for all providers is set to 1 (the highest option), which means it could overwrite all other colliders in the scene. 