# Robotics Toolbox Installation & Common Issues

## Installation Guide
To install the Robotics Toolbox for Python, follow these steps:

1. **Clone the repository from GitHub**:
   ```bash
   git clone https://github.com/petercorke/robotics-toolbox-python.git
   ```
2. **Navigate to the directory**:
   ```bash
   cd robotics-toolbox-python
   ```
3. **Install the package**:
   ```bash
   pip install -e .
   ```

## Common Issues & Fixes

### Problem: Incompatible Versions of `numpy` and `matplotlib`

**Issue:**
- The toolbox installs `numpy` version `2.2.2` and `matplotlib` version `3.10.0`, leading to errors such as:
  - `ImportError: numpy.core.multiarray failed to import`
  - `AttributeError: _ARRAY_API not found`

**Fast Fix:**
1. Uninstall the incorrect `numpy` version:
   ```bash
   pip uninstall numpy
   ```
2. Install the compatible version:
   ```bash
   pip install numpy==1.26.4
   ```

### Problem: Resolved Links for `package://` URIs

**Issue:**

- Urchin may require resolving `package://` URIs for meshes, but ROS libraries needed for this are not available via PyPI.

**Fix:**

- A possible solution is to support resolving `package://` URIs via the following commit: 
[mmatl/urdfpy#50af0e1](https://github.com/mmatl/urdfpy/pull/2/commits/50af0e135aeea2db619ee96ea917e6147cff31e1)

### Problem: Swift Renderer Not Working (Issue #57)

**Issue:**

- The Swift renderer may fail to work correctly due to `RuntimeError: no running event loop`.

**Fast Fix:**

1. Install `websockets==13.1`:
   ```bash
   pip uninstall websockets
   pip install websockets==13.1
   ```

### Problem: Not Resolved Package Error in Pylance for Editable Install

**Issue:**

- This is a common issue when using packages installed directly from GitHub (or non-PyPI sources) in VS Code with Pylance. 

**Fast Fix:**

- Add following to the `setting.json`:

```bash
    "python.analysis.extraPaths": [
        "/home/vahid/Downloads/robotics-toolbox-python",
        "/home/vahid/Downloads/robotics-toolbox-python/roboticstoolbox",
        "/home/vahid/Downloads/swift",
        "/home/vahid/Downloads/spatialmath-python",
        "/home/vahid/Downloads/spa",
        "/home/vahid/Downloads/spatialgeometry",
    ]
```