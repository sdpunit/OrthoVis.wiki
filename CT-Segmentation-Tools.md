# Cross-Comparison of CT Segmentation Tools 
***
| **Tool** | **Pros** | Cons | 
| --- | --- | --- | 
| **3D Slicer** | 1. Open-source, can be modified for developers - satisfies Joe’s vision for OrthoVis 2.0 to (ideally) be platform-agnostic <br> 2. Can be readily integrated as API after modifications | 1. Manual segmentation takes ~30 mins per CT on OrthoVis <br> 2. Monai extension underperforms for knee segmentation (not trained on knees) 
| **Simpleware** | 1. Streamlined importing of CT and fluoro with `Scan folder` feature, which auto-detects supported file types <br>
2. Views from 3 anatomical planes: sagittal, axial, coronal <br>
3. Smooth 3D rendering of CT slices <br>
4. Auto-segmentation takes on average ~4 mins with thorough annotations <br>
   * AI-powered model allows for detailed landmarking (bone positions in tibia, femur, patella)  
   * Segmented regions are identified by landmark labels (of bones) and position coordinates |
1. Proprietary software, license access potentially restrictive; users cannot run OrthoVis 2.0 unless they have Simpleware license. <br> 
   * Does not satisfy Joe’s vision for OrthoVis 2.0 to (ideally) be platform-agnostic 
2. API calls may be limited per month <br>
3. API calls to cloud server problematic for data security 
| **TotalSegmentator** | 
1. Open-source, code is written in Python <br>
2. Model trained on anatomical structures in CT images, including tibia, femur and patella <br>
3. Auto-segmentation takes ~3-4 mins <br>
   - The result shows different bones and tissues in different colors
|1. Input file type is limited: only accept a zip folder or NII files <br>
 2. When a folder is imported, only one result image is returned, which is insufficient and confusing <br> |