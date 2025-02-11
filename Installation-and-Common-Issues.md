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

**Quick Fix:**
1. Uninstall the incorrect `numpy` version:
   ```bash
   pip uninstall numpy
   ```
2. Install the compatible version:
   ```bash
   pip install numpy==1.26.4
   ```

---

