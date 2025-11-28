Installation.md
# Installation & Setup

## Backend Setup
```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload


API erreichbar unter: http://localhost:8000

API-Dokumentation: http://localhost:8000/docs

Frontend Setup (optional)
cd frontend
npm install
npm run dev

ESP32 Setup

WiFi und API-Key anpassen in wifi_setup.cpp

Flashen via PlatformIO:

cd esp32
pio run --target upload


---

# **Projektstruktur.md**
```markdown
# Projektstruktur



/project-root
├── backend/
│ ├── main.py
│ ├── core/
│ ├── modules/
│ └── requirements.txt
├── frontend/
│ ├── src/
│ └── package.json
├── esp32/
│ ├── main/
│ ├── wifi_setup.cpp
│ └── platformio.ini
└── README.md