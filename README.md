# Wall-E

> Robots watch over the planet. You watch over your zones.

**Wall-E** is a **Django** web application with a **solarpunk** style: robots analyze the environment in different zones, report problems, then automatically send **repair robots** to fix them.

Each user manages **their own zones** and follows what happens there in real time.

---

## Preview

<!-- TO DO: add one or two screenshots -->
<!-- ![Dashboard](docs/screenshots/dashboard.png) -->
<!-- ![Zone details](docs/screenshots/zone.png) -->

---

## How it works

1. **Scout robots** collect data in each zone.
2. The data is sent to the website and a **problem is detected**.
3. The user receives a **notification**.
4. **Repair robots** are sent automatically to fix the zone.

### Detected problems

| Problem | Type |
|---|---|
| Drought | Environmental |
| Lack of oxygen | Environmental |
| Too much CO2 | Environmental |
| Wild animals | Random event |
| Problem on a passage or a bridge | Random event |

---

## Features

- Sign up and log in
- **Personal zones** for each user
- Data collection by the scout robots
- **Notifications** when a problem is detected
- **Automatic** dispatch of repair robots
- **Random events** to keep the simulation alive
- **Solarpunk** user interface

---

## Tech stack

| Technology | Used for |
|---|---|
| Python 3 | Main language |
| Django | Web framework (backend + templates) |
| SQLite | Database (default) |
| HTML / CSS / JavaScript | User interface |
<!-- TO DO: front-end libraries, maps, charts, etc. -->

---

## Getting started

### Requirements

- Python 3.10 or newer
- pip
- Git

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/wall-e.git
cd wall-e

# 2. Create and activate a virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Install the dependencies
pip install -r requirements.txt

# 4. Apply the migrations
python manage.py migrate

# 5. (Optional) Create an admin account
python manage.py createsuperuser

# 6. Run the server
python manage.py runserver
```

The application is then available at **http://127.0.0.1:8000/**.

<!-- TO DO: if you have a command to load demo data, add it here -->
<!-- python manage.py loaddata demo.json -->

---

## Project structure

<!-- TO DO: replace with the real names of your apps -->

```
wall-e/
  manage.py
  requirements.txt
  walle/                Project configuration (settings, urls)
  zones/                Users' zones
  robots/               Scout and repair robots
  accounts/             Sign up, log in
  templates/            HTML templates
  static/               CSS, JS, images
```

---

## Team

<!-- TO DO: names of the 4 members -->

| Member | Role |
|---|---|
| Charles Pereira Cortes | <!-- role --> |
| <!-- name --> | <!-- role --> |
| <!-- name --> | <!-- role --> |
| <!-- name --> | <!-- role --> |

---

## License

School project, Haute École Libre de Bruxelles (HELB).
