# Wall-E

> Des robots veillent sur la planète. Toi, tu veilles sur tes zones.

**Wall-E** est une application web **Django** au style **solarpunk** : des robots analysent l'environnement de différentes zones, signalent les problèmes, puis envoient automatiquement des **robots réparateurs** pour les régler.

Chaque utilisateur gère **ses propres zones** et suit en direct ce qui s'y passe.

---

## Aperçu

<!-- À COMPLÉTER : ajoute une ou deux captures d'écran -->
<!-- ![Tableau de bord](docs/screenshots/dashboard.png) -->
<!-- ![Détail d'une zone](docs/screenshots/zone.png) -->

---

## Comment ça marche ?

1. Des **robots analyseurs** relèvent des données dans chaque zone.
2. Les données remontent sur le site et un **problème est détecté**.
3. L'utilisateur reçoit une **notification**.
4. Des **robots réparateurs** sont envoyés automatiquement pour traiter la zone.

### Problèmes détectés

| Problème | Type |
|---|---|
| Sécheresse | Environnemental |
| Manque d'oxygène | Environnemental |
| Trop de CO2 | Environnemental |
| Animaux sauvages | Événement aléatoire |
| Problème sur un passage / un pont | Événement aléatoire |

---

## Fonctionnalités

- Inscription et connexion
- **Zones personnelles** pour chaque utilisateur
- Relevés de données par les robots analyseurs
- **Notifications** lorsqu'un problème est détecté
- Envoi **automatique** de robots réparateurs
- **Événements aléatoires** pour rendre la simulation vivante
- Interface au style **solarpunk**

---

## Technologies

| Technologie | Utilisation |
|---|---|
| Python 3 | Langage principal |
| Django | Framework web (backend + templates) |
| SQLite | Base de données (par défaut) |
| HTML / CSS / JavaScript | Interface |
<!-- À COMPLÉTER : librairies front, cartes, graphiques, etc. -->

---

## Installation

### Prérequis

- Python 3.10 ou plus récent
- pip
- Git

### Étapes

```bash
# 1. Cloner le dépôt
git clone https://github.com/<ton-utilisateur>/wall-e.git
cd wall-e

# 2. Créer et activer un environnement virtuel
python -m venv venv
# Windows
venv\Scripts\activate
# macOS / Linux
source venv/bin/activate

# 3. Installer les dépendances
pip install -r requirements.txt

# 4. Appliquer les migrations
python manage.py migrate

# 5. (Optionnel) Créer un compte administrateur
python manage.py createsuperuser

# 6. Lancer le serveur
python manage.py runserver
```

L'application est ensuite accessible sur **http://127.0.0.1:8000/**.

<!-- À COMPLÉTER : si vous avez une commande pour générer des données de démo, ajoutez-la ici -->
<!-- python manage.py loaddata demo.json -->

---

## Structure du projet

<!-- À COMPLÉTER : adapte avec les vrais noms de vos apps -->

```
wall-e/
  manage.py
  requirements.txt
  walle/                # Configuration du projet (settings, urls)
  zones/                # Zones des utilisateurs
  robots/               # Robots analyseurs et réparateurs
  accounts/             # Inscription, connexion
  templates/            # Templates HTML
  static/               # CSS, JS, images
```

---

## Équipe

- SMIDTS Matthias
- PEREIRA CORTES Charles
- DANG Jason
- EL SIN Adel
- GUEDOUAR Victor

## Licence

Projet réalisé dans un cadre scolaire — Haute École Libre de Bruxelles (HELB).
