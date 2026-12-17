# Le montage vidéo (Anthouard Studio Admin)

Avec les vidéos d'un bien filmées au téléphone (les « rushes »), l'application fait une vidéo verticale prête pour Instagram, TikTok ou YouTube Shorts : les plans dans l'ordre de la visite, le texte de la voix off, les sous-titres en français et en anglais, le logo à la fin.

Claude ou ChatGPT fait le montage avec **votre abonnement** : pas de clé API, rien de facturé en plus. Tout le reste (lecture des rushes, voix, musique, vidéo finale) se fait sur l'ordinateur.

## Ce qu'il faut

- **Anthouard Studio Admin**, sur Mac ou sur Windows (voir le guide d'installation), et environ 6 Go libres sur l'ordinateur (le moteur vidéo, ses fichiers de travail et les vidéos).
- **Un abonnement Claude** (Pro, Max, Team ou Enterprise) **ou ChatGPT** (Plus, Pro, Business ou Enterprise). Chaque montage compte dans les limites de l'abonnement, comme une conversation.
- **Les rushes** d'un bien, dans un dossier.
- **La voix off** : enregistrée, ou faite avec ElevenLabs (MP3, M4A, WAV…).
- **Une musique** que l'agence a le droit d'utiliser.

## 1. Installer le moteur vidéo (une fois)

Page **Vidéos › Installer**. Environ 0,9 Go à télécharger, quelques minutes. Le moteur reste sur l'ordinateur ; une mise à jour de l'application ne le retélécharge que s'il a changé.

## 2. Connecter Claude ou ChatGPT (une fois)

1. **Réglages › Vidéo**, puis **Connecter** sur la carte Claude (ou ChatGPT).
2. Si le programme officiel (Claude Code ou Codex) n'est pas sur l'ordinateur, l'application l'installe d'abord.
3. Le navigateur s'ouvre : connectez-vous avec votre compte, puis acceptez. Si la page affiche un code, collez-le dans l'application (**Code affiché par la page**), puis **Valider**.
4. La carte affiche **Connecté**, avec votre abonnement.

Avec les deux connectés, **Utiliser** choisit celui qui fait les montages. Une connexion avec une clé API est refusée : reconnectez-vous avec l'abonnement. L'application ne voit ni votre mot de passe ni vos autres conversations.

## 3. Créer la vidéo

**Vidéos › Nouvelle vidéo** : un nom, le dossier des rushes, et le texte de l'annonce (copié depuis le site). **Créer** : l'application lit les rushes, environ 30 secondes pour 45 rushes.

## 4. La première version

À droite de la vidéo, le chat. Écrivez une demande si vous le souhaitez (« commence par le jardin », « plus court »…), puis **Proposer le montage**. Claude regarde tous les rushes : comptez 4 à 8 minutes. L'application prépare ensuite les plans, moins d'une minute.

La version 1 apparaît : la vidéo à gauche, sa réponse à droite. Sous la réponse :

- **Plans** : ce qui serait à revoir (un plan trop court, un rush trop court qu'il faudrait ralentir…) ;
- **Pas dans les rushes** : ce que l'annonce cite mais qu'aucun rush ne montre (la vidéo n'en parle pas).

Un clic sur une ligne l'ouvre.

## 5. Corriger par le chat

Écrivez ce qu'il faut changer, comme à un monteur :

- « La chambre arrive après le jardin : remets-la avec les chambres. »
- « Commence par la façade côté jardin. »
- « Le texte est trop long, fais une vidéo de 40 secondes. »

Chaque réponse donne une nouvelle version : **v1**, **v2**, **v3**… en haut. Un clic sur une version la remet à l'écran. **Arrêter** interrompt la réponse en cours.

L'IA n'écrit jamais de prix et n'invente rien : elle ne dit que ce que l'annonce dit et que les rushes montrent.

## 6. La voix off et la musique

Le bouton **+** du chat :

1. **Texte de la voix off › Copier** : le texte à enregistrer, ou à coller dans ElevenLabs. Attendez que le texte vous convienne : une fois la voix posée, le texte ne change plus (seuls les plans changent).
2. **Voix off › Importer** (ou glissez le fichier). L'application écoute la voix : elle coupe les blancs, laisse 1,2 seconde entre deux phrases, cale les sous-titres et les plans sur les mots, et finit la vidéo 2,5 secondes après le dernier mot. Une phrase que la voix ne dit pas est retirée de la vidéo ; une voix qui dit un autre texte est refusée.
3. **Musique › Importer** : coupée à la longueur de la vidéo, avec un fondu, et réglée nettement sous la voix.

**Remplacer** et **×** changent ou retirent un son.

## 7. Exporter

**Exporter**, en haut : choisissez le dossier (Téléchargements la première fois). La vidéo de la version affichée est faite sur l'ordinateur : MP4 en 1080 × 1920, prête à publier. Comptez 3 à 4 minutes pour une vidéo d'une minute sur un ordinateur de 8 Go, un peu moins pour l'export suivant de la même vidéo. Le fichier s'appelle « nom de la vidéo v2.mp4 » ; **Afficher dans le Finder** (ou l'Explorateur) l'ouvre.

## En cas de problème

- **« La limite de votre abonnement est atteinte »** : l'abonnement a beaucoup servi. Réessayez plus tard.
- **« … n'est plus connecté »** : **Réglages › Vidéo › Reconnecter**.
- **« … n'a pas répondu à temps »** : renvoyez le message.
- **Quitter pendant une réponse ou un export** : l'application prévient. Il faudra renvoyer le message, ou relancer l'export.
