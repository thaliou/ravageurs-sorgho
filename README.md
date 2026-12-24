# Reconnaissance des ravageurs du sorgho à partir de leurs dégâts

Projet 2 du cours *Principes et Techniques de Data Science* (Dr Ousmane KHOUMA)
Aliou THIAM et Adama FALL – Polytech Diamniadio (UAM), 2025-2026

**[Lire le rapport (PDF)](docs/Rapport_Ravageurs_Sorgho.pdf)** · **[Essayer l'application](https://sorghoscan.streamlit.app/)** · [Code de l'application et modèle](https://github.com/thaliou/sorghoscan)

Le paysan voit souvent le dégât sans voir l'insecte. À partir de la photo d'une feuille
ou d'une tige abîmée, le modèle propose le ravageur responsable.

![Application SorghoScan](docs/figures/application_sorghoscan.png)

## Résultats

Test : 97 images, toutes de sorgho, jamais vues pendant l'entraînement.

| Modèle | Accuracy | F1 macro |
|---|---|---|
| MobileNetV2 | 94,8 % | 0,935 |
| **EfficientNetB0** | **95,9 %** | **0,945** |

![Matrice de confusion](docs/figures/matrice_confusion_EfficientNetB0.png)

## Limites

- **4 classes seulement** : pucerons, chenille légionnaire d'automne, foreurs de tige, plante saine.
  Cœur mort, panicule vide et criquets sont exclus, faute d'images.
- **Petites classes** : 7 images de test pour la chenille et 8 pour les foreurs.
- **Dépendance aux sources** : 91,7 % sur les 24 photos de test venant du web, contre 97,3 % sur les datasets publics.
- **Photos hors sujet** : elles peuvent recevoir une confiance élevée.

Le détail est dans les sections 6 et 7 du rapport.

## Démarche

| Notebook | Rôle |
|---|---|
| `01_collecte` | Collecte web en plusieurs langues, journal des URL |
| `02a_calibration` | Accord entre les deux annotateurs (kappa de Cohen = 0,92) |
| `02b_tri` | Outil de tri manuel à boutons |
| `02_nettoyage_EDA` | Contrôle, doublons (pHash), description du jeu |
| `03_entrainement_evaluation` | Transfert d'apprentissage, évaluation, analyse par source |

- `docs/` : rapport, liste des ravageurs et de leurs dégâts, plan de collecte, figures, résultats
- `data/metadata.csv` : description de chaque image retenue
- `data/journal_collecte.csv` : origine de chaque image collectée sur le web
- `data/collecte_manuelle.csv` : images choisies à la main

## Données

**Les photos ne sont pas dans ce dépôt**, car la licence de beaucoup d'entre elles est inconnue.
Pour la même raison, elles ont été retirées des sorties des notebooks.

Datasets publics utilisés :
- AphidSeg, Rahman et al. (2024), [doi 10.7910/DVN/N3YJXG](https://doi.org/10.7910/DVN/N3YJXG)
- Image Safari – sorgho, [Project-AgML](https://huggingface.co/datasets/Project-AgML/image_safari_sorghum_ciat_arusha), CC BY-SA 4.0

## Relancer

Les notebooks sont prévus pour Google Colab, avec un dossier Google Drive `Projet_Ravageurs_Sorgho`
contenant les images. Sans ces images, ils se lisent avec leurs résultats mais ne se relancent pas.
