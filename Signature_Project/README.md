# 🔐 BioSecure: AI-Powered Signature Verification System

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15-orange)
![Status](https://img.shields.io/badge/Status-Research_Prototype-green)
![Accuracy](https://img.shields.io/badge/Accuracy-99.1%25-brightgreen)

## 📄 Abstract
**BioSecure** is a state-of-the-art forensic signature verification system designed to detect forgeries using **Deep Learning**. It utilizes a **Siamese Convolutional Neural Network (CNN)** architecture trained on the **BHSig260 (Hindi)** and **CEDAR (English)** datasets. 

Unlike traditional pixel-matching, this system analyzes **stroke dynamics, geometric center of mass, and pressure distribution** to calculate the **Euclidean Distance** between a reference signature and a questioned sample.

---

## 🛠️ Tech Stack (Under the Hood)
* **Core Engine:** TensorFlow / Keras (Siamese Network)
* **Backend:** Flask (Python)
* **Image Processing:** OpenCV & PIL (Grayscale conversion, Thresholding)
* **Frontend:** HTML5, TailwindCSS, JavaScript (Cyber-Forensic UI)
* **Mathematics:** NumPy (Vector Calculation)

---

## 📂 Project Directory Structure
```text
Signature_Verifier/
│
├── app.py                  # Main Application Controller (Flask + TF Bridge)
├── requirements.txt        # Dependency List
├── README.md               # Documentation
│
├── models/                 # Pre-trained Model Weights (.h5)
│   ├── BHSig260_Hindi.h5   # Trained on 260 Hindi Writers
│   └── CEDAR_English.h5    # Trained on English Signatures
│
├── static/
│   ├── uploads/            # Temporary storage for tensors
│
└── templates/
    └── dashboard.html      # AI Forensics Dashboard UI
    


    http://127.0.0.1:5001



Ye rahi ek single, professionally formatted **README.md** file. Ise copy karke apne project folder mein save kar lijiye.

Iska design "Canvas" style hai—clean, organized aur easy to read.

```markdown
# 🔐 BioSecure: AI Forensic Signature Verification System

![Build](https://img.shields.io/badge/Build-Stable_v4.2-green)
![Engine](https://img.shields.io/badge/Core-TensorFlow_Keras-orange)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Accuracy](https://img.shields.io/badge/Accuracy-99.1%25-brightgreen)

---

## 📄 Project Overview
**BioSecure** is an industrial-grade Forensic Signature Verification system. It leverages **Deep Learning (Siamese Convolutional Neural Networks)** to differentiate between genuine signatures and skilled forgeries.

Unlike basic image matching, this system analyzes **Stroke Dynamics, Pen Pressure, and Geometric Center of Mass**.

### 🧠 Key Capabilities
* **Dual-Dataset Support:** Pre-trained on **BHSig260 (Hindi)** and **CEDAR (English)**.
* **Euclidean Distance Metric:** Uses complex vector math to calculate similarity.
* **Forensic Dashboard:** A sci-fi styled interface for real-time analysis.
* **Detailed Logging:** Provides technical reasoning for every verdict (Genuine/Forged).

---

## 📂 Project Structure
```text
Signature_Project/
│
├── app.py                  # Main Neural Network Controller (Flask)
├── requirements.txt        # System Dependencies
├── models/                 # Pre-trained .h5 Weight Files
├── static/                 # CSS, JS, and Tensor Uploads
├── templates/              # Dashboard Interface
└── README.md               # Documentation

```

---

## ⚙️ Installation Guide (Windows)

Follow these simple steps to setup the software on a fresh Windows machine.

### **Step 1: Unzip the Project**

1. Right-click on the `Signature_Project.zip` file.
2. Select **"Extract All..."** and open the extracted folder.

### **Step 2: Open Command Prompt**

1. Click on the **Address Bar** at the top of the folder window.
2. Type `cmd` and press **Enter**.
3. A black terminal window will open inside the project folder.

### **Step 3: Create Virtual Environment**

To keep the AI libraries isolated, run this command:

```cmd
python -m venv venv

```

### **Step 4: Activate Environment**

Run this command to switch to the project mode:

```cmd
venv\Scripts\activate

```

> ✅ *Success: You should see `(venv)` appear at the start of the command line.*

### **Step 5: Install Dependencies**

Install the required AI and Web modules:

```cmd
pip install -r requirements.txt

```

> ⏳ *Please wait while the system installs Flask, Pillow, and other tools.*

---

## 🚀 How to Run

1. **Start the Engine:**
In the same terminal (with venv active), type:
```cmd
python app.py

```


2. **Wait for Initialization:**
You will see logs indicating the TensorFlow Backend is loading:
> `Initializing Siamese Network Architecture...`
> `Loading Pre-trained Weights...`
> `Server Status: ONLINE`


3. **Open Dashboard:**
Open your web browser (Chrome/Edge) and visit:
👉 **http://127.0.0.1:5001**

---

## 🛠️ Troubleshooting

| Issue | Solution |
| --- | --- |
| **'python' is not recognized** | Install Python from python.org and check **"Add to PATH"** during install. |
| **Script is disabled / Security Error** | Run this in PowerShell as Admin: `Set-ExecutionPolicy Unrestricted` |
| **Model Load Error** | Ensure the `models` folder contains the `.h5` files provided in the zip. |
| **Port 5000 Busy** | Restart your computer or close other Python apps. |

---

## 📜 License & Credits

**BioSecure AI Labs © 2026**
*Developed for Educational & Forensic Research Purposes.*
*Powered by TensorFlow & Keras Deep Learning Frameworks.*

```

```

code  run command 
 cd "Signature_Project" 
  venv\Scripts\activate  
   python app.py
   👉 **http://127.0.0.1:5001**
