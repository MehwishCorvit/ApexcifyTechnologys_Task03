# Image Classifier using Teachable Machine

This project demonstrates how to use a **pre-trained image classification model** exported from **Google Teachable Machine** and run it using **Python**. The goal is to classify images (or webcam frames) into predefined categories without training a model from scratch.

---

## 📌 Project Overview

* **Model Type:** Image Classification
* **Model Source:** Google Teachable Machine
* **Programming Language:** Python
* **Framework:** TensorFlow / Keras
* **Use Case:** Educational mini-project for understanding AI image classification

Example classes may include:

* Happy Face
* Sad Face
* Any custom image categories trained in Teachable Machine

---

## 🛠️ Technologies Used

* Python 3.9+
* TensorFlow / Keras
* NumPy
* OpenCV (optional, for webcam input)
* Google Teachable Machine

---

## 📂 Project Structure

```
project-folder/
│
├── model/
│   ├── model.keras        # Converted Keras model
│   └── labels.txt         # Class labels
│
├── test_images/           # Images for testing
├── classifier.py          # Main Python script
├── requirements.txt       # Required libraries
└── README.md              # Project documentation
```

---

## ⚙️ Installation & Setup

1. **Clone the repository**

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

2. **Create a virtual environment (recommended)**

```bash
python -m venv venv
venv\Scripts\activate   # Windows
source venv/bin/activate  # macOS/Linux
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

---

## 📤 Exporting Model from Teachable Machine

1. Train an **Image Project** on Teachable Machine
2. Click **Export Model**
3. Choose **TensorFlow → Keras**
4. Download and extract the model
5. Place the `.keras` model file inside the `model/` folder

> ⚠️ Note: Keras 3 does **not support legacy SavedModel format** directly. Always export or convert to `.keras` or `.h5`.

---

## ▶️ How to Run the Project

### Image Classification

```bash
python classifier.py
```

The script will:

* Load the Teachable Machine model
* Read an input image or webcam frame
* Predict the class label
* Display the result

---

## 📊 Sample Output

```
Prediction: Happy Face
Confidence: 0.92
```

---

## 🎯 Learning Outcomes

* Understand what a machine learning model is
* Learn how image classification works
* Use a pre-trained model without training from scratch
* Integrate AI models into Python applications

---

## 🚀 Future Improvements

* Add GUI using Tkinter
* Add webcam-based real-time classification
* Improve UI with confidence bars
* Deploy as a web app using Flask or Streamlit

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit a pull request.

---

## 📜 License

This project is for **educational purposes only**.

---

## 👩‍💻 Author

Developed by **[Your Name]**
Internship / Academic AI Mini Project
