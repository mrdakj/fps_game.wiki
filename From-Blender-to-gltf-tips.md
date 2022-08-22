- When exporting enemy from blender to gltf gun location needs to be fixed. Blender exports a gun as it is in rest position although it is in pose position. To fix it export enemy with gun in rest position, then export it in pose position and change coordinates of gun in gltf file to be the same as in gltf file created from rest position.

<img src="https://user-images.githubusercontent.com/19488876/185859029-c1b1076c-cb3d-47f7-888e-8a61f7b0844f.png" alt="drawing" width="400"/>

<img src="https://user-images.githubusercontent.com/19488876/185859038-14ae223f-305f-4be2-9963-d9750684696b.png" alt="drawing" width="400"/>


- When exporting level, textures with UV mapping gets some offset, although it is not set in blender. Delete textures' offsets from gltf file.

- Make sure all orientations are set to quaternions.

- When exporting enemy, uncheck all animations from NLA stack and set no action.

<img src="https://user-images.githubusercontent.com/19488876/185858152-d840fad6-fa73-4539-9906-c0fd16193a41.png" alt="drawing" width="300"/>


