# Digital Image Processing — Lab Notebooks

Lab assignments for **CS323: Digital Image Processing** at King Faisal University, College of Computer Sciences and Information Technology.

All labs are implemented in **Python** using OpenCV, NumPy, and Matplotlib inside Jupyter Notebooks.

---

## Labs Overview

| Lab | Topic | Key Concepts |
|-----|-------|-------------|
| [Lab 02](lab-02/) | Python & Library Fundamentals | NumPy arrays, Matplotlib, OpenCV basics |
| [Lab 03](lab-03/) | Point Processing & Histogram Manipulation | Image negatives, log/gamma transforms, histogram equalization, contrast stretching |
| [Lab 04](lab-04/) | Spatial Filtering | Convolution, correlation, box filter, Gaussian smoothing |
| [Lab 05](lab-05/) | Edge Detection | Finite differences, Prewitt, Sobel, Laplacian, Canny operators |

---

## Tech Stack

- **Language:** Python 3
- **Libraries:** OpenCV (`cv2`), NumPy, Matplotlib
- **Environment:** Jupyter Notebook (Anaconda Navigator)

---

## Setup

1. Install [Anaconda](https://www.anaconda.com/)
2. Clone the repository:
   ```bash
   git clone https://github.com/ranaalsubaie/digital-image-processing.git
   cd digital-image-processing
   ```
3. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Open any lab folder and run the `.ipynb` file

---

## Lab Details

### Lab 02 — Python & Library Fundamentals
Introduction to the core scientific Python libraries used throughout the course:
- **NumPy:** arrays, indexing, slicing, reshaping
- **Matplotlib:** image display, plotting pixel values
- **OpenCV:** reading, displaying, and basic manipulation of images

### Lab 03 — Point Processing & Histogram Manipulation
Pixel-level intensity transformations applied to enhance image quality:
- Image negatives and color space transformations
- Log transform and Power-law (gamma) correction
- Contrast stretching
- Histogram equalization

### Lab 04 — Spatial Filtering
Neighborhood-based filtering techniques for image smoothing:
- Spatial correlation vs. convolution
- Box (averaging) filter
- Gaussian smoothing filter
- Applied using `cv2.filter2D` with custom kernels

### Lab 05 — Edge Detection
Detecting boundaries and sharp intensity changes in images:
- Finite difference derivatives
- Prewitt operator (horizontal & vertical)
- Sobel operator
- Laplacian of Gaussian (LoG)
- Canny edge detector

---

## Course Info

**Course:** CS323 — Digital Image Processing (Practical)
**Institution:** King Faisal University — College of Computer Sciences & Information Technology
