# VisionAssist

Une lunette intelligente pour les personnes malvoyantes. Elle **détecte les obstacles** avec une caméra et un capteur ultrason, puis **les décrit à voix haute en français** dans un écouteur Bluetooth (par exemple « personne proche, à gauche »). Un **proche** suit le porteur en direct (position GPS, état de la lunette, alertes) depuis une **application web**. Une **application mobile** envoie la position du téléphone du porteur.

> 🎬 **Démo vidéo** : [Démo.mp4](Démo.mp4), à la racine du dossier. La vidéo montre le système complet en fonctionnement : détection, voix, suivi sur le dashboard.

---

## Sommaire

1. [Fonctionnalités](#fonctionnalités)
2. [Architecture](#architecture)
3. [Technologies](#technologies)
4. [Structure du dépôt](#structure-du-dépôt)
5. [Prérequis](#prérequis)
6. [Installation et lancement](#installation-et-lancement)
7. [Lancement rapide (démo)](#lancement-rapide-démo-une-fois-tout-installé)
8. [Utilisation (scénario complet)](#utilisation-scénario-complet)
9. [API principale](#api-principale)
10. [Tests](#tests)
11. [Démo et captures](#démo-et-captures)
12. [Documentation détaillée](#documentation-détaillée)
13. [Équipe](#équipe)

---

## Fonctionnalités

**Lunette (porteur)**
- Détection d'objets avec **YOLO11n** exporté en ONNX (320 px, sans PyTorch). Le modèle s'exécute sur un serveur, ou directement sur la Raspberry Pi en mode secours si le serveur ne répond pas.
- Position de l'objet (gauche / centre / droite) et distance mesurée par le capteur ultrason **SRF05**.
- Phrases en français prononcées par synthèse vocale (**Piper**, à défaut espeak-ng ou pyttsx3) dans un écouteur Bluetooth.
- Alerte immédiate côté ESP32-CAM (LED, et plus tard un moteur vibrant).
- GPS optionnel sur la Pi. Envoi périodique (~5 s) de l'état de la lunette au backend web.

**Application web (proche et admin)**
- Comptes avec authentification **JWT** et deux rôles : **proche** et **admin**.
- L'admin met les lunettes en stock (numéro de série, code d'appairage, clé secrète). Le proche **réclame** sa lunette avec le code d'appairage.
- Dashboard du proche : carte en direct (WebSocket), historique 24 h / 3 j / 7 j, export CSV, batterie, **zone de sécurité**, journal d'alertes, état de la caméra ESP32.
- Espace admin : vue d'ensemble, lunettes, utilisateurs, activité.
- Landing page avec un visualiseur 3D de la lunette (Three.js).

**Application mobile (téléphone du porteur)**
- Envoi de la position GPS toutes les 4 s, y compris écran verrouillé.
- File d'attente hors ligne persistante (jusqu'à 5000 positions), renvoyée au retour du réseau.

---

## Architecture

```text
            LUNETTE (porteur)                                   PC / serveur
┌──────────────────────────┐   Wi-Fi   ┌──────────────┐  HTTP  ┌──────────────────────────┐
│ ESP32-CAM + capteur SRF05│ ────────> │ Raspberry Pi │ ─────> │ Serveur YOLO (FastAPI)   │
│ photo, distance, alerte  │           │ client_pi.py │ <───── │ :8000  /api/detect       │
└──────────────────────────┘           │ voix Piper → │ phrase └──────────────────────────┘
                                       │ écouteur BT  │
                                       │ GPS (option) │ ── état lunette (~5 s) ──┐
                                       └──────────────┘                          │
                                                                                 ▼
     TÉLÉPHONE DU PORTEUR                                      APPLICATION WEB (proche)
┌──────────────────────────┐   HTTP    ┌──────────────────────────┐  WS  ┌──────────────────┐
│ mobile-tracker (Flutter) │ ────────> │ Backend FastAPI :8002    │ <──> │ Frontend React   │
│ position GPS toutes 4 s  │ /positions│ + PostgreSQL/PostGIS     │      │ (Vite) :5173     │
└──────────────────────────┘           │ + MQTT (Mosquitto)       │      │ carte en direct  │
                                       └──────────────────────────┘      └──────────────────┘
```

### Ports utilisés

| Service | Port |
| --- | --- |
| Serveur YOLO (détection) | **8000** |
| Backend web (API du dashboard) | **8002** |
| Frontend web (Vite) | **5173** |
| PostgreSQL / PostGIS (Docker) | **5433** |
| MQTT Mosquitto (Docker) | **1883** |
| ESP32-CAM | 80 (`http://visionassist-cam.local`) |

---

## Technologies

| Partie | Technologies |
| --- | --- |
| Vision et voix | Python, Ultralytics YOLO11n, ONNX Runtime, OpenCV, Piper TTS |
| Serveur de détection | FastAPI, Uvicorn, Docker |
| Matériel | Raspberry Pi 3, ESP32-CAM (Arduino), SRF05, module GPS (pyserial, pynmea2) |
| Backend web | FastAPI, SQLAlchemy, Alembic, PostgreSQL + PostGIS (GeoAlchemy2), JWT (python-jose), bcrypt, paho-mqtt |
| Frontend web | React 19, Vite, React Router, Axios, Leaflet (OpenStreetMap), Three.js (react-three-fiber), Motion |
| Mobile | Flutter / Dart (geolocator, flutter_background_service, permission_handler, shared_preferences) |
| Infrastructure | Docker Compose (PostGIS, Mosquitto) |

---

## Structure du dépôt

```text
VisionAssistProject/
├── Démo.mp4                  # Vidéo de démonstration
├── docs/                     # Guide complet (PDF) + doc du tableau de bord
├── lunette-serveur/          # Vision YOLO, voix, serveur de détection, Pi, ESP32, GPS
│   ├── vision/  voice/  iot/ serveur/  esp32/  modeles/  tests/
│   ├── client_pi.py          # Programme de la Raspberry Pi
│   ├── config.py             # Réglages centraux
│   └── etape1…7_*.py         # Étapes : test, export ONNX, détection, entraînement, voix, pipeline, benchmark
├── web/
│   ├── docker-compose.yml    # PostgreSQL/PostGIS + Mosquitto
│   ├── backend/              # API FastAPI (app/, alembic/, scripts/, tests/)
│   └── frontend/             # React + Vite (src/, tests/)
└── mobile-tracker/           # Application Flutter du porteur (lib/, android/, ios/)
```

---

## Prérequis

| Outil | Version | Utilisé pour |
| --- | --- | --- |
| Python | 3.12 à 3.14 (3.14 pour le backend web) | lunette-serveur, backend web |
| Node.js | 22 LTS | frontend web |
| Docker Desktop | récent | serveur YOLO, PostgreSQL, Mosquitto |
| Flutter | 3.24 ou plus | application mobile |
| Arduino IDE | avec la carte *AI Thinker ESP32-CAM* | firmware ESP32-CAM |
| Raspberry Pi OS | 64 bits | client lunette |

### Dépendances Python

| Fichier | Contenu |
| --- | --- |
| [lunette-serveur/requirements-pc.txt](lunette-serveur/requirements-pc.txt) | ultralytics, onnx, onnxruntime, opencv-python, piper-tts, pyttsx3, fastapi, pytest… |
| [lunette-serveur/requirements-pi.txt](lunette-serveur/requirements-pi.txt) | onnxruntime, opencv-python-headless, piper-tts, pyserial, pynmea2 (sans PyTorch) |
| [lunette-serveur/serveur/requirements-serveur.txt](lunette-serveur/serveur/requirements-serveur.txt) | fastapi, uvicorn, onnxruntime, opencv-python-headless (image Docker) |
| [web/backend/requirements.txt](web/backend/requirements.txt) | fastapi, sqlalchemy, alembic, geoalchemy2, psycopg, python-jose, bcrypt, paho-mqtt, pytest… |

Les dépendances JavaScript sont listées dans [web/frontend/package.json](web/frontend/package.json), et les dépendances Flutter dans [mobile-tracker/pubspec.yaml](mobile-tracker/pubspec.yaml).

---

## Installation et lancement

> Les commandes sont données pour **PowerShell sous Windows**, sauf celles de la Raspberry Pi (bash).
> Les dossiers régénérables (`venv/`, `.venv/`, `node_modules/`, `dist/`, `__pycache__/`) et les fichiers `.env` ne sont pas versionnés.

### 1. Base de données et MQTT (Docker)

```powershell
cd web
docker compose up -d          # PostgreSQL/PostGIS sur 5433, Mosquitto sur 1883
```

### 2. Backend web (port 8002)

Crée `web/backend/.env` :

```env
DATABASE_URL=postgresql+psycopg://visionassist:visionassist@localhost:5433/visionassist
SECRET_KEY=une-longue-chaine-aleatoire
MQTT_HOST=localhost
MQTT_PORT=1883
```

Puis, depuis `web\backend` :

```powershell
py -3.14 -m venv venv
.\venv\Scripts\python.exe -m pip install --upgrade pip
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m alembic upgrade head
.\venv\Scripts\python.exe -m scripts.create_admin            # une fois : crée le compte admin
.\venv\Scripts\python.exe -m uvicorn app.main:app --host 0.0.0.0 --port 8002 --reload
```

Pour vérifier : http://127.0.0.1:8002/health renvoie `{"status":"ok"}`, et http://127.0.0.1:8002/docs affiche la documentation Swagger.

### 3. Frontend web (port 5173)

Depuis `web\frontend` :

```powershell
Copy-Item .env.example .env       # VITE_API_URL=http://localhost:8002
npm.cmd install
npm.cmd run dev
```

Ouvre ensuite http://localhost:5173.

Autres commandes : `npm.cmd run build` (production), `npm.cmd run lint` (Oxlint), `npm.cmd run preview`.

### 4. Serveur de détection YOLO (port 8000)

Depuis `lunette-serveur`, avec Docker Desktop ouvert :

```powershell
.\autoriser_pare_feu.ps1      # une seule fois, PowerShell en administrateur
.\demarrer_serveur.ps1        # affiche l'adresse à donner à la Pi, ex. http://10.91.43.12:8000
.\arreter_serveur.ps1         # pour l'arrêter
```

Pour vérifier : http://127.0.0.1:8000/api/health répond `ok`.

### 5. ESP32-CAM

1. Dans l'Arduino IDE, choisis la carte **AI Thinker ESP32-CAM**, la partition **Huge APP (3MB No OTA)** et la vitesse 115200.
2. Ouvre [lunette-serveur/esp32/visionassist_cam/visionassist_cam.ino](lunette-serveur/esp32/visionassist_cam/visionassist_cam.ino) et renseigne `WIFI_SSID` et `WIFI_PASSWORD` (Wi-Fi en 2,4 GHz).
3. Téléverse le programme. Pour tester, ouvre `http://visionassist-cam.local/` : la page affiche la photo et la distance.

### 6. Raspberry Pi (client de la lunette)

```bash
bash installer_pi.sh                                     # une seule fois (5-10 min)
bash lancer_pi.sh http://IP_DU_PC:8000                   # avec le serveur YOLO
bash lancer_pi.sh http://IP_DU_PC:8000 --gps             # + GPS
bash lancer_pi.sh local                                  # sans serveur (YOLO sur la Pi)
bash lancer_pi.sh http://IP_DU_PC:8000 --web-backend http://IP_DU_PC:8002   # relie la lunette au dashboard
```

Pour relier la lunette au dashboard, définis sur la Pi l'identité donnée par l'admin :

```bash
export VISIONASSIST_DEVICE_SERIAL="LUNETTE-001"
export VISIONASSIST_DEVICE_KEY="la-cle-api-du-dispositif"
```

Le câblage, le dépannage et l'envoi des fichiers vers la Pi sont décrits dans [lunette-serveur/README.md](lunette-serveur/README.md).

### 7. Application mobile (téléphone du porteur)

```bash
cd mobile-tracker
flutter pub get
flutter devices
flutter run --release            # ou : flutter build apk --release
```

Dans l'application, l'URL du serveur est `http://IP_DU_PC:8002` (`http://10.0.2.2:8002` sur l'émulateur Android). Le jeton s'obtient sur le dashboard. Il faut aussi ouvrir le port 8002 dans le pare-feu Windows. La configuration iOS et Android est détaillée dans [mobile-tracker/README.md](mobile-tracker/README.md).

### Tester la vision sans matériel (PC)

```powershell
cd lunette-serveur
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements-pc.txt
python etape1_test_yolo.py                                   # test YOLO sur images_test/
python etape6_pipeline.py --source 0 --distance-cm 120       # webcam + voix
python client_pi.py --source images_test/ --serveur http://127.0.0.1:8000
python etape7_benchmark.py --model modeles/yolo26n_320.onnx  # compare YOLO11n et YOLO26n
```

---

## Lancement rapide (démo, une fois tout installé)

**Sur le PC : 4 fenêtres PowerShell**, Docker Desktop ouvert. Les chemins partent de la racine du projet.

```powershell
ipconfig                       # repérer l'adresse IPv4 du PC (ex. 10.18.128.248) = IP_DU_PC
```

| Fenêtre | Rôle | Commandes |
| --- | --- | --- |
| 1 | Base de données + MQTT | `cd web` puis `docker compose up -d` |
| 2 | Backend web (8002) | `cd web\backend`, `.\venv\Scripts\python.exe -m alembic upgrade head`, puis `.\venv\Scripts\python.exe -m uvicorn app.main:app --host 0.0.0.0 --port 8002 --reload` |
| 3 | Site web (5173) | `cd web\frontend` puis `npm.cmd run dev` (ajouter `-- --force` si Vite affiche une ancienne version) |
| 4 | Serveur YOLO (8000) | `cd lunette-serveur` puis `.\demarrer_serveur.ps1` |

**Sur la Raspberry Pi**, après connexion en SSH (PuTTY ou `ssh pi@pi.local`) :

```bash
cd ~/visionassist-pi

# Écouteur Bluetooth (remplacer par l'adresse MAC de l'écouteur)
bluetoothctl connect AA:BB:CC:DD:EE:FF
pactl set-default-sink bluez_output.AA_BB_CC_DD_EE_FF.1

# Identité de la lunette, donnée par l'admin dans /admin/devices
export VISIONASSIST_DEVICE_SERIAL="LUNETTES-001"
export VISIONASSIST_DEVICE_KEY="cle-materielle-de-la-lunette"

# lancer_pi.sh active lui-même le venv (.venv)
bash lancer_pi.sh http://IP_DU_PC:8000 --web-backend http://IP_DU_PC:8002
```

**Vérifications :**
- ESP32-CAM : `http://visionassist-cam.local` affiche la photo et la distance.
- Dashboard : `http://localhost:5173`, la lunette passe à « Connectées ».
- Téléphone : dans l'application mobile, l'URL est `http://IP_DU_PC:8002` et le jeton se génère dans *Mes lunettes*.

---

## Utilisation (scénario complet)

1. **L'admin** se connecte sur `/admin` et ajoute une lunette au stock. Le serveur génère un numéro de série, un **code d'appairage** et une **clé secrète** (affichée une seule fois). La clé est configurée sur la Pi (`VISIONASSIST_DEVICE_KEY`).
2. **Le proche** crée son compte (`/register`), puis réclame la lunette dans **Mes lunettes** avec le code d'appairage, le nom du porteur et un nom pour le dispositif.
3. Le proche génère le **jeton du téléphone** (Mes lunettes → *Téléphone du porteur (GPS)*) et le saisit dans l'application mobile du porteur.
4. **Le porteur** allume la lunette. La Pi envoie les images au serveur YOLO et énonce les obstacles. En parallèle, elle envoie l'état de la lunette au backend web, et le téléphone envoie la position.
5. **Le proche** suit le porteur en direct sur le dashboard : carte, état « Connectées », batterie, caméra ESP32, historique et alertes (sortie de zone de sécurité, batterie faible…).

| Route | Page |
| --- | --- |
| `/` | Page d'accueil (visualiseur 3D, démo de perception) |
| `/login`, `/register` | Connexion, inscription |
| `/app` | Vue d'ensemble du proche |
| `/app/location` | Carte, trajet, historique, export CSV |
| `/app/devices` | Jumelage, profil du porteur, zone de sécurité, jeton du téléphone |
| `/app/alerts` | Alertes et journal d'événements |
| `/app/settings`, `/app/help` | Paramètres du compte, aide |
| `/admin` (+ `devices`, `users`, `activity`) | Espace administrateur |

---

## API principale

**Serveur YOLO** (`:8000`)

| Méthode | Route | Rôle |
| --- | --- | --- |
| GET | `/api/health` | Santé du serveur |
| POST | `/api/detect` | Image → objets détectés + phrase en français |
| POST | `/api/detect-raw` | Détection brute |

**Backend web** (`:8002`, documentation complète sur `/docs`)

| Méthode | Route | Rôle |
| --- | --- | --- |
| POST | `/auth/register`, `/auth/login` | Inscription, connexion (JWT) |
| GET / PATCH | `/auth/me` | Profil de l'utilisateur |
| GET | `/devices` | Lunettes du proche |
| POST | `/devices/claim` | Réclamer une lunette (code d'appairage) |
| GET | `/devices/{id}/positions`, `/devices/{id}/events` | Historique, journal |
| GET / PUT / DELETE | `/devices/{id}/safety-zone` | Zone de sécurité |
| POST / DELETE | `/devices/{id}/phone-token` | Jeton du téléphone |
| POST | `/devices/ingest/{serial}` | Envoi de la lunette (en-tête `X-Device-Key`) |
| POST | `/positions` | Position envoyée par le téléphone (jeton du porteur) |
| WS | `/ws/devices/{id}` | Positions en temps réel |
| GET / POST / PATCH / DELETE | `/admin/...` | Vue d'ensemble, lunettes, utilisateurs, événements |

---

## Tests

| Partie | Commande (depuis le dossier) |
| --- | --- |
| lunette-serveur | `python -m pytest tests/ -v` |
| Matériel | `python test_esp32.py`, `python test_gps.py` |
| Backend web | `.\venv\Scripts\python.exe -m pytest -q` (bases SQLite isolées) |
| Frontend web | `node --test tests/device-status.test.js tests/api-client.test.js`, puis `npm.cmd run build` |
| Frontend (navigateur) | `node tests/browser-smoke.mjs` (Chrome sans fenêtre, captures dans `.qa/`) |
| Mobile | `flutter test` |

---

## Démo et captures

- **Vidéo de démonstration** : [Démo.mp4](Démo.mp4), à la racine du dossier (528 Mo). Elle n'est pas versionnée dans Git, car elle dépasse la limite de 100 Mo de GitHub.
- **Captures du dashboard** : lance le frontend avec `npm.cmd run dev -- --host 127.0.0.1 --port 15173 --strictPort`, puis `node tests/browser-smoke.mjs`. Les captures sont enregistrées dans `web/frontend/.qa/`, en quatre largeurs d'écran.
- **Illustrations du produit** : [web/frontend/src/assets/photos/](web/frontend/src/assets/photos/).

<p align="center">
  <img src="web/frontend/src/assets/photos/lunettes-produit.webp" alt="Lunette VisionAssist" width="420">
</p>

---

## Documentation détaillée

| Document | Contenu |
| --- | --- |
| [lunette-serveur/README.md](lunette-serveur/README.md) | Lunette : lancement sur 3 machines, câblage, liaison au dashboard, dépannage |
| [web/backend/README.md](web/backend/README.md) | Backend : venv, migrations, lancement, tests |
| [mobile-tracker/README.md](mobile-tracker/README.md) | Application mobile : jeton, hors ligne, Android/iOS, dépannage |
| [docs/web/tableau-de-bord-proche.md](docs/web/tableau-de-bord-proche.md) | Tableau de bord du proche : vues, règles d'alerte, format d'ingestion |
| [docs/VisionAssist_Guide_Complet_Enchainement_et_Parties_A_B_C.pdf](docs/VisionAssist_Guide_Complet_Enchainement_et_Parties_A_B_C.pdf) | Guide complet : acteurs, cycle de vie d'une lunette, étapes de développement |

---

## Équipe

- **Maissa Guezzi**
- **Mariem Werghemmi**
- **Jihen Kammoun**
