# Installer Anthouard Studio

Anthouard Studio retouche les photos des biens : tout se passe sur l'ordinateur, sans compte.

Il existe deux applications :

- **Anthouard Studio**, pour les agents : les lots, la retouche, la livraison. Elle s'active avec un code donné par un administrateur, et ne montre ni la clé OpenAI, ni les réglages de retouche.
- **Anthouard Studio Admin**, pour les administrateurs : en plus, tous les réglages, la page Coûts, les codes d'activation des agents, et le montage vidéo (avec un abonnement Claude ou ChatGPT : voir le guide [« Le montage vidéo »](guide-montage-video.md)).

Ce sont deux applications séparées : elles peuvent être installées sur le même ordinateur, chacune avec ses lots et ses réglages.

## 1. Télécharger

| Pour | Page de téléchargement |
|---|---|
| Les agents | **https://anthouardstudio.vercel.app** |
| Les administrateurs | **https://anthouardstudio.vercel.app/admin** (lien à ne pas diffuser) |

La page propose le fichier qui correspond à l'ordinateur. Les autres sont juste en dessous :

| Ordinateur | Agents | Administrateurs |
|---|---|---|
| Mac avec puce Apple (M1, M2, M3, M4…) | `Anthouard-Studio-…-arm64.dmg` | `Anthouard-Studio-Admin-…-arm64.dmg` |
| Mac avec processeur Intel | `Anthouard-Studio-…-x64.dmg` | `Anthouard-Studio-Admin-…-x64.dmg` |
| PC Windows | `Anthouard-Studio-…-Setup.exe` | `Anthouard-Studio-Admin-…-Setup.exe` |

Quel Mac avez-vous ? Menu Pomme  › **À propos de ce Mac** : la ligne « Puce » indique une puce Apple, la ligne « Processeur » un Intel.

Il faut **macOS 13 Ventura ou plus récent** (en pratique, les Mac de 2017 et après ; 2018 et après pour les MacBook Air et les Mac mini), ou **Windows 10 ou 11**. Sur un Mac plus ancien, macOS refuse d'ouvrir l'application.

## 2. Installer sur Mac

1. Ouvrez le fichier `.dmg` téléchargé.
2. Glissez **Anthouard Studio** (ou **Anthouard Studio Admin**) dans le dossier **Applications**.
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

**Agents** : ouvrez **Réglages › Général › Activation**, collez le **code d'activation** reçu, puis cliquez sur **Activer**. L'application vérifie la clé avec OpenAI, la garde chiffrée sur l'ordinateur, et prend les réglages de retouche de l'agence. Si on vous envoie un nouveau code (nouvelle clé, nouveaux réglages) : **Nouveau code**.

**Administrateurs** : ouvrez **Réglages › Général**, collez votre **clé OpenAI**, puis cliquez sur **Enregistrer**. La clé reste chiffrée sur l'ordinateur.

Les lots sont rangés dans le dossier **Anthouard Studio** (ou **Anthouard Studio Admin**) de votre dossier personnel. Vous pouvez en choisir un autre dans Réglages.

## Le code d'activation des agents (administrateurs)

1. Chez OpenAI (platform.openai.com), créez une **clé à part pour les agents**, de préférence dans un projet à part, et fixez à ce projet un **budget mensuel** (réglages du projet, « Limits »).
2. Dans Anthouard Studio Admin : **Réglages › Agents**, collez cette clé, puis **Créer le code**. La clé est vérifiée avec OpenAI ; elle n'est pas gardée par l'application.
3. **Copier**, puis envoyez le code aux agents (e-mail, message).

Le code contient la clé et les réglages de retouche du moment : refaites un code après chaque changement de réglages, et envoyez-le de nouveau.

Le code est chiffré : on ne lit pas la clé en le regardant, et aucun écran de l'application des agents ne l'affiche. Ce n'est pas un coffre-fort pour autant : une personne très calée en informatique pourrait la retrouver sur son ordinateur. D'où le budget mensuel. En cas de doute : supprimez la clé chez OpenAI, créez-en une nouvelle, puis envoyez un nouveau code.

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

  Pour la version admin : `"/Applications/Anthouard Studio Admin.app"`.

- Journaux techniques, à envoyer en cas de souci :
  - Mac : `~/Library/Application Support/Anthouard Studio/logs/` (`Anthouard Studio Admin/logs/` pour la version admin)
  - Windows : `%APPDATA%\Anthouard Studio\logs\` (`Anthouard Studio Admin\logs\`)
- Désinstaller :
  - Mac : glissez l'application dans la corbeille.
  - Windows : Paramètres › Applications › Anthouard Studio › Désinstaller.

  Les lots et les réglages restent sur l'ordinateur.
