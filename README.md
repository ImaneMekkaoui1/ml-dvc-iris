<div align="center">

# Iris MLOps — du dataset au modèle de production

**Versionnement des données · Pipeline reproductible · CI/CD · Promotion conditionnelle**

[![CI/CD](https://github.com/ImaneMekkaoui1/ml-dvc-iris/actions/workflows/mlops-pipeline.yml/badge.svg?branch=main)](https://github.com/ImaneMekkaoui1/ml-dvc-iris/actions/workflows/mlops-pipeline.yml)
![Python](https://img.shields.io/badge/Python-3.11-3776AB)
![DVC](https://img.shields.io/badge/DVC-3.63.0-945DD6)
![Docker](https://img.shields.io/badge/Docker-29.7.2-2496ED)
![Storage](https://img.shields.io/badge/Backblaze_B2-EU_Central-C92828)

**Imane Mekkaoui — Master SDIA**  
Module MLOps · Pr. Soufiane HAMIDA · Décembre 2026

[Exécution finale](https://github.com/ImaneMekkaoui1/ml-dvc-iris/actions/runs/48986161524) · [Pull Request #1](https://github.com/ImaneMekkaoui1/ml-dvc-iris/pull/1)

</div>

## Présentation

Ce projet met en œuvre les exercices 1 et 4 du chapitre DVC : configuration d'un stockage local puis distant, versionnement des données et des modèles, automatisation du pipeline Iris avec GitHub Actions et CML, containerisation et promotion du meilleur modèle Random Forest. Le modèle final est publié sous forme d'image dans GitHub Container Registry (GHCR).

| Indicateur final | Résultat observé |
|---|---:|
| Accuracy sur le test (30 observations) | **96,67 %** |
| Accuracy sur les données complètes (150 observations) | **99,33 %** |
| Profondeur du modèle de production | **4** |
| Exécution finale CI/CD | **2 jobs réussis** |

## Architecture

```mermaid
flowchart LR
    G[GitHub: code, lock, métriques] --> CI[GitHub Actions]
    B[(Backblaze B2 privé)] -->|dvc pull| CI
    CI --> P[prepare]
    P --> T[train]
    T --> E[evaluate]
    E --> D[deploy conditionnel]
    T --> D
    CI -->|Pull Request| C[Rapport CML]
    D -->|main uniquement: dvc push| B
    CI -->|main: git push après DVC| G
    B -->|modèle de production| I[Docker build]
    I --> R[(GHCR)]
```

Le dépôt conserve le code, la configuration, les empreintes des artefacts et les métriques. Les CSV et les modèles sont gérés par DVC. Le remote `localremote` reste disponible pour l'exercice initial ; `b2remote` est le remote par défaut. Après promotion du nouveau modèle, la synchronisation finale attestée concerne B2.

## Structure du projet

```text
.
├── .dvc/config                 # Remotes sans secrets
├── .github/workflows/mlops-pipeline.yml
├── data/iris.csv.dvc            # Entrée brute suivie par DVC
├── scripts/
│   ├── download_iris.py
│   ├── preprocess.py
│   ├── generate_cml_report.py
│   └── deploy.py
├── src/
│   ├── train.py
│   └── evaluate.py
├── metrics/                    # JSON suivis par Git
├── models/                     # Artefacts suivis par DVC
├── dvc.yaml                    # Définition du pipeline
├── dvc.lock                    # Empreintes des dépendances et sorties
├── params.yaml
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitattributes
└── README.md
```

## Reproduire le projet

### Installation (macOS / Linux)

```bash
git clone https://github.com/ImaneMekkaoui1/ml-dvc-iris.git
cd ml-dvc-iris
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
dvc --version
```

### Authentification B2 (macOS, zsh)

Obtenir une clé d'application autorisée sur le bucket auprès de sa propriétaire, via un canal sécurisé. Ne jamais utiliser la clé maître. Dans le terminal courant :

```zsh
read -rs 'AWS_ACCESS_KEY_ID?Key ID : '; echo
export AWS_ACCESS_KEY_ID
read -rs 'AWS_SECRET_ACCESS_KEY?Application Key : '; echo
export AWS_SECRET_ACCESS_KEY
export AWS_DEFAULT_REGION=eu-central-003
export AWS_REQUEST_CHECKSUM_CALCULATION=when_required
export AWS_RESPONSE_CHECKSUM_VALIDATION=when_required
```

Le remote `b2remote` utilise `https://s3.eu-central-003.backblazeb2.com` et le préfixe `dvc-storage/iris`. Le bucket est privé ; le clonage Git seul ne donne pas accès aux artefacts.

```bash
dvc pull
dvc repro
dvc dag
dvc metrics show
dvc status -c -r b2remote
python scripts/generate_cml_report.py
```

Pour une modification destinée à `main`, publier les artefacts avec `dvc push` **avant** de publier le nouveau `dvc.lock` avec `git push`. Ne pas supprimer le cache pour tester la restauration tant que la synchronisation du remote n'est pas confirmée.

## Pipeline DVC

| Stage | Entrées principales | Sorties |
|---|---|---|
| `prepare` | `iris.csv`, script de prétraitement | `iris_preprocessed.csv` (StandardScaler) |
| `train` | CSV prétraité, `params.yaml` | `random_forest.pkl`, métriques d'entraînement et importances |
| `evaluate` | Modèle, CSV prétraité | Accuracy globale, précision, recall et F1 par classe |
| `deploy` | Modèle candidat, métriques d'évaluation | `production_model.pkl`, `best_metrics.json` |

Les sorties de `deploy` sont persistantes (`persist: true`) afin de préserver le meilleur modèle et sa métrique de référence lors d'une nouvelle exécution. Les métriques JSON sont suivies dans Git (`cache: false`). Le CSV prétraité, initialement suivi par un fichier `.dvc` individuel, est désormais une sortie du stage `prepare`.

## Expérimentations et décision de promotion

Paramètres communs : `n_estimators=100`, `random_state=42`, `test_size=0.2`. Le dataset comprend 150 observations, quatre variables et trois classes équilibrées.

| `max_depth` | Accuracy test | Accuracy full data | Décision |
|---:|---:|---:|---|
| 5 | 93,33 % | 98,67 % | Premier modèle promu |
| 2 | 90,00 % | 96,00 % | Refusé, modèle de production conservé |
| **4** | **96,67 %** | **99,33 %** | **Promu après fusion de la PR #1** |

Lors du test dégradé, le modèle candidat a pris l'empreinte `f560bd39a088837dbeb87d2a81a7e21b`, tandis que celle du modèle de production est restée `4a31111931b085f0723924e7b24dd796`. Cela confirme la conservation du modèle initial, et non uniquement l'affichage d'un message de refus.

Le critère de promotion de l'atelier est `accuracy_full_data`, avec amélioration strictement supérieure. Cette métrique inclut les observations d'entraînement : elle n'est pas un score de généralisation indépendant. Dans un système réel, la sélection devrait reposer sur un jeu de validation indépendant et le scaler être ajusté uniquement sur l'entraînement.

## CI/CD et CML

| Événement | `run-pipeline` | `build-and-push-image` |
|---|---|---|
| Pull Request interne | Récupération B2, reproduction, rapport CML dans la PR | Ignoré |
| Push sur `main` | Reproduction, résumé CML, publication DVC puis Git | Construction et publication GHCR |

Le workflow utilise Python 3.11, `iterative/setup-cml@v2` et trois secrets Actions : `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` et `AWS_DEFAULT_REGION`. `GITHUB_TOKEN` est fourni par GitHub. Les PR de forks ne disposent pas des secrets B2 ; le test a donc été réalisé sur une branche interne de confiance. Les identifiants ne sont pas inclus dans le code ou l'image.

**Exécutions vérifiées**

| Exécution | Résultat |
|---|---|
| [CI initiale sur main](https://github.com/ImaneMekkaoui1/ml-dvc-iris/actions/runs/48984594724) | Pipeline et image réussis (41 s et 1 min 52 s) |
| [PR #1 — profondeur 4](https://github.com/ImaneMekkaoui1/ml-dvc-iris/actions/runs/48985888333) | Pipeline réussi et commentaire CML publié |
| [CI après fusion](https://github.com/ImaneMekkaoui1/ml-dvc-iris/actions/runs/48986161524) | Pipeline et publication réussis (53 s et 1 min 39 s) |

## Docker et image de production

```bash
docker build -t ml-dvc-iris:latest .
docker run --rm \
  -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY \
  -e AWS_DEFAULT_REGION ml-dvc-iris:latest
```

Le test local a téléchargé trois fichiers, puis DVC a confirmé que le pipeline était à jour. Le chargement du modèle initial (profondeur 5) depuis l'image locale a été vérifié ; après fusion, la CI a publié l'image mise à jour :

```text
ghcr.io/imanemekkaoui1/ml-dvc-iris/iris-production:latest
```

Pour vérifier l'image publiée (connexion GHCR si le paquet est privé) :

```bash
docker pull ghcr.io/imanemekkaoui1/ml-dvc-iris/iris-production:latest
docker run --rm ghcr.io/imanemekkaoui1/ml-dvc-iris/iris-production:latest \
  python -c "import joblib; print(joblib.load('models/production_model.pkl'))"
```

Sur Mac Apple Silicon, ajouter `--platform linux/amd64` aux commandes Docker si l'image publiée ne propose que cette architecture. Le modèle final de profondeur 4 a été vérifié **localement après `dvc pull`** ; le téléchargement indépendant de l'image GHCR finale n'a pas encore été documenté. La publication GHCR, elle, est confirmée par le job réussi. L'image constitue un artefact de déploiement, et non une API de prédiction hébergée.

## Preuves d'exécution

<details>
<summary>Stockage B2 et pipeline DVC</summary>

![Bucket européen](docs/screenshots/01_bucket_europe.png)

![Configuration du remote](docs/screenshots/02_dvc_remote.png)

![DAG et métriques](docs/screenshots/03_pipeline_dvc.png)

</details>

<details>
<summary>Protection du meilleur modèle et Docker</summary>

![Refus de promotion](docs/screenshots/04_refus_modele.png)

![Rapport CML local](docs/screenshots/05_rapport_cml_local.png)

![Image Docker locale](docs/screenshots/06_image_docker.png)

</details>

<details>
<summary>GitHub Actions, Pull Request et déploiement final</summary>

![CI initiale](docs/screenshots/07_ci_initiale.png)

![Modification hyperparamètre](docs/screenshots/08_hyperparametre.png)

<img src="docs/screenshots/09_pull_request_cml.png" alt="Rapport CML et contrôles de la Pull Request" width="480">

![Fusion](docs/screenshots/10_merge.png)

![CI finale](docs/screenshots/11_ci_finale.png)

![Métriques et modèle final](docs/screenshots/12_validation_finale.png)

</details>

## Bilan

Les cinq objectifs de l'exercice 4 sont réalisés : stockage distant, CI/CD avec DVC et CML, Docker, test par Pull Request et promotion automatique du meilleur modèle. Le modèle final, de profondeur 4, est récupérable depuis Backblaze et sa publication sous forme d'image est attestée par GitHub Actions.

**Cadre pédagogique :** Exercices 1 et 4, chapitre 4 « DVC – Données et modèles », module MLOps, Pr. Soufiane HAMIDA.
