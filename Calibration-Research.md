
To understand the reason for Calibration, here's an excerpt from [Original Paper](https://onlinelibrary.wiley.com/doi/full/10.1002/jor.21003)

> Fluoroscopy images undergo pincushion distortion due to the projection of the X-ray beam onto the curved input surface of the X-ray image intensifier.[16](https://onlinelibrary.wiley.com/doi/full/10.1002/jor.21003#bib16), [17](https://onlinelibrary.wiley.com/doi/full/10.1002/jor.21003#bib17) The pincushion distortion produced by the fluoroscopy unit was estimated by imaging a 400 mm × 400 mm perspex calibration cube, implanted with a grid of tantalum beads. This distortion was then corrected by applying a cubic warping function to the image of the cube so that the beads appeared in their correct alignment. The same distortion correction algorithm was applied to each frame of the fluoroscopy video before the registration algorithm was applied.

This is what the calibration grid that will be imported by the user looks like

<img width="732" height="502" alt="image" src="https://github.com/user-attachments/assets/02a4f470-89a8-4972-ad13-e4595d2127c7" />

You overlay the grid that represents the actual distance of the fluoro. The red beads represent the front, the blue ones represent the back

<img width="499" height="510" alt="image" src="https://github.com/user-attachments/assets/3f2bc732-985b-4d3f-acf0-46a3b67ddd86" />


Continuing on how this relates to registration, this is quite helpful

> For each iteration of the registration algorithm, a 3D rigid-body geometric transform was applied to the CT volume containing the voxels corresponding to the tibia or femur to produce a change in the 3D position of the bone. To account for the conical spread of the X-ray beams from the fluoroscopy source, a 3D projective transform was also applied to the CT volume at this stage. This transform was used to expand parts of the bone that were closer to the X-ray source and shrink parts of the bone that were further away from the source. After applying this transform, a simple sum in the z direction simulated the projection onto a 2D plane of the conical X-ray beam of the fluoroscopy unit.

> The 3D volume was then reduced to a 2D DRR by summing the voxel values of the transformed CT volume in the z direction. Both the DRR and corrected fluoroscopy frames were then filtered using a Laplacian-of-Gaussian (LoG) filter to highlight the edges of the objects (Fig. [2](https://onlinelibrary.wiley.com/doi/full/10.1002/jor.21003#fig2)). An advantage of this new approach is that the algorithm is able to use edge information from the internal structure of the bones during the registration process. This information is preserved during the creation of the DRR directly from the CT data. In previous approaches that require the creation of 3D surface models from the CT data, information about the internal structure is not required to calculate the surface model and is therefore discarded.