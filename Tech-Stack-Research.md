# Front-end Tech-stack Research

This page serves as research documentation for making tech-stack decisions. This research is essential in understanding what front-end frameworks will be most applicable to the backend of the application (python). It is worth noting that in reliminary research, and discussion with the stakeholders, a python frontend package (like PyQT or similar) in conjunction with a visualisation library like VTK would probably align best to the project, as well as aligning to the experience of Mark Pickering, the creator of the original application.

## Front-end Frameworks
- Introduce 3(?) programming language frameworks
- outline pro's and cons of each, including compatibility with 3D visualisers

### PyQt/PySide
| Category | Details |
|---------|---------|
| **Pros** | ✦ The UI matches the OS you are using <br>✦ Rich widget set<br>✦ Drag-and-drop UI builder (Qt Designer)<br>✦ Good documentation<br>✦ Good support for OpenGL and 3D rendering |
| **Cons** | ✦ Steep learning curve<br>✦ PyQt has licensing restrictions (GPL); PySide6 is LGPL<br>✦ UI logic can get lengthy |
| **3D Visualization Compatibility** | ✅ Support `QOpenGLWidget`, `VTK` integration, or libraries like `pyvistaqt`, which are commonly used for 3D medical and scientific apps. |
| **Best For** | Professional scientific apps, 3D viewers, or tools with complex layouts |

**Notes**
- PySide6 is LGPL licensed (more flexible than PyQt's GPL) $\Rightarrow$ we might want to use PySide6

### Kivy

| Category | Details |
|---------|---------|
| **Pros** | ✦ Cross-platform (Windows/Linux/macOS/mobile)<br>✦ Touch support<br>✦ Custom, animated UI<br>✦ GPU-accelerated rendering |
| **Cons** | ✦ Non-native look<br>✦ Uses its own event loop and layout system<br>✦ Steep learning curve if unfamiliar with KV language |
| **3D Visualization Compatibility** | ✅ Moderate support. Has `Kivy3D`, and custom 3D rendering via OpenGL possible, but need more effort than Qt.<br>Not designed specifically for scientific visualization. |
| **Best For** | Custom touch apps, cross-platform UIs, or where unique design is important |

### Dear PyGui

| Category | Details |
|---------|---------|
| **Pros** | ✦ Simple Pythonic API<br>✦ GPU-accelerated and fast<br>✦ Good for dashboards and real-time graphs<br>✦ Modern dark-themed UI |
| **Cons** | ✦ Limited layout flexibility<br>✦ Still evolving; fewer widgets than Qt<br>✦ Not meant for complex multi-page UIs |
| **3D Visualization Compatibility** | ✅ Basic 3D support via OpenGL backend; integrates with 3D renderers (e.g., `moderngl`, or custom shaders). More suitable for custom viewers or visual debugging. |
| **Best For** | Internal tools, AI dashboards, real-time model visualization |

### Tkinter

| Category | Details |
|---------|---------|
| **Pros** | ✦ Built into Python<br>✦ Lightweight and simple<br>✦ Very low barrier to entry |
| **Cons** | ✦ Outdated-looking UI<br>✦ Limited widgets<br>✦ No modern touch or theme support |
| **3D Visualization Compatibility** | ❌ Not suitable. Very limited support for 3D rendering. No native OpenGL integration. Workarounds exist (like using a `Canvas` with images), but impractical. |
| **Best For** | Basic UIs, quick prototypes, or internal tools with no 3D needs |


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


