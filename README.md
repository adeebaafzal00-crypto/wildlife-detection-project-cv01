# Wildlife Detection from Camera Trap Images (Computer Vision Project)

##  Project Description
This project is a Computer Vision-based Wildlife Detection System that automatically identifies animals from camera trap images. The system uses a pretrained deep learning model (MobileNetV2) to classify images into different animal categories such as deer, tiger, elephant, fox, and bear.

The main goal is to reduce manual effort in wildlife monitoring and improve the speed and accuracy of animal identification from large datasets.

---

##  Project Files

- **train.py / notebook**  
  Contains model training code using transfer learning (MobileNetV2).

- **predict.py**  
  Used to test the model on new images and generate predictions.

- **dataset/**  
  Contains wildlife images used for training, validation, and testing.

- **model.pth**  
  Saved trained model after training process.

- **screenshots/**  
  Contains output results, accuracy graphs, and confusion matrix images.

---

##  Installation

Install required libraries:

```bash
pip install torch torchvision numpy matplotlib scikit-learn
