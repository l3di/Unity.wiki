# Export d'assets

Pour exporter des assets de votre projet, vous pouvez _**sélectionner les assets souhaités > click droit > Export Package**_

L'outil de vérification automatique des dépendances lors de la génération d'un package n'est pas très abouti et sélectionne par defaut quasiment tout dans votre projet. Préférez sélectionner la scène que vous souhaitez exporter + _**click droit > Select Dependencies**_, puis _**click droit > Export Package**_ en décochant le "_**include dependencies**_".


# Partage de projet par archive

Pour partager tout un projet (incluant tout le paramétrage de votre projet donc) vous pouvez créer une archive du dossier projet APRES avoir fermé votre projet. Lors d'un partage il faut prendre en compte 2 paramètres: la taille du fichier de partage et le temps d'ouverture du projet.

## Ouverture rapide
Si on partage un projet avec tous les fichiers qu'il contient, l'archive sera plus lourde, mais l'ouverture du projet plus rapide.
En effet, Unity disposera déjà de tous les fichiers dont il a besoin pour fonctionner, les fichiers qu'il génère automatiquement inclus.

## Archive légère
Si la taille de l'archive est un facteur plus important que le temps d'ouverture du projet, il ne faut inclure dans l'archive que les fichiers de base, sans les fichiers auto-générés par Unity.

Voici les dossiers (auto-générés par Unity) qui ne sont pas essentiel lors du partage d'un projet:
- Library
- obj
- TEMP (si votre projet est bien fermé, celui-ci ne devrait déjà plus exister.
En effet, il n'est pas nécessaire de partager les fichiers automatiquement générés par Unity.