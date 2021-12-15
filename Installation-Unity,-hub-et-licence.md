Pour installer Unity sur votre poste, il vous faudra effectuer plusieurs actions

## 1. Copier les fichiers nécessaires sur votre poste
Pour éviter d'engorger la connexion internet, nous effectuerons l'installation en hors-ligne.

Copiez le dossier `\\192.168.6.5\data$\Commun\2. [Logiciels]\Unity_2020.3.22\` sur votre poste/bureau

**NE PAS LANCER LES INSTALLATIONS DEPUIS LE RÉSEAU**

## 2. Installer Unity 2020.3.22
Installez l'application Unity à l'aide de son installateur offline (`UnitySetup64-2020.3.22f1.exe`) copié sur votre poste.

## 3. Préparer le HUB de Unity
a. Installez le hub de Unity à l'aide de son installateur offline (`UnityHubSetupBeta.exe`)

b. Identifiez vous.
- Cliquez sur le bouton Sign in
- Ceci ouvrira votre navigateur web où vous pourrez vous identifier
- Après authentification, le navigateur vous demandera si il peut rebasculer sur le hub, acceptez

c. Passez l'écran d'intro si vous en avez un<br>
**NE PAS LANCER D'INSTALLATION PAR LE HUB.**<br>
Si le hub vous le propose, faites SKIP

d. Référencer notre installation manuelle de Unity dans le hub
- Cliquez sur Installs dans le menu de droite
- Cliquez sur Locate à gaut à gauche
- Naviguer vers le dossier d'installation de la version de Unity installée, et sélectionnez le `Unity.exe`
ex. `C:\Program Files\Unity 2020.3.22f1\Editor\`
- Unity devrait avoir rajouté la version installée dans la liste des versions disponibles

## 4. Obtenir votre licence
a. Supprimer la licence existante (`Unity_lic.ulf`) dans le dossier `C:\ProgramData\Unity\`
Attention, **ProgramData est un dossier caché**, il faudra donc manuellement taper l'adresse dans la barre d'adresse de l'explorateur de fichiers.

b. Retournez dans le hub de Unity et cliquez sur l'écrou (=Paramètres)
- Dans le menu de droite choisissez **License**
- Appuyez sur le bouton bleu **Add**, en haut à droite
- Appuyez sur **Activate with license request**
- Appuyez sur **Create license request** et sauvegardé le fichier sur votre disque

c. Allez sur le site de Unity dont le lien est indique en 2e étape sur le visuel ([https://license.unity3d.com/manual](https://license.unity3d.com/manual))
- **Uploadez **votre fichier sauvegardé sur votre disque (_Unity_lic.alf_) et appuyez sur **Next**
- Choisissez **Unity Personal Edition** et **I don't use Unity in a professional capacity** et finalement **Next**
- **Téléchargez **le fichier de licence qu'il vous a généré (_Unity_v2017.x.ulf_)

d. Dans le 3e étape, **indiquez** au hub ou trouver la licence et appuyez sur **Activate**

## 5. Supprimer les fichier d'installation de votre poste et videz la corbeille