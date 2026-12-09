# Retouche Express

▶️ [Voir la démo (https://youtu.be/f81JmkYT1pY)

Un petit outil pour Mac que j'ai développé pour moi : **Contrôle + Option + R** ouvre une fenêtre, tu colles un texte, et tu le corriges, le traduis, le raccourcis ou le rends plus poli grâce à l'IA (API Gemini de Google).

![Aperçu de Retouche Express (exemple simulé)](apercu.png)

## Installation

Il faut un Mac, Anaconda (ou Miniconda) et une clé API Gemini créée sur https://aistudio.google.com/apikey.

Télécharge le projet (bouton **Code**, puis **Download ZIP**), décompresse-le, puis ouvre un Terminal dans le dossier :

```bash
conda create -n retouche python=3.13 -y
conda activate retouche
pip install --only-binary=cryptography -r requirements.txt
touch cle_api.txt && open -e cle_api.txt
```

Colle ta clé dans le fichier qui s'ouvre, puis enregistre.

## Utilisation

```bash
python retouche.py
```

| Touche | Action |
|---|---|
| ⌃⌥R | Ouvrir la fenêtre |
| ⌘1 | Corriger |
| ⌘2 | Traduire (français / anglais) |
| ⌘3 | Raccourcir |
| ⌘4 | Plus poli |
| Échap | Cacher la fenêtre |

Le résultat est copié automatiquement.

## À savoir

- Le texte saisi est envoyé à l'API Gemini : évite les mots de passe et les documents confidentiels.
- Ne publie jamais ton fichier `cle_api.txt`.
- Chacun utilise sa propre clé et doit respecter les [conditions de l'API Gemini](https://ai.google.dev/gemini-api/terms), notamment en Europe, où elles imposent l'offre payante pour proposer une application à des utilisateurs.
