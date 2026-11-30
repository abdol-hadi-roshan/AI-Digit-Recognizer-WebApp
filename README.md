# 🧠 AI Handwritten Digit Recognizer (Live Web App)

An interactive, browser-based **Handwritten Digit Recognition Web Application** built with **HTML5 Canvas** and **JavaScript (ES6)**. It recognizes English digits (0–9) in real time directly in the browser with zero server latency.

🔗 **Live Demo:** [Try the Web App Online](https://github.io)

## ✨ Key Features
- **Interactive Drawing Canvas:** Draw any digit smoothly using a smartphone touchscreen or desktop mouse.
- **Smart Bounding-Box Cropping:** Automatically detects, crops, and scales the drawn digit into a normalized 16×16 feature matrix regardless of where it is drawn on the canvas.
- **Real-Time Vector Classification:** Uses **Cosine Similarity** across standardized MNIST digit templates to predict the digit and display a confidence score instantly (`Instant Mode`).
- **Mobile-Friendly Dark UI:** Clean, responsive interface deployed via **GitHub Pages** (`v1.0.0`).

## 🛠️ Technologies Used
- **HTML5 Canvas & CSS3**
- **JavaScript (ES6)** (Linear Algebra & Vector Similarity)
- **GitHub Pages** for live hosting

## 📂 Repository Structure
- `index.html` — Complete standalone web application including UI, canvas touch/mouse handlers, image preprocessing, and digit classifier.
- `README.md` — Project documentation and live demo link.

## 👤 Author
**Abdol Hadi Roshan** — [GitHub Profile](https://github.com)
