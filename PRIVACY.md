# Musicat — Règles de confidentialité

*Dernière mise à jour : 25 décembre 2026 (onglet Vidéos)*

Musicat est un lecteur de musique pour les fichiers audio stockés sur ton téléphone.
**Pas de compte, pas de publicité, pas de mesure d'audience, pas de revente de données.**

## Ce qui reste sur ton téléphone

Ta musique, tes playlists, tes favoris, tes statistiques d'écoute, tes notes, tes réglages et tes sauvegardes
sont enregistrés **uniquement sur ton téléphone**. Musicat ne les envoie à aucun serveur.

## Ce qui passe par Internet (seulement quand tu utilises la fonction)

| Fonction | Service | Ce qui est envoyé |
|---|---|---|
| Paroles | lrclib.net | titre, artiste, album et durée du morceau |
| Corriger les infos d'un titre | musicbrainz.org | titre et artiste |
| Fiche artiste (photo) | api.deezer.com | nom de l'artiste |
| Trouver une pochette manquante | itunes.apple.com | artiste et nom de l'album |
| Traduire des paroles | Google ML Kit | rien : le moteur (GitHub) et le modèle de langue sont téléchargés, la traduction se fait sur le téléphone |

Ces services reçoivent aussi, comme pour tout site web, l'adresse IP de ton téléphone. Ils ont leurs propres règles de confidentialité.
Aucun identifiant personnel (nom, e-mail, numéro de téléphone) n'est envoyé.

## Fonctions sur ton Wi-Fi local

« Écouter ensemble », le duel de blind test, l'envoi de playlists et la diffusion vers une enceinte ou une TV
fonctionnent **directement entre appareils de ton réseau Wi-Fi**, sans passer par un serveur.

**Jouer ou écouter à distance** : quand tu lances une partie de duel ou une session « Écouter ensemble »,
l'appli demande aussi un code à distance au relais Musicat (node01.eternodes.fr). Si un ami tape ce code,
vos échanges (messages de la partie, son des extraits, titres écoutés ensemble) passent par ce relais.
Le relais les transmet tels quels, sans les lire ni les enregistrer, et oublie le code dès la fin de la partie.
Comme tout serveur, il voit l'adresse IP des téléphones connectés ; elle n'est pas enregistrée.

## Rapport de plantage

Si l'appli plante, elle peut te proposer d'envoyer le rapport par e-mail. Rien n'est envoyé sans que tu appuies
sur « Envoyer » dans ton appli e-mail, et tu vois le contenu avant (version de l'appli, modèle du téléphone, erreur technique ou raison donnée par Android,
mémoire utilisée, et ce que faisait l'appli : musique en cours, écran allumé, gros calcul ; jamais le nom de tes titres).

## Permissions

- **Musique et audio** : lire tes fichiers audio.
- **Vidéos** : l'onglet Vidéos et l'annonce des nouvelles vidéos, seulement si tu l'autorises. Tes vidéos restent sur ton téléphone.
- **Notifications** : afficher la lecture en cours, le titre du jour et le résumé de la semaine.
- **Caméra** : scanner un QR code (playlist ou « Écouter ensemble ») ; l'image est analysée sur le téléphone et n'est pas enregistrée.
- **Afficher par-dessus les autres applis** : la bulle de lecture, seulement si tu l'actives.
- **Modifier les paramètres système** : définir un extrait comme sonnerie, seulement si tu le demandes.
- **Vibreur** : vibrations au toucher et « GROSSE BASSE ».

## Enfants

Musicat ne collecte aucune donnée personnelle, y compris pour les enfants.

## Contact

Pour toute question : kookzee.pro@gmail.com
