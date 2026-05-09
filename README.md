# 🌿 Plant Disease Prediction CNN Deep Learning Project

This project is an AI-powered web application that detects plant leaf diseases using a Convolutional Neural Network (CNN) model built with TensorFlow and Streamlit.

The application allows users to upload a plant leaf image and receive:

* Predicted plant disease name
* Confidence score
* Disease description
* Suggested solution/treatment

---

# 🚀 Features

* Plant disease classification using CNN
* Streamlit-based interactive web app
* TensorFlow deep learning model
* Image upload support
* Real-time disease prediction
* Confidence score visualization
* Disease information and solutions

---

# 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pillow (PIL)
* Streamlit

---

# 📂 Project Structure

```text
Plant Disease Prediction Project
│
├── app
│   ├── main.py
│   ├── class_indices.json
│   └── trained_model
│       └── plant_disease_prediction_model.h5
│
├── model_training_notebook
│   └── plant_disease_training.ipynb
│
├── dataset
│
└── README.md
```

---

# 📊 Dataset

Dataset used for training:

Kaggle Dataset:
[https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)

The dataset contains thousands of images of healthy and diseased plant leaves.

---

# 🧠 Trained Model

Download the trained model file from:

[https://drive.google.com/file/d/1rKh-IElSdHTqax7XdfSdZTn-r8T_qWPf/view?usp=drive_link](https://drive.google.com/file/d/1rKh-IElSdHTqax7XdfSdZTn-r8T_qWPf/view?usp=drive_link)

After downloading:

1. Rename the file if needed:

```text
plant_disease_prediction_model.h5
```

2. Place it inside:

```text
app/trained_model/
```

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone <your-repository-link>
cd <project-folder>
```

---

## 2. Create Virtual Environment

```bash
python -m venv .venv
```

Activate environment:

### Windows

```bash
.venv\Scripts\activate
```

---

## 3. Install Dependencies

```bash
pip install tensorflow streamlit pillow numpy
```

---

# ▶️ Run the Application

Go to the app folder:

```bash
cd app
```

Run Streamlit app:

```bash
streamlit run main.py
```

---

# 🌐 Application Output

The app will open in your browser:

```text
http://localhost:8501
```

Users can:

* Upload plant leaf images
* Predict plant disease
* View confidence score
* Read disease information and treatment suggestions

---

# 🖼️ Sample Prediction

Example:

* Tomato Late Blight
* Tomato Healthy
* Potato Early Blight
* Pepper Bell Bacterial Spot

---

# 📌 Future Improvements

* Add more plant species
* Improve model accuracy
* Deploy on Streamlit Cloud
* Add multilingual support
* Add fertilizer recommendation system

---

# 👨‍💻 Author

Developed as a Deep Learning Project using CNN and TensorFlow.

---

# 📜 License

This project is open-source and available for educational purposes.

