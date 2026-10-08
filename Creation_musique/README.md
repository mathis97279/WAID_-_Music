# Générer de la musique qui transmet une émotion avec un LSTM

> **Problématique :** dans quelle mesure un réseau récurrent peut-il générer des mélodies qui transmettent une émotion choisie ?

## Le but du projet

L'utilisateur choisit une émotion, et un réseau de neurones récurrent (**LSTM**) compose une courte pièce de piano au format MIDI qui doit transmettre cette émotion.

Les émotions suivent le **modèle de Russell**, qui place une émotion selon deux axes : la **valence** (positive ou négative) et l'**énergie** (calme ou énergique). On obtient 4 émotions :

|  | Positive | Négative |
|---|---|---|
| **Énergique** | Q1 joyeux | Q2 tendu |
| **Calme** | Q4 serein | Q3 triste |

## D'où vient le projet

Le projet s'appuie sur l'article **EMOPIA** :

> H.-T. Hung, J. Ching, S. Doh, N. Kim, J. Nam, Y.-H. Yang. *EMOPIA: A Multi-Modal Pop Piano Dataset For Emotion Recognition and Emotion-based Music Generation.* ISMIR 2021. [arXiv:2108.01374](https://arxiv.org/abs/2108.01374)

Les auteurs y proposent un jeu de données d'environ 1 000 extraits de piano pop, chacun étiqueté avec l'une des 4 émotions, et l'utilisent pour générer de la musique conditionnée par une émotion, avec notamment un LSTM comme modèle de référence.

On reprend leurs **données** (licence CC BY-NC-SA 4.0, usage non commercial), mais on recode notre propre modèle en PyTorch récent.

## Comment on va le réaliser

1. **Explorer les données** : vérifier l'équilibre des émotions, observer ce qui distingue musicalement chaque émotion, et séparer les données en entraînement / validation / test.
2. **Préparer les données** : transformer chaque morceau en une suite de symboles (notes, durées, intensités) que le réseau peut lire.
3. **Entraîner le modèle** : un LSTM à 2 couches qui apprend à prédire la note suivante, en recevant l'émotion à chaque pas de temps.
4. **Générer** : composer un morceau note par note pour une émotion choisie, puis l'exporter en MIDI et en audio.
5. **Évaluer** : vérifier si l'émotion est transmise, en mesurant les morceaux générés, avec un classifieur d'émotion et avec un test d'écoute à l'aveugle.
6. **Plus tard** : adapter le modèle à la musique urbaine (trap, RnB, afro).

Outils : Python, PyTorch, Google Colab.
