# Musicat — Règles de confidentialité

*Dernière mise à jour : 2 janvier 2027 (ordre des albums, traduction directe)*

Musicat est un lecteur de musique pour les fichiers audio stockés sur ton téléphone.
**Pas de compte, pas de publicité, pas de mesure d'audience, pas de revente de données.**

## Ce qui reste sur ton téléphone

Ta musique, tes playlists, tes favoris, tes statistiques d'écoute, tes notes, tes réglages et tes sauvegardes
sont enregistrés **uniquement sur ton téléphone**. Musicat ne les envoie à aucun serveur.

## Ce qui passe par Internet (seulement quand tu utilises la fonction)

| Fonction | Service | Ce qui est envoyé |
|---|---|---|
| Chercher des paroles | lrclib.net | titre, artiste, album et durée du morceau |
| Publier tes paroles | lrclib.net | titre, artiste, album, durée et texte des paroles, **seulement si tu appuies sur « Publier » et confirmes**. Elles deviennent publiques et LRCLIB ne propose pas de les effacer. Ton pseudo et ta musique ne partent pas |
| Corriger les infos d'un titre | musicbrainz.org | titre et artiste |
| Fiche artiste (photo) | api.deezer.com | nom de l'artiste |
| Ordre des albums | api.deezer.com | artiste, album et titre, seulement pour les albums dont tes fichiers ne donnent pas l'ordre |
| Trouver une pochette manquante | itunes.apple.com | artiste et nom de l'album |
| Traduire des paroles | GitHub, Google ML Kit, huggingface.co | rien sur tes paroles : le moteur et le modèle de langue sont téléchargés, la traduction se fait sur le téléphone |
| Caler les paroles tout seul | huggingface.co | rien : l'IA est téléchargée une fois, ta musique est écoutée sur ton téléphone |
| Jouer ou écouter à distance | node01.eternodes.fr (relais Musicat) | des données chiffrées qu'il ne peut pas lire (voir plus bas) |
| Enceintes et TV (Cast) | Google | la musique et son titre, à l'appareil que tu choisis sur ton Wi-Fi, sans chiffrement |
| Mises à jour | GitHub | rien sur toi : l'appli demande le numéro de la dernière version |
| Scanner un QR code | services Google du téléphone | l'image reste sur le téléphone ; Google peut compter l'utilisation de son scanner |
| Sauvegarde d'Android | Google | si tu l'as activée : les réglages et données de l'appli, sur ton compte Google, jamais ta musique |

Ces services reçoivent aussi, comme pour tout site web, l'adresse IP de ton téléphone. Ils ont leurs propres règles de confidentialité.
Aucun identifiant personnel (nom, e-mail, numéro de téléphone) ne leur est envoyé par Musicat.

Dans l'appli, Paramètres › Confidentialité montre cette liste et permet de couper la plupart de ces services.

## Fonctions sur ton Wi-Fi local

« Écouter ensemble », le duel de blind test, l'envoi de playlists et la diffusion vers une enceinte ou une TV
fonctionnent **directement entre appareils de ton réseau Wi-Fi**, sans passer par un serveur.
Duel, « Écouter ensemble » et partage de playlists sont **chiffrés d'un téléphone à l'autre** ; les autres appareils
du Wi-Fi voient seulement que tu proposes une partie, avec ton pseudo. Vers une enceinte ou une TV, le son n'est pas chiffré.

**Jouer ou écouter à distance** : quand tu lances une partie de duel ou une session « Écouter ensemble »,
l'appli demande aussi un code à distance au relais Musicat (node01.eternodes.fr). Si un ami tape ce code,
vos échanges passent par ce relais, **chiffrés d'un téléphone à l'autre** : les clés sont créées sur les téléphones,
le relais ne les reçoit jamais et ne peut donc rien lire. Il les transmet sans les enregistrer et oublie le code dès la fin de la partie.
Comme tout serveur, il voit les adresses IP, les horaires, le code de la partie, le nombre de connexions et la quantité de données.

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
