# Cross-Comparison of CT Segmentation Tools
***

| **Tool** | **Pros** | **Cons** |
| --- | --- | --- |
| **3D Slicer** | - Open-source, can be modified for developers  
  - Satisfies Joe’s vision for OrthoVis 2.0 to *(ideally) be platform-agnostic*  
- Can be readily integrated as API after modifications | - Manual segmentation takes ~30 mins per CT on OrthoVis  
- Monai extension underperforms for knee segmentation *(not trained on knees)* |
| **Simpleware** | - Streamlined importing of CT and fluoro with `Scan folder` feature, which auto-detects supported file types  
- Views from 3 anatomical planes: sagittal, axial, coronal  
- Smooth 3D rendering of CT slices  
- Auto-segmentation takes on average ~4 mins with thorough annotations  
  - AI-powered model allows for detailed landmarking (bone positions in tibia, femur, patella)  
  - Segmented regions are identified by landmark labels (of bones) and position coordinates | - Proprietary software, license access potentially restrictive; users cannot run OrthoVis 2.0 unless they have Simpleware license  
  - *Does not satisfy Joe’s vision for OrthoVis 2.0 to (ideally) be platform-agnostic*  
- API calls may be limited per month  
- API calls to cloud server problematic for data security |
| **TotalSegmentator** | - Open-source, source code is written in Python and customisable  
- Model trained on anatomical structures in CT images, including tibia, femur and patella  
- Auto-segmentation takes ~3-4 mins | - Input file type is limited: only accept a `zip` folder or `NII` files |
