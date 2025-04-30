# Front-end Tech-stack Research

This page serves as research documentation for making tech-stack decisions. This research is essential in understanding what front-end frameworks will be most applicable to the backend of the application (python). It is worth noting that in reliminary research, and discussion with the stakeholders, a python frontend package (like PyQT or similar) in conjunction with a visualisation library like VTK would probably align best to the project, as well as aligning to the experience of Mark Pickering, the creator of the original application.

## Front-end Frameworks
- Introduce 3(?) programming language frameworks
- outline pro's and cons of each, including compatibility with 3D visualisers


## 2D/3D Visualisation Tools and Packages

The OrthoVis 2.0 application interface will need to be able to display 2D and 3D medical images in the form of DICOM/NIfTI/etc files. It is also highly desirable for the images to be able to be manipulated in the display space (zoom, rotate, display position). Numerous well established visualisation tools and packages exist that the team may be able to harness for the project.

### Preferred Option - Visualisation Toolkit (VTK)
 
**Pros**:
- Feature rich C++ and Python 3D engine
- Medical grade 3D rendering
- Qt integration

**Cons**: 
- Steep learning curve
    - Somewhat negated by narrowing features that we want to use… OrthoVis will mainly require VTK for displaying 2D/3D images, and manipulating them in the display space -> no segmentation or altering of the actual files

**Other Thoughts**:
- Numerous pythonic wrappers also exist for VTK, which can be used to further simplify VTK for the OrthoVis 2.0 use case
- Is incorporated into popular applications that the team has been able to use (3DSlicer), showing viability for similar types of projects


## Conclusion
- provide recommendation to the team

**Pictures and examples should be included?**


