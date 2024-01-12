Bienvenue dans le guide de maintenance et d'évolution du code de notre programme.

Ce document est conçu pour vous, les développeurs, afin de vous fournir une compréhension claire et approfondie de l'architecture actuelle de notre système, de ses composants clés et des meilleures pratiques pour sa maintenance. 

Ici, nous détaillons non seulement l'organisation logique du code, mais aussi les méthodologies et outils recommandés pour assurer une maintenance efficace. De plus, ce guide offre une vision prospective, en esquissant les pistes d'évolution à moyen terme du programme. 

Notre objectif est de vous outiller pour que vous puissiez non seulement gérer le code existant avec compétence, mais aussi contribuer activement à son développement futur.

# L'organisation du code
## Arborescences du système

- GLO2_LES_BOSS_DU_CDC
  - loginFile
    - adminLogins.txt
    - userLogins.txt
  - node_modules
    - dépendances du projet
  - questions_data
    - Anglais
      - Données (plusieurs fichiers .gift)
    - Autre
      - Données (plusieurs fichiers .gift)
  - userVcf
    - output.vcf
    - user_.vcf
    - user_Admin.vcf
    - user_Loulou.vcf
  - accountConnexion.js
  - averageExamProfile.js
  - dossier.js
  - infoToVcard.js
  - interactionUtilisateur.js
  - main.js
  - parser.js
  - qcm.js
  - questions.js
  - README.md

Il y a aussi le fichier package-lock.json et package.json qui permette d'accéder aux métadonnées du projet.
On trouve également l'export.gift, l'histogram.svg qui sont des résultantes du programme, ainsi que le cahier des charges du projet.

### Le dossier loginFile
Le dossier contient les fichiers txt renseignant sur les informations de connexion des utilisateurs (SYREM = adminLogins.txt, utilisateur = userLogins.tx).

### Le dossier node_modules
Ce dossier contient tous les packages utilisés par le logiciel. Si jamais vous avez un soucis de packages veuillez supprimer le dossier node_modules puis réinstaller les dépendances (npm install si les dépendances sont dans le package.json ou alors npm install les dépendances une à une)

### Le dossier questions_data
Ce dossier contient toutes les données des QCMs en format .gift. Ces données sont triées suivant leur thème anglais ou autre.

### Le dossier userVcf
Ce dossier contient les cards des utilisateurs qui le demande (format .vcf).

### Le fichier accountConnexion.js
Ce fichier contient la fonctionnalité qui permet de se connecter ou d'inscrire un utilisateur.

### Le fichier averageExamProfile.js
Ce fichier contient la fonctionnalité qui permet d'afficher à l'utilisateur le profil moyen des examens.

### Le fichier dossier.js
Ce fichier contient la fonctionnalité qui permet d'importer toutes les questions du fichier à comparer. 

### Le fichier infoToVcard
Ce fichier contient la fonctionnalité qui permet de demander des informations à l'utilisateur et de créer un fichier Vcard à partir de ces infos.

### Le fichier interractionUtilisateur.js
Ce fichier contient la fonctionnalité qui permet de demander de poser des questions à l'utilisateur de façon asynchrone, de sorte à attendre la réponse de l'utilisateur avant de continuer. 

### Le fichier main.js
Ce fichier contient la fonctionnalité qui permet de lancer le programme et de guider l'utilisateur vers les différentes fonctionnalités au fil de son utilisation du logiciel.

### Le fichier parser.js
Ce fichier contient la fonctionnalité qui permet de parser les fichiers .gift pour les intégrer dans le logiciel.

### Le fichier qcm.js
Ce fichier contient la fonctionnalité qui permet d'exporter les fichiers en format .gift.

### Le fichier questions.js
Ce fichier contient les fonctionnalités qui permettent de gérer les questions (import, affichage, sélection, déselection, statistiques, profil type).

## Algorithmie du code
### Lancement du programme
![Algorithmie lancement programme](https://img.tedomum.net/data/gl02-d8665f.png)

# Les pistes d'améliorations
Concernant les pistes d'amélioration à moyen terme, l'enjeu est d'identifier de quelle manière le programme pourrait évoluer afin de perfectionner l'expérience utilisateur ainsi que d'optimiser le code existant.

### Amélioration du mode de sélection des fichiers
A ce jour, le choix de fichier s'effectue en recopiant le nom du fichier exact. Ce processus pourrait être remplacé par un choix de valeur numérique, permettant ainsi à l'utilisateur de minimiser les erreurs de saisis. 

### Amélioration des sorties de boucles 
Lors de l'exécution, on peut remarquer que certaines actions bloquent ou fond sortir du programme. Par exemple une faute de frappe ou encore lorsqu'on exporte le questionnaire. Il pourrait donc être pertinent d'identifier les parties du code qui en sont responsables et les mettre à jour.   