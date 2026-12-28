# Labo d'asservissement

Simulateur interactif d'automatique continue, en français. On règle un correcteur PID sur un synoptique de TP,
on voit le système bouger en 3D ou en 2D, et on lit la réponse temporelle, Bode, Nyquist, Black, Routh et les erreurs statiques.

**Site en ligne : https://khalilbelgacem.github.io/labo-asservissement/**

![Synoptique du moteur à courant continu](docs/captures/synoptique-moteur.png)

## Systèmes

| Système | Origine du modèle |
| --- | --- |
| Moteur à courant continu, vitesse et position | identifié sur trois relevés de TP |
| Antenne parabolique | sujet d'examen 2023 |
| Radar de poursuite, avec retour tachymétrique | sujet d'examen 2017 |
| Robot livreur, classe 0 et classe 1 | sujet d'examen 2023 |
| Drone en maintien d'altitude | modèle classique, valeurs choisies |
| Fonction de transfert libre | coefficients au choix |

## Aperçu

| Bode, Nyquist, Black | Réponse temporelle |
| --- | --- |
| ![Lieux de Bode, Nyquist et Black](docs/captures/bode-nyquist-black.png) | ![Dépassement du radar](docs/captures/temporel-radar.png) |

![Drone en maintien d'altitude](docs/captures/synoptique-drone.png)

## Ouvrir le site sans rien installer

Télécharger le dépôt, l'extraire, puis double-cliquer sur `index.html`.
Internet reste nécessaire : KaTeX, Three.js et les polices viennent du web.

## Lancer avec le serveur Python

Il faut Python 3.10 ou plus récent.

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # Linux ou macOS
pip install -r backend/requirements.txt
python -m uvicorn app.main:app --app-dir backend --port 8000
```

Puis ouvrir http://localhost:8000. Le bas de page indique alors que le serveur Python est connecté :
à chaque réglage, SciPy recalcule les marges et la stabilité, et le site affiche l'écart.
La documentation de l'API est sur http://localhost:8000/docs.

## Organisation

| Dossier ou fichier | Rôle |
| --- | --- |
| `index.html` | tout le site en un seul fichier, servi par GitHub Pages |
| `frontend/index.html` | page et styles, version découpée en fichiers pour lire le code |
| `frontend/js/engine.js` | calculs : polynômes, marges, Routh, erreurs, simulation (Runge-Kutta 4) |
| `frontend/js/systems.js` | modèles, paramètres, équations et questions d'examen |
| `frontend/js/charts.js` | graphes |
| `frontend/js/scene.js` | animations 3D (Three.js) et vue 2D |
| `frontend/js/app.js` | interface |
| `backend/app/control.py` | mêmes calculs avec NumPy et SciPy |
| `backend/app/main.py` | API FastAPI, sert aussi le site |

La simulation en direct tourne dans le navigateur : l'animation a besoin d'un résultat à chaque image,
ce qu'un aller-retour vers un serveur ne permet pas. Le serveur sert au contrôle et à l'API.

## Tests

```bash
npm test                          # Node 20 ou plus : 38 contrôles contre les corrigés
python -m pytest backend/tests    # 8 tests de l'API
```

## Modèle du moteur

Trois relevés de TP suffisent à l'identifier : gain K = 517 tr/mn/V, constante de temps τ = 0,165 s, retard de 10 ms,
commande limitée à ±3 V. L'unité du robot (mètres) et toutes les valeurs du drone sont des choix.

## Limites

- Le retard pur est exact en fréquentiel et en simulation ; pour les pôles et Routh, il est remplacé par Padé d'ordre 2.
- La limite de commande (saturation) agit seulement sur la simulation, pas sur les calculs linéaires.
- FT libre : degré du numérateur plus petit que celui du dénominateur, degré 8 au maximum.
