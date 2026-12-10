# Installer Anthouard Studio

Anthouard Studio retouche les photos des biens : tout se passe sur l'ordinateur, sans compte.

## 1. Télécharger

Page de téléchargement : **https://github.com/PaulDelin/anthouard-studio-releases/releases/latest**

Dans la partie « Assets », prenez le fichier qui correspond à votre ordinateur :

| Ordinateur | Fichier |
|---|---|
| Mac avec puce Apple (M1, M2, M3, M4…) | `Anthouard-Studio-…-arm64.dmg` |
| Mac avec processeur Intel | `Anthouard-Studio-…-x64.dmg` |
| PC Windows | `Anthouard-Studio-…-Setup.exe` |

Quel Mac avez-vous ? Menu Pomme  › **À propos de ce Mac** : la ligne « Puce » indique une puce Apple, la ligne « Processeur » un Intel.

## 2. Installer sur Mac

1. Ouvrez le fichier `.dmg` téléchargé.
2. Glissez **Anthouard Studio** dans le dossier **Applications**.
3. Ouvrez Anthouard Studio depuis le dossier Applications. macOS affiche « Anthouard Studio n'a pas été ouvert » : cliquez sur **Terminé** (et surtout pas sur « Placer dans la corbeille »).
4. Ouvrez **Réglages Système › Confidentialité et sécurité**. Descendez jusqu'au message sur Anthouard Studio, puis cliquez sur **Ouvrir quand même**.
5. Confirmez avec **Ouvrir quand même**, puis le mot de passe du Mac.

C'est fait : les fois suivantes, l'application s'ouvre normalement.

> Pourquoi ce détour ? L'application n'est pas distribuée par l'App Store, et n'est pas enregistrée chez Apple (c'est un abonnement payant). macOS demande donc votre accord une fois.

## 3. Installer sur Windows

1. Lancez le fichier `.exe` téléchargé.
2. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
3. L'installation se fait toute seule, sans mot de passe administrateur. L'application s'ouvre, avec un raccourci sur le Bureau et dans le menu Démarrer.

## 4. Premier lancement

1. Ouvrez **Réglages › Général**, collez la **clé OpenAI**, puis cliquez sur **Enregistrer**. La clé reste chiffrée sur l'ordinateur.
2. Les lots sont rangés dans le dossier **Anthouard Studio** de votre dossier personnel. Vous pouvez en choisir un autre dans Réglages.

## 5. Mises à jour

L'application cherche les nouvelles versions toute seule. Quand une version est prête, un bouton bleu **Mettre à jour** apparaît en bas du menu : cliquez dessus, l'application redémarre sur la nouvelle version. Si vous ne cliquez pas, elle s'installe au lancement suivant.

Rarement, une mise à jour remplace toute l'application :

- **Windows** : rien de plus à faire.
- **Mac** :
  - au redémarrage, le trousseau peut demander le mot de passe du Mac (pour la clé OpenAI) : saisissez-le, puis choisissez **Toujours autoriser** ;
  - si macOS empêche le remplacement (message sur la « Gestion des apps »), l'application ouvre la nouvelle version : glissez Anthouard Studio dans Applications, puis choisissez **Remplacer**. Pour que la fois suivante se fasse toute seule, activez Anthouard Studio dans **Réglages Système › Confidentialité et sécurité › Gestion des apps**.

## En cas de problème

- **Réglages › Général** affiche la version installée, et permet de rechercher une mise à jour.
- Sur Mac, si macOS dit que l'application « est endommagée » : ouvrez le Terminal (dossier Applications › Utilitaires), collez la commande suivante, appuyez sur Entrée, puis rouvrez l'application.

  ```
  xattr -dr com.apple.quarantine "/Applications/Anthouard Studio.app"
  ```

- Journaux techniques, à envoyer en cas de souci :
  - Mac : `~/Library/Application Support/Anthouard Studio/logs/`
  - Windows : `%APPDATA%\Anthouard Studio\logs\`
- Désinstaller :
  - Mac : glissez l'application dans la corbeille.
  - Windows : Paramètres › Applications › Anthouard Studio › Désinstaller.

  Les lots et les réglages restent sur l'ordinateur.
