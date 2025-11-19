MEDICAL IMAGE ANALYSIS WITH MONAI (TRANSFER LEARNING & GRADCAM)
==================================================

DESCRIPTION
This project uses the MONAI framework for medical image analysis.
It implements an advanced Deep Learning pipeline featuring Transfer Learning to improve training efficiency and GradCAM for model interpretability.

CONTENTS OF THE WORKFLOW
1. Setup & Preprocessing:
   - Loading medical image datasets.
   - Applying data augmentation and transforms.

2. Transfer Learning:
   - Loading a pre-trained neural network (using weights from a large-scale dataset).
   - Fine-tuning the model layers for the specific medical task.

3. Training Loop:
   - Optimization using PyTorch.
   - Loss function calculation and validation steps.

4. Interpretability (GradCAM):
   - Implementation of Gradient-weighted Class Activation Mapping (GradCAM).
   - Visualizing heatmaps to explain the model's decisions (showing which parts of the image are most important for the prediction).

5. Evaluation:
   - Performance metrics computation.
   - Visualization of input images, ground truth, and model predictions alongside attention maps.

PREREQUISITES
- Python 3.9.7
- Jupyter Notebook
- GPU support (CUDA) is highly recommended.

REQUIRED LIBRARIES
- MONAI
- PyTorch / Torchvision
- NumPy
- Matplotlib

HOW TO RUN
1. Install dependencies:
   pip install monai torch matplotlib jupyter

2. Launch Jupyter Notebook:
   jupyter notebook

3. Open 'Notebook_MONAI.ipynb' and execute cells sequentially.