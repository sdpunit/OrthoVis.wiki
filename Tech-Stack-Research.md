# Front-end Tech-stack Research

This page serves as research documentation for making tech-stack decisions. This research is essential in understanding what front-end frameworks will be most applicable to the backend of the application (python).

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
- PySide6 is LGPL licensed (more flexible than PyQt's GPL) => we might want to use PySide6

### Kivy

| Category | Details |
|---------|---------|
| **Pros** | ✦ Cross-platform (Windows/Linux/macOS/mobile)<br>✦ Touch support<br>✦ Custom, animated UI<br>✦ GPU-accelerated rendering |
| **Cons** | ✦ Non-native look<br>✦ Uses its own event loop and layout system<br>✦ Steep learning curve if unfamiliar with KV language |
| **3D Visualization Compatibility** | ✅ Moderate support. Has `Kivy3D`, and custom 3D rendering via OpenGL possible, but more effort than Qt.<br>Not designed specifically for scientific visualization. |
| **Best For** | Custom touch apps, cross-platform UIs, or where unique design is important |

### Dear PyGui

### Tkinter

## 3D Visulasation Packages
- Introduce a couple packages, outline advantages and previous uses in similar applications
- pros and cons etc.

## Conclusion
- provide recommendation to the team

**Pictures and examples should be included?**


