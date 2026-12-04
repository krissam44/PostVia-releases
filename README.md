# PostVia

**Le publipostage par e-mail.** Un message personnalisé, une liste de destinataires importée d'Excel, des pièces jointes : chacun reçoit le sien, avec son nom, son code, son montant, et s'il le faut sa propre pièce jointe (son relevé, sa facture). Sans abonnement ni cloud.

PostVia est une application de bureau pour **Windows et Linux**, utilisable gratuitement (voir [Version gratuite et version complète](#version-gratuite-et-version-complète)). Les mails partent par votre propre serveur de messagerie, et vos listes restent sur votre ordinateur.

## Pour qui

Celui qui envoie régulièrement le même mail à des dizaines ou des centaines de personnes, avec pour chacune des informations différentes : relevés mensuels, factures, convocations, lettres d'information d'une association ou d'une petite entreprise.

## Ce que fait PostVia

- **Les destinataires** : import d'un fichier Excel, d'un CSV, d'un carnet d'adresses ou d'une liste collée. Les adresses invalides et les doublons sont signalés. Plusieurs adresses dans une même cellule reçoivent toutes le mail.
- **Le message** : un éditeur avec mise en forme, des champs tirés des colonnes du fichier (`[NOM]`, `[CODE]`…), des textes conditionnels, des champs de date (`[MOIS]`, `[MOIS_PRECEDENT]`), et un aperçu destinataire par destinataire.
- **Les pièces jointes** : communes à tous, ou personnelles, avec un fichier par destinataire retrouvé grâce à son nom.
- **Avant l'envoi** : une liste de vérifications (champs inconnus, pièces introuvables, adresses à revoir) et un mail d'essai, à vous-même ou à plusieurs adresses.
- **L'envoi** : tout de suite, par lot ou programmé à une date et une heure. Une pause entre deux mails et un plafond par heure ménagent votre hébergeur. Un envoi interrompu reprend où il s'était arrêté, sans jamais renvoyer un mail déjà parti.
- **La délivrabilité** : une analyse de votre domaine (SPF, DKIM, DMARC) et, quand il manque quelque chose, l'enregistrement DNS exact à recopier chez votre hébergeur.
- **Les retours** : PostVia lit votre boîte de réception et y reconnaît les avis de non-remise, les demandes de désinscription et les plaintes pour spam. Il vous propose quoi en faire.
- **Les adresses bloquées** : les désinscrits, les adresses invalides et les plaignants ne reçoivent plus rien, quelle que soit la campagne.
- **Les campagnes** : toutes dans une seule base. La campagne du mois suivant se prépare en un clic (Dupliquer), et chaque envoi est consigné dans un historique.

Un guide complet est intégré à l'application (menu **Aide**).

## Version gratuite et version complète

PostVia est le même programme dans les deux cas : il n'y a rien à réinstaller pour passer de l'une à l'autre.

| | Version gratuite | Version complète |
|---|---|---|
| Campagnes envoyées | 2 | sans limite |
| Destinataires par campagne | 50 | sans limite |
| Adresses pour le mail d'essai | 3 | sans limite |
| Toutes les fonctions (import, champs, pièces personnelles, programmation, retours…) | ✅ | ✅ |

- Une campagne compte au premier vrai envoi, pas au mail d'essai. La supprimer ne libère pas sa place.
- **Renvoyer une campagne sans la modifier ne compte pas** (reprise d'un envoi interrompu, renvoi des échecs). Modifiée (objet, message, pièces jointes, liste), elle compte comme une nouvelle campagne.
- La version complète s'active avec une **clé de licence** à votre nom, dans **Paramètres → Licence**. Votre nom s'affiche ensuite dans **À propos**.

## Télécharger

Dans les [Releases](https://github.com/krissam44/PostVia-Release/releases) :

- **Windows 10 et 11** : `Installer-PostVia-<version>.exe`. L'installation ne demande pas de droits d'administrateur. Le runtime WebView2 est déjà présent sous Windows 11.
- **Linux** (Ubuntu 24.04+, Debian 13+, Zorin OS 18+) : `PostVia-linux-x64.tar.gz`, à extraire, puis `bash installer.sh` dans le dossier extrait.

### Installer sous Linux, pas à pas

1. Copier `PostVia-linux-x64.tar.gz` sur le poste, par exemple dans **Téléchargements**.
2. Clic droit sur l'archive → **Extraire ici**.
3. Ouvrir le dossier extrait, puis clic droit dans un espace vide → **Ouvrir dans un terminal**.
4. Taper (ou coller avec **Ctrl+Maj+V**) puis Entrée :

   ```bash
   bash installer.sh
   ```

5. PostVia apparaît dans le menu des applications. Le dossier extrait et l'archive peuvent être supprimés.

Si le terminal annonce des bibliothèques manquantes, il affiche la commande `sudo apt install …` à lancer, puis il suffit de relancer `bash installer.sh`.

**Mise à jour** : sous Windows, lancer le nouvel installateur ; sous Linux, refaire les mêmes étapes avec la nouvelle archive. Vos campagnes sont conservées.
**Désinstallation** : sous Windows, depuis les Paramètres ; sous Linux, `bash ~/.local/opt/postvia/desinstaller.sh`. Vos campagnes sont conservées dans les deux cas.

## Pour commencer

1. **Paramètres → Compte d'envoi** : les réglages SMTP de votre adresse, les mêmes que pour Outlook ou Thunderbird. Puis **Tester la connexion**.
2. **Campagnes → Nouvelle campagne**, puis importer la liste des destinataires.
3. Écrire l'objet et le message, joindre les pièces.
4. Lire les vérifications, s'envoyer un essai, puis envoyer.

## Vos données

Elles restent sur votre ordinateur, sans compte, sans abonnement et sans serveur intermédiaire. Toutes les campagnes sont dans un seul fichier, `postvia.db` : c'est lui qu'il faut sauvegarder.

| | Windows | Linux |
|---|---|---|
| Les campagnes (`postvia.db`) | `%LOCALAPPDATA%\PostVia` | `~/.local/share/PostVia` |
| La clé du mot de passe du compte d'envoi | `%APPDATA%\PostVia` | `~/.config/PostVia` |

Le mot de passe du compte d'envoi est enregistré chiffré, avec une clé gardée à part : copier la base seule ne le livre pas.

Une liste de destinataires contient des données personnelles. Le guide intégré rappelle ce que dit la loi (consentement, désinscription, conservation).

## Faire un retour

Un problème, une idée d'amélioration ? Dans les [demandes](https://github.com/krissam44/PostVia-Release/issues), en indiquant la version (en bas de la fenêtre) et votre système. Vous y voyez aussi ce qui est déjà demandé.

## Ce que PostVia ne fait pas

Ce n'est pas un service d'envoi en masse : il n'envoie que par votre propre serveur, dans les limites de votre hébergeur. Il ne suit pas les ouvertures ni les clics, et ne propose ni modèles de newsletter ni formulaire d'inscription en ligne.
