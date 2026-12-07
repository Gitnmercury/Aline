# Confidentialité et données

**En résumé : rien n'est collecté, rien n'est envoyé.**

- Aucune collecte de données, aucun compte, aucun cloud.
- Aucune télémétrie, aucune statistique d'usage.
- Aucun accès au réseau : Aline n'ouvre jamais de connexion.
- Vos livres sont lus sur votre ordinateur et n'en sortent pas.

## Ce qui est gardé sur votre machine
Un petit fichier de réglages (taille du texte, police, papier) et les chemins des cinq derniers livres ouverts (`reglages.ini`). À côté, `positions.txt` retient la page où vous en êtes dans chaque livre (nom et taille du fichier, 200 livres au plus). Dossier :
- Windows : `%APPDATA%\Aline\`
- Linux : `~/.config/aline/`

Supprimer ce dossier efface tout. Aline ne l'envoie nulle part.

Si vous acceptez d'ouvrir vos livres avec Aline (ePub, FB2, MOBI, PRC), cette association est inscrite pour votre compte (registre Windows `HKCU`, ou `~/.config/mimeapps.list` sous Linux). Le même réglage la retire.

Contact : apps@ohtna.fr
