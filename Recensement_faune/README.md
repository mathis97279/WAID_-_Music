# Recenser la faune sauvage à partir d'images aériennes de drone

> **Problématique :** dans quelle mesure un modèle de détection peut-il compter, espèce par espèce, les animaux d'une savane à partir d'images et de vidéos de drone ?

## Le but du projet

À partir d'images ou de vidéos aériennes, le système doit :

1. **détecter** chaque animal dans l'image ;
2. **identifier son espèce** (éléphant, zèbre, girafe, gnou, buffle, etc.) ;
3. **le suivre** d'une image à l'autre pour ne pas le compter plusieurs fois ;
4. **produire un décompte par espèce** et, si la position GPS est connue, une **carte de densité**.

C'est un vrai cas d'usage en conservation : les recensements de faune sont aujourd'hui souvent faits à la main, à partir d'avions ou de photos, ce qui est long et coûteux.

## Données

- **WAID** (*Wildlife Aerial Images from Drone*) : jeu de données public d'images de drone annotées, utilisé pour valider le pipeline.
- Autres jeux possibles à comparer : Kuzikus (Namibie), SAVMAP, Aerial Elephant Dataset (licences et disponibilité à vérifier).
- Quelques vidéos de drone (buffles, éléphants) pour tester la partie suivi et comptage.

Les données ne sont pas versionnées sur GitHub (trop volumineuses) : elles se placent dans `data/` (voir l'arborescence ci-dessous).

## Comment on va le réaliser

1. **MVP** : détecter et compter les animaux sur des images fixes de WAID avec **YOLO** (v8 et suivants) ou **RT-DETR**, en découpant les images en tuiles avec **SAHI** pour ne pas perdre les petits animaux.
2. **Vidéo** : ajouter le suivi multi-objets (**ByteTrack** ou **BoT-SORT**) pour donner un identifiant stable à chaque animal et compter sans doublons.
3. **Carte de densité** : projeter les détections géoréférencées sur une carte avec **GeoPandas** ou QGIS.
4. **Évaluation** : précision, rappel et erreur de comptage (**MAE**) par espèce, en comparant avec des comptages humains.
5. **Démo** : une application **Streamlit** (ou Gradio) où l'on dépose une vidéo et où l'on obtient le décompte par espèce.

Pour les troupeaux très denses, on pourra comparer avec une approche par points ou par carte de densité (par exemple **HerdNet**).

## Principaux défis

- **Animaux minuscules** : quelques dizaines de pixels seulement.
- **Camouflage et ombres** : le sol de savane sèche ressemble beaucoup à un pelage.
- **Occlusions** : animaux sous les arbres ou serrés en troupeau.
- **Double comptage** : animaux qui bougent, recouvrement entre images.
- **Déséquilibre des classes** : beaucoup de zèbres et d'antilopes, très peu d'espèces rares.
- **Biais de détection** : même un bon modèle rate des animaux ; un vrai recensement combine la détection avec des méthodes statistiques.
- **Éthique** : la localisation d'espèces braconnées est une donnée sensible.

## Organisation du dossier

```
Recensement_faune/
├── data/
│   ├── raw/          # jeux de données téléchargés (WAID…), non versionnés
│   ├── processed/    # données converties au format YOLO, découpage train/val/test
│   └── videos/       # vidéos de drone de test, non versionnées
├── notebooks/        # exploration, entraînement, analyses
├── src/              # code réutilisable : détection, suivi, comptage, géoréférencement, évaluation
├── configs/          # configuration du jeu de données et des entraînements
├── app/              # démo Streamlit / Gradio
├── models/           # poids entraînés, non versionnés
├── outputs/
│   ├── figures/      # graphiques pour le rapport
│   └── predictions/  # prédictions et vidéos annotées, non versionnées
├── rapport/
│   └── journal.md    # journal de bord : décisions et justifications
└── requirements.txt
```

## Installation

```bash
pip install -r requirements.txt
```

Outils : Python, Ultralytics (YOLO / RT-DETR), SAHI, OpenCV, GeoPandas, Streamlit, Google Colab.
