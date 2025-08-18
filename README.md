# Chatbot Project (React + Flask API)

This project is a full-stack chatbot application with a **React frontend** and a **Flask backend (Google API 1.5)**.

---

## 🚀 Getting Started

### 1. **Clone the repository**

```bash
git clone https://github.com/manoharchippada/Chatbot.git
cd Chatbot
```

---

### 2. **Setup and Run Flask Backend**

Navigate to the backend folder:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies (update requirements.txt as needed)
pip install -r requirements.txt

# Run the Flask server
python app.py
```

By default, the backend runs on [http://localhost:5000](http://localhost:5000).

---

### 3. **Setup and Run React Frontend**

In a new terminal window:

```bash
cd frontend   # or root if package.json is here
npm install
npm run dev
```

The React app will start on [http://localhost:3000](http://localhost:3000) and will connect to your Flask backend (make sure it’s running).

---
