<div align="center">

PC Pulse
System Monitor Dashboard

Your computer's live vitals, in the browser — powered by a C engine, a Python/Flask messenger, an AI agent crew, and a hand-crafted web UI.

C
Python
Flask
JavaScript
License

</div>

Overview
PC Pulse is a real-time system monitor dashboard that turns your own PC's hardware data into a living web page. Every second, real CPU / RAM / disk / network numbers stream from Python into the browser, a small C program acts as the analysis "brain", and a crew of AI agents writes a full health report — displayed right on the dashboard.

It was built to demonstrate one clean idea: each language does the one job it is best at.

Layer
Technology
Job
Brain	C (engine/)	Formats uptime, computes the health verdict, generates advice
Messenger	Python / Flask + psutil	Reads real hardware stats, calls the C engine, serves JSON
Face	HTML / CSS / JS	Dark dashboard: live cards, canvas chart, animated UI
Analyst	CrewAI agents	Three agents (VitalWatch, DocTune, Scribe) write the health report

Features
Live stat cards — CPU, RAM, Disk and Network update every second, with bars that turn yellow at 70% and red at 90%
CPU history chart — 2-minute rolling line chart drawn on <canvas> with zero libraries
C-powered health verdict — a C program rates your PC low / moderate / high / critical and writes advice
AI Health Report — a CrewAI crew analyzes the stats and produces a markdown report with a health score out of 100
Graceful fallback — no API key? A built-in rule-based analyst writes the report instead, so the dashboard always works
Polished UI — staggered entrance animations, number "pop" updates, glowing title, shimmering bars, prefers-reduced-motion support
Uptime & battery — human-readable uptime from the C engine; battery status on laptops
Architecture
text
┌─────────────┐   stats    ┌──────────────┐   JSON    ┌─────────────┐
│  psutil      │ ────────► │  server.py   │ ───────► │  Browser     │
│  (hardware)  │           │  (Flask)     │           │  (HTML/CSS/JS)│
└─────────────┘            └──────┬───────┘           └─────────────┘
                                  │ subprocess
                                  ▼
                           ┌──────────────┐
                           │  pulsebrain  │
                           │  (C engine)  │
                           └──────────────┘
                                  │
                                  ▼
                           ┌──────────────┐
                           │  AI crew     │  VitalWatch → DocTune → Scribe
                           │  (CrewAI)    │  → reports/latest_report.md
                           └──────────────┘
Project Structure
text
├── engine/            # C engine (the "brain")
├── ai_crew/           # CrewAI agents + built-in fallback analyst
├── templates/         # index.html (dashboard structure)
├── static/            # style.css + script.js (UI + live updates)
├── server.py          # Flask server: stats API + report API
└── reports/           # AI-generated health reports land here
Getting Started
Prerequisites
Python 3.8+
GCC (e.g. MinGW-w64 on Windows, build-essential on Linux)
An LLM API key optional — only for the full CrewAI agents
1. Clone
bash
git clone https://github.com/PrimeEmre/System-Monitor-Dashboard--blog.git
cd System-Monitor-Dashboard--blog
2. Install Python dependencies
bash
pip install flask psutil
# optional, for the AI agents:
pip install crewai
3. Compile the C engine
bash
# inside the engine/ folder
gcc -O2 -Wall -o pulsebrain.exe pulsebrain.c    # Windows
gcc -O2 -Wall -o pulsebrain pulsebrain.c        # Linux / macOS
4. (Optional) Configure the AI crew
Create a .env file (never commit it):

env
OPENAI_API_KEY=sk-...
Without a key the dashboard automatically uses the built-in analyst.

5. Run
bash
python server.py
Open http://127.0.0.1:5000 — watch your PC breathe.

API
Endpoint
Description
GET /	The dashboard page
GET /api/stats	Live JSON: CPU, RAM, disk, network, battery + C-engine verdict
GET /api/report	Latest AI health report (crew report if present, else built-in analyst)

The AI Crew
Agent
Role
Responsibility
VitalWatch	System Metrics Analyst	Reads the stats, tags findings OK / WARNING / CRITICAL
DocTune	Optimization Advisor	Converts findings into safe, beginner-friendly actions
Scribe	Health Report Writer	Writes the final markdown report with a health score /100

The crew runs sequentially (VitalWatch → DocTune → Scribe), needs no tools, and its output is saved to reports/latest_report.md.

Try the C engine directly
bash
./pulsebrain UPTIME 189735
# {"uptime":"2d 4h 42m"}

./pulsebrain VERDICT 95 85 92 5400
# {"health":"critical","uptime":"1h 30m","advice":["CPU is maxed out - close heavy programs!", ...]}
Roadmap
Top 5 processes panel (psutil.process_iter)
Temperature readout (psutil.sensors_temperatures)
Sound alert when CPU stays above 95% for 10 seconds
Dark / light theme toggle
Contributing
Issues and pull requests are welcome — this project is meant to be learned from, so clear comments over clever code.

Author
Emre Guzel (@PrimeEmre)

License
Distributed under the MIT License. See LICENSE for more information.