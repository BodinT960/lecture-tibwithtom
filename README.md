# lecture-tibwithtom

Fichiers audio du bouton « Lire à haute voix » de [tibwithtom.com](https://tibwithtom.com).

**Ces voix sont artificielles.** Le texte des articles de Tom tibétain, en français et en anglais, est lu par une voix de synthèse. Les mots tibétains n'en font pas partie : sur le site, ce sont des enregistrements de voix tibétaines.

## Rangement

`article / voix / vitesse / passage.mp3`

- `alphabet` : article [Maîtriser l'alphabet tibétain](https://tibwithtom.com/alphabet-guide)
- `culture` : article [La richesse culturelle du Tibet](https://tibwithtom.com/culture-tibetaine)
- `techniques` : article [5 techniques efficaces pour apprendre le tibétain](https://tibwithtom.com/techniques-apprentissage)
- `alphabet-en`, `culture-en`, `techniques-en` : les mêmes articles en anglais
- `homme-clair`, `homme-grave` : les deux voix d'homme
- `85`, `100`, `115` : vitesse de lecture, en pour cent
- le nom de chaque fichier est une empreinte du texte exact du passage ; la liste est dans le fichier `passages.txt` de chaque article

Adresse d'un fichier : `https://bodint960.github.io/lecture-tibwithtom/alphabet/homme-clair/100/06ev0xc.mp3`

Quand le texte d'un passage change, il faut un nouvel enregistrement, sous un nouveau nom.

## Sons du monde virtuel

Le dossier `monde` contient les sons d'ambiance de [La maison tibétaine](https://tibwithtom.com/maison-tibetaine). Ce sont des extraits préparés pour le jeu, pas les enregistrements d'origine : découpés, mis en boucle, niveau ajusté, fichiers allégés.

- `monde-chant.mp3` : « Tibetan Monks Chanting at Gyuto Branch Monastery House No. 422, McLeod Ganj », de Samuel Corwin, album *Selected Field Recordings from India and Nepal, Volume II (Religious Music)*, sur [Free Music Archive](https://freemusicarchive.org/music/Samuel_Corwin/Selected_Field_Recordings_from_India_and_Nepal_Volume_II_Religious_Music/Samuel_Corwin-09-Tibetan_Monks_Chanting_at_Gyuto_Branch_Monastery_House_No_422_McLeod_Ganj/), licence [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Morceau entier ; niveau baissé, fichier allégé.
- `monde-feu.mp3` : d'après « The sound of a flame burning in a fireplace », de restfuldreamingtunes (Pixabay). Extrait de 44 s en boucle, gros claquements adoucis.
- `monde-vent.mp3` : d'après « Ambience wind blowing through trees 01 », de traian1984 (Pixabay). Extrait de 78 s en boucle, grave atténué.
- `monde-oiseaux.mp3` : d'après « Forest wind with birds singing », de eryliaa (Pixabay). Extrait de 54 s en boucle, souffle grave retiré.

Les trois sons venus de Pixabay relèvent de la [licence de contenu Pixabay](https://pixabay.com/en/service/license/).

- `monde-ciel-dehors.hdr` : panorama de lumière (HDRI) qui éclaire l'extérieur du jeu, d'après « Rooitou Park » de [Poly Haven](https://polyhaven.com/a/rooitou_park) (licence CC0). Réduit à 512 × 256, soleil écrêté, teinte et niveau ajustés ; il sert à la lumière ambiante et aux reflets, pas de décor.

Dans le jeu, chaque boucle se lit de 0,25 s à 0,25 s + sa durée (le chant : en entier).

Adresse d'un fichier : `https://bodint960.github.io/lecture-tibwithtom/monde/monde-feu.mp3`

## Logiciel

Voix produites avec Supertonic 3 (Supertone Inc.), modèle sous licence OpenRAIL-M.
