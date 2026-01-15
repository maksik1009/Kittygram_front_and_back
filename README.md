# Kittygram

Kittygram is a social media platform for cat lovers. It allows users to create profiles for their cats, share photos, track ages, and list their pets' various achievements.

## Tech Stack
- **Backend:** Python (Django & Django REST Framework)
- **Frontend:** JavaScript (React & Node.js)
- **Database:** SQLite (default for development)

---

## Project Structure
```text
Kittygram_front_and_back/
├── Kittygram_backend/    # Django REST Framework API
└── Kittygram_frontend/   # React Single Page Application

```

---

## Getting Started

### 1. Clone the Repository

```bash
git clone [https://github.com/your-username/your-repo-name.git](https://github.com/your-username/your-repo-name.git)
cd Kittygram_front_and_back

```

### 2. Backend Setup (API)

Navigate to the backend directory, set up a virtual environment, and start the server:

```bash
cd Kittygram_backend

# Create and activate virtual environment
python3 -m venv venv
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run migrations and start server
python manage.py migrate
python manage.py runserver

```

*The API will be available at: https://www.google.com/search?q=http://127.0.0.1:8000*

### 3. Frontend Setup

Open a **new** terminal window and navigate to the frontend directory:

```bash
cd Kittygram_frontend

# Install dependencies
npm install

# Start the development server
npm start

```

*The application will open in your browser at: http://localhost:3000*

---

## Core Features

* 🐾 **Cat Profiles:** Add your cats with details like name, age, and color.
* 🏆 **Achievements:** Keep a record of your cats' milestones and awards.
* 📸 **Photo Sharing:** Upload and display beautiful photos of your pets.
* 🔐 **Authentication:** Secure login system so only owners can edit their cats' data.
