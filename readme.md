# Sign-to-Text Translator

## Introduction

Sign-to-Text Translator is a real-time web application that converts sign language gestures into text using Deep Learning and Computer Vision. 
The system captures hand gestures through a webcam, processes them using an EfficientNet-B0 model, and displays the predicted text on the screen.

The main objective of this project is to reduce the communication gap between people with hearing or speech impairments and those who do not understand sign 
language.

---

## Features

- Real-time hand gesture recognition using a webcam
- Converts sign language gestures into text
- Deep Learning-based gesture classification
- User-friendly web interface
- Fast and accurate predictions
- Built using Flask and Python
- EfficientNet-B0 model for gesture recognition

---

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript

### Backend
- Python
- Flask

### Deep Learning
- PyTorch
- EfficientNet-B0

### Libraries
- OpenCV
- NumPy
- Pillow
- Torch
- Torchvision

---

## Project Structure

```
sign-to-text/
│
├── model/
│   └── efficientnet_model.pth
│
├── templates/
│   └── index.html
│
├── screenshots/
│   └── sign-to-text-demo.jpeg
│
├── app.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Installation

### Clone the repository

```bash
git clone https://github.com/sweety972/sign-to-text.git
cd sign-to-text
```

### Install the required packages

```bash
pip install -r requirements.txt
```

### Run the application

```bash
python app.py
```

### Open in your browser

```
http://127.0.0.1:5000
```

---

## How It Works

1. Start the application.
2. Allow access to the webcam.
3. Click the **Start** button.
4. Show a hand gesture in front of the camera.
5. The EfficientNet-B0 model predicts the corresponding sign.
6. The predicted text is displayed on the screen.

---

## Deep Learning Model

This project uses the EfficientNet-B0 Convolutional Neural Network (CNN) model for hand gesture classification. 
The model is trained to recognize static sign language gestures and generate accurate predictions in real time.

---

## Screenshot

Place your project screenshot inside the `screenshots` folder and include it using:

```markdown
![Sign-to-Text Translator](screenshots/sign-to-text-demo.jpeg)
```

---

## Requirements

Install all required packages using:

```bash
pip install -r requirements.txt
```

Main libraries used:

- Flask
- PyTorch
- Torchvision
- OpenCV
- NumPy
- Pillow
- efficientnet_pytorch

---

## Applications

- Sign language communication
- Educational purposes
- Assistive technology
- Human-computer interaction
- Accessibility solutions

---

## Future Enhancements

- Support dynamic sign language recognition
- Convert text into speech
- Recognize complete words and sentences
- Develop a mobile application
- Improve recognition accuracy
- Support multiple sign languages

---

## Author

**Sweety**

GitHub: https://github.com/sweety972

---

## License

This project is licensed under the MIT License.
