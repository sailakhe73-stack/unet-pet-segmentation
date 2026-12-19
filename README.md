# unet-pet-segmentation
UNet Pet Segmentation is a deep learning project that uses the U-Net architecture to identify and segment cats and dogs from images at the pixel level. It uses the Oxford-IIIT Pet Dataset to achieve accurate image segmentation.
UNet Pet Segmentation (unet-pet-segmentation)
Overview
- What It Is
- A deep learning computer vision project that performs pixel-level image segmentation of cats and dogs using the U-Net architecture.
- Uses the Oxford-IIIT Pet Dataset, containing pet images and their corresponding segmentation masks.
- Demonstrates semantic image segmentation by separating pets from their backgrounds.
- What It Does
- Loads and preprocesses pet images and their corresponding segmentation masks.
- Resizes images and masks into a fixed input dimension for model training.
- Implements the U-Net encoder-decoder architecture for feature extraction and segmentation.
- Trains the model to generate pixel-wise segmentation masks.
- Evaluates segmentation performance using metrics such as IoU (Intersection over Union) and Dice Score.
- Displays original images, ground-truth masks, and predicted segmentation results for visual comparison.
- How It Is Made
- Built using Python and deep learning libraries such as TensorFlow/Keras or PyTorch.
- Uses convolutional layers, max pooling, upsampling, and skip connections in the U-Net architecture.
- Applies image preprocessing, normalization, and data augmentation to improve model performance.
- Uses Matplotlib and NumPy for visualization and numerical operations.
Dependencies
- Python
- TensorFlow / PyTorch
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Pillow
- Scikit-learn
Results Summary
Parameter	Description
Model	U-Net
Architecture	Encoder-Decoder CNN
Dataset	Oxford-IIIT Pet Dataset
Task	Image Segmentation
Input	Pet Images
Output	Pixel-level Segmentation Masks
Classes	Pet, Background
Evaluation Metrics	IoU, Dice Score
Application	Computer Vision and Object Segmentation
