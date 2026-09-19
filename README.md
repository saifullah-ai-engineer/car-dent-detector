# 🚗 Car Dent Detector

An AI-powered tool that detects and classifies dents on car images using computer vision. It automatically highlights damaged areas with bounding boxes and labels the dent type — streamlining vehicle inspections for car owners, mechanics, and insurance companies.

---

## 🛠️ Features

* Detects dents in car images
* Draws bounding boxes around damaged areas
* Classifies dent severity (e.g., minor, moderate, severe)
* Runs on a pre-trained PyTorch model (`best.pt`)

---

## 🚀 How to Run the Project

Follow these simple steps to get started:

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/car-dent-detector.git
cd car-dent-detector
```

### 2. Download and Extract the Model

* Download the pre-trained model file: `best.pt.zip`
* Unzip it inside the `models` folder:

```bash
unzip best.pt.zip -d models/
```

Make sure `best.pt` is inside the `models` directory.

### 3. Install Dependencies

Ensure you have Python 3.8+ and install the required packages using the requirements.txt:

```bash
pip install -r requirements.txt
```

### 4. Run the Application

To start the Gradio UI application and detect dents:

```bash
python src/main.py
```

This will launch a web interface where you can upload car images.

---

## 🧠 Model Info

* Framework: PyTorch
* Based on YOLOv8 for object detection
* Trained on a custom dataset of car dents

---

## 📂 Folder Structure

```
car-dent-detector/
│
├── src/
│   └── main.py              # Main detection script
├── models/
│   └── best.pt              # Pre-trained model (after unzipping)
├── requirements.txt         # Dependencies
├── runs/                    # Output images with results
└── README.md                # Project documentation
```

---

## 🤝 Contributing

Feel free to fork the repo, improve the model or UI, and submit a pull request!

---

## 📧 Contact

Have questions or suggestions? Open an issue or reach out at [saifullahrao089@gmail.com].
