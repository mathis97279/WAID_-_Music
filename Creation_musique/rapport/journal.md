# Journal de bord : décisions et justifications

À compléter à chaque phase. Pour chaque décision : ce qu'on a choisi, pourquoi, et quelle alternative a été écartée.

## Phase 1 : Exploration des données

### Jeu de données : EMOPIA 2.2
- **Choix :** EMOPIA (1 071 extraits MIDI de piano pop, 387 chansons, 4 émotions).
- **Pourquoi :** c'est le jeu de référence pour la génération de musique conditionnée par l'émotion, et le papier fournit une baseline LSTM à laquelle se comparer.
- **Alternatives écartées :** VGMIDI (seulement 200 morceaux étiquetés) ; XMIDI (très grand mais récent, mode d'annotation à vérifier, trop lourd pour Colab gratuit).

### Constats
- Classes à peu près équilibrées : de 23 % (Q1) à 29 % (Q4). Pas de rééquilibrage nécessaire.
- Extraits d'environ 40 s, ~230 notes en médiane, piano à deux mains (pas une simple mélodie).
- Les MIDI sont des transcriptions automatiques (GiantMIDI) : le tempo est fixé à 120 BPM pour tous et les notes ne sont pas calées sur les temps. Le vrai tempo vient des `REMI_events` fournis par les auteurs (avec des erreurs ponctuelles d'un facteur 2).
- **Énergie (arousal)** : très visible. Q1/Q2 contre Q3/Q4 : ~9 contre ~4 notes/s, vélocité ~77 contre ~53, tempo ~124 contre ~101 BPM.
- **Valence** : moins nette. % en majeur : Q1 80 %, Q2 25 %, Q3 46 %, Q4 74 %.

### Découpage train / validation / test
- **Choix :** 80 / 10 / 10 par chanson, avec `StratifiedGroupKFold` (graine 74). Résultat : 872 / 107 / 92 extraits.
- **Pourquoi par chanson :** éviter la fuite de données (le modèle reconnaîtrait la chanson plutôt que l'émotion).
- **Pourquoi la graine 74 :** parmi 300 graines, c'est celle qui respecte le mieux les proportions (écart max 3,6 points). La graine 42 donnait 13 % de Q2 en validation. Le critère ne regarde que les étiquettes, jamais un modèle.

### Conséquences pour la suite
- Tokeniser à partir de `REMI_events`, pour avoir le vrai rythme et le vrai tempo.
- Garder la vélocité (indice fort d'énergie).
- Augmenter les données par transposition (± 5 demi-tons) : il y a peu de données.
- Évaluer l'énergie et la valence séparément, en plus des 4 quadrants.

### Limites à discuter dans le rapport
- L'émotion est subjective : le modèle apprend l'émotion telle que perçue par les annotateurs d'EMOPIA.
- Le modèle peut apprendre des raccourcis (artefacts de transcription, style des interprètes) : le test d'écoute à l'aveugle sert de garde-fou.
- Étiquette par quadrant = simplification (pas d'intensité de l'émotion).

## Phase 2 : Tokenisation
*(à venir)*
