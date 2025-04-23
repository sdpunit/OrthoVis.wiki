### Table of Contents
- [Software](#software)
- Readings
   - [Key Papers](#-key-papers)
   - [References from Joe](#-references-from-joe)
     - [OrthoVis (Old version)](#-orthovis-old-version)
     - [Machine Learning Image Registration](#-machine-learning-image-registration)
     - [More on new OrthoVis](#-more-on-new-orthovis)
     - [Catherine's PhD Thesis](#-catherine's-phd-thesis)

## 📱Software

- **CT segmentation:**
    - [Total Segmentator](https://github.com/wasserth/TotalSegmentator)
        - Task `total` segments the bones [femur_left, femur_right]
        - Task `appendicular_bones` segments the bones [patella, tibia, fibula]
            
    - Get academic license [here](https://backend.totalsegmentator.com/license-academic/) for non-commercial usage of `appendicular_bones` segmentation.
    - To register your license, run this command in terminal: `totalseg_set_license -l <your-license-number>`
- **CT Visualization:**
    - [3D Slicer](https://www.slicer.org/) 
    - [Simpleware](https://www.synopsys.com/simpleware.html) (paid - we have a licence)

    
## 📜 Readings

### 📘 Key Papers
- **An efficient hybrid method for 3D to 2D medical image registration (2022)**  
  [https://link.springer.com/article/10.1007/s11548-022-02624-0](https://link.springer.com/article/10.1007/s11548-022-02624-0)

- **Accurate measurement of 3D knee replacement kinematics using single-plane fluoroscopy (1996)**  
  [https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=495283](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=495283)

---

### 📘 References from Joe

#### 🔸 OrthoVis (Old version)

**2009**
- **3D X-ray image reconstruction using a cone-beam CT approach**  
  [https://ieeexplore.ieee.org/abstract/document/5335172](https://ieeexplore.ieee.org/abstract/document/5335172)
- **Accuracy of a fluoroscopy-based technique for measuring dynamic knee kinematics**  
  [https://onlinelibrary.wiley.com/doi/full/10.1002/jor.21003](https://onlinelibrary.wiley.com/doi/full/10.1002/jor.21003)

**2010**
- **Model-based tracking of the bones of the lower limb using fluoroscopy**  
  [https://ieeexplore.ieee.org/abstract/document/5628083](https://ieeexplore.ieee.org/abstract/document/5628083)

**2012**
- **Multi-axial CT reconstruction from few-view projections**  
  [https://www.spiedigitallibrary.org/conference-proceedings-of-spie/8500/85000A/](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/8500/85000A/10.1117/12.928899.short)  
- **Improved imaging from cone beam CT by motion correction**  
  [https://ieeexplore.ieee.org/abstract/document/6411731](https://ieeexplore.ieee.org/abstract/document/6411731)

**2013**
- **Kinematic analysis of total knee replacement using single-plane fluoroscopy**  
  [https://www.tandfonline.com/doi/abs/10.1080/21681163.2014.897649](https://www.tandfonline.com/doi/abs/10.1080/21681163.2014.897649)  
- **Joint contact analysis using model-based tracking from fluoroscopy**  
  [https://ieeexplore.ieee.org/abstract/document/6691472](https://ieeexplore.ieee.org/abstract/document/6691472)

**2014**
- **Validation of light field-based 3D X-ray imaging**  
  [https://ieeexplore.ieee.org/abstract/document/6944777](https://ieeexplore.ieee.org/abstract/document/6944777)  
- **Tracking bone motion using light-field imaging**  
  [https://www.tandfonline.com/doi/abs/10.1080/21681163.2013.850447](https://www.tandfonline.com/doi/abs/10.1080/21681163.2013.850447)  
- **3D X-ray reconstruction using lightfield imaging**  
  [https://www.spiedigitallibrary.org/conference-proceedings-of-spie/9209/92090T/](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/9209/92090T/10.1117/12.2061529.short)

**2017**
- **Single-plane reconstruction of lower limb motion using dynamic fluoroscopy**  
  [https://ieeexplore.ieee.org/abstract/document/8227434](https://ieeexplore.ieee.org/abstract/document/8227434)

**2022**
- **An efficient hybrid method for 3D to 2D medical image registration**  
  [https://link.springer.com/article/10.1007/s11548-022-02624-0](https://link.springer.com/article/10.1007/s11548-022-02624-0)

---

#### 🔸 Machine Learning Image Registration

- **A deep-learning pipeline for 3D medical image registration using synthetic data**  
  [https://www.sciencedirect.com/science/article/abs/pii/S0883540323005521](https://www.sciencedirect.com/science/article/abs/pii/S0883540323005521)

- **Machine learning-based rigid registration of 3D musculoskeletal imaging**  
  [https://onlinelibrary.wiley.com/doi/full/10.1002/jor.25518](https://onlinelibrary.wiley.com/doi/full/10.1002/jor.25518)

- **VoxelMorph: Learning deformable medical image registration end-to-end**  
  [https://arxiv.org/abs/2205.00057](https://arxiv.org/abs/2205.00057)

---

#### 🔸 More on New OrthoVis

- **Markerless fluoroscopic tracking using synthetic dataset augmentation**  
  [https://www.sciencedirect.com/science/article/abs/pii/S0883540325001019?via%3Dihub](https://www.sciencedirect.com/science/article/abs/pii/S0883540325001019?via%3Dihub)

---

#### 🔸 Catherine's PhD Thesis

- **University of Canberra PhD Thesis (2019)**  
  [https://researchsystem.canberra.edu.au/ws/portalfiles/portal/41575696/PhD_thesis_2019_07_26_final_Redacted.pdf](https://researchsystem.canberra.edu.au/ws/portalfiles/portal/41575696/PhD_thesis_2019_07_26_final_Redacted.pdf)
