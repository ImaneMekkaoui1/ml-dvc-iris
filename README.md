# Exercice 1 – Configuration DVC (Projet Iris) – remote local puis Backblaze B2

Ce projet accompagne l'Exercice 1 du chapitre 4 (DVC) : configuration de DVC et préparation
du dataset *Iris*. On commence avec un **remote local** (`localremote`, dossier `../dvc_storage`),
puis on passe à un **stockage distant Backblaze B2** (compatible S3, remote `b2remote`).
Le document de référence est `Exercice_1_Configuration_DVC_B2.pdf`.

## 1. Prérequis

- Python 3.10+ (3.11 recommandé), `pip`, `git`
- Un compte Backblaze B2 gratuit (10 Go, sans carte bancaire) pour l'étape 8

## 2. Installation (Windows PowerShell)

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
dvc --version          # 3.63.0
```

Linux / macOS : `python3 -m venv .venv`, puis `source .venv/bin/activate`.

`requirements.txt` contient `dvc[s3]==3.63.0` (support S3, nécessaire pour B2) et
`pathspec<1` : DVC 3.63.0 dépend de `pathspec` sans borne haute, et `pathspec` 1.x a supprimé
une fonction interne utilisée par DVC (erreur `cannot import name '_DIR_MARK'`).

## 3. Étapes 1 à 7 – remote local

```powershell
git init
git add README.md .gitignore requirements.txt data/.gitkeep
git commit -m "Initial commit: create project structure"

dvc init                         # crée et indexe .dvc/config, .dvc/.gitignore, .dvcignore
git commit -m "Initialize DVC in project"

mkdir ../dvc_storage
dvc remote add -d localremote ../dvc_storage
git add .dvc/config
git commit -m "Configure local DVC remote"

python scripts/download_iris.py
dvc add data/iris.csv
git add data/.gitignore data/iris.csv.dvc scripts/download_iris.py
git commit -m "Add raw Iris dataset tracked by DVC"

python scripts/preprocess.py
dvc add data/iris_preprocessed.csv
git add data/iris_preprocessed.csv.dvc data/.gitignore scripts/preprocess.py
git commit -m "Add preprocessed Iris dataset tracked by DVC"

dvc push
Remove-Item data\iris_preprocessed.csv, data\iris.csv
Remove-Item -Recurse -Force .dvc\cache   # sinon dvc pull restaure depuis le cache, pas depuis le remote
dvc pull
```

## 4. Étape 8 – Backblaze B2

1. Créer le bucket **privé** `mlops-dvc-votrenom-2026` (région EU Central choisie à l'inscription),
   cycle de vie « Conserver uniquement la dernière version du fichier ». Relever l'endpoint
   affiché sur la fiche du bucket (ex. `s3.eu-central-003.backblazeb2.com`).
2. Créer la clé d'application **restreinte** `dvc-ci-key` : ce bucket uniquement, *Read and Write*,
   préfixe `dvc-storage/`. Noter `keyID` et `applicationKey` (affichée une seule fois).
   Jamais la *Master Application Key*.
3. Déclarer le remote B2 (remote par défaut) et versionner la configuration :

```powershell
dvc remote add -d b2remote s3://mlops-dvc-votrenom-2026/dvc-storage/iris
dvc remote modify b2remote endpointurl https://s3.eu-central-003.backblazeb2.com
dvc remote modify b2remote region eu-central-003
git add .dvc/config
git commit -m "Configure Backblaze B2 remote (default)"
```

4. Fournir les identifiants **hors de Git** :

Option A – variables d'environnement (terminal courant) :

```powershell
$env:AWS_ACCESS_KEY_ID = "<keyID>"
$env:AWS_SECRET_ACCESS_KEY = "<applicationKey>"
$env:AWS_DEFAULT_REGION = "eu-central-003"
$env:AWS_REQUEST_CHECKSUM_CALCULATION = "when_required"
$env:AWS_RESPONSE_CHECKSUM_VALIDATION = "when_required"
```

Option B – fichier `.dvc/config.local` (exclu de Git par `.dvc/.gitignore`) :

```powershell
dvc remote modify --local b2remote access_key_id "<keyID>"
dvc remote modify --local b2remote secret_access_key "<applicationKey>"
```

5. Pousser, vérifier, restaurer :

```powershell
dvc push                         # vers b2remote (remote par défaut)
dvc status -c                    # Cache and remote 'b2remote' are in sync.
Remove-Item data\iris.csv, data\iris_preprocessed.csv
Remove-Item -Recurse -Force .dvc\cache
dvc pull                         # restauration depuis B2
dvc remote list                  # les deux remotes coexistent
dvc remote default               # b2remote
dvc push -r localremote          # pousser explicitement vers le remote local
```

Dans la console B2 (*Browse Files*), les objets apparaissent sous `dvc-storage/iris/files/md5/`.

## 5. Sécurité

- Les identifiants B2 ne vont **jamais** dans Git (ni dans `.dvc/config`, ni dans le code).
- Si une clé fuit : la supprimer dans B2 (*Application Keys* → *Delete Key*) et en recréer une ;
  la retirer du dernier commit ne suffit pas (elle reste dans l'historique).
