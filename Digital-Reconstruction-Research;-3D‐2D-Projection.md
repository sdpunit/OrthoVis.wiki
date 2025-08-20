This page serves as research documentation for one of the final modules of the application. The 'digital reconstruction' module is essential for final image registration at the end of the application and involves projecting a flattened CT over the 2D fluoroscopy, and matching the scans. This should be done with the first frame of the fluoroscopy, and ideally an ML model then proceeds to match the flattened CT masks to the rest of the frames from the fluoroscopy. 

# How it works in the old OrthoVis

In the original OrthoVis, the user opens a window showing the first frame of a fluoroscopy scan, and selects a bone to overlay. If, for example, the user selects femur, a 2D version of a 3D segmented bone mask appears on the screen. The user is to match the two images over each other as best possible, as seen in the screen shot below.

***

<img width="984" height="543" alt="Screenshot 2025-08-13 at 3 52 06 pm" src="https://github.com/user-attachments/assets/84787e0c-b8ba-4ec8-ad8e-7c5ae933ef0f" />

***

By harnessing the 6 DoF offered by the CT, the user is able to rotate and translate the flattened CT to fit snug over the 2D fluoroscopy neatly, as seen below.

***

<img width="983" height="530" alt="Screenshot 2025-08-13 at 3 57 47 pm" src="https://github.com/user-attachments/assets/681b08ad-c986-41a4-bc92-d2e8479c605a" />

***

From here, the user can proceed to register the sequence, where by the Matlab code would then use edge detection algorithms to match the two images on the successive image frames. In the original OrthoVis, it appears that each of the four bones associated with the knee would be individually projected and then registered in a sequential manner. However, for our new version of OrthoVis, we are hopeful to simply match each bone simultaneously in the first frame of the fluoroscopy and press a button to initiate a machine learning process to match the mask and fluoroscopy for all bones simultaneously for the rest of the frames in the fluoroscopy.

# Studies, papers and similar works

# Questions & how we could implement the feature

The path forward involves:

- Finding out how to flatten a CT mask... at what slice should the CT be shown, the midpoint of the bone (sagittal plane)? 

The CT is essentially flattened by summing the slices of the CT in any given direction. From meeting [insert link] it is understood that the the CT slices closer to the camera are also of stronger weight to counteract distortion of the fluoroscopy cone beam.

- Figuring out how to display the fluoroscopy in a VTK (?) window
- Displaying flattened CT masks in the fluoroscopy window
- enabling controls for translating and rotating the CT mask in 2D space

It is suggested that the team starts with implementing simple movement of a flattened simple 3D object (ie cube) on a 2D plane, and allowing for the projection to be manipulated with 6 DoF as per the original OrthoVis. Building this base will then allow us to move forward with implementing a flattened bone mask as the object, projected onto the 2D plane of the fluoroscopy frame.

- What is the desired output of the projection - some sort of composite DICOM?

