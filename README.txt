# WinS3Commander v1.0.0

## Description
WinS3Commander est un gestionnaire de fichiers dual-panel pour Windows avec support natif S3.
Interface inspiree de Norton Commander pour une navigation intuitive entre fichiers locaux et cloud.

## Installation
1. Extraire l'archive dans le repertoire de votre choix
2. Configurer vos buckets S3 dans config/s3_config.json
3. Lancer WinS3Commander.exe

## Configuration S3
Editez le fichier config/s3_config.json avec vos informations:
- name: Nom du bucket
- endpoint: Point d'acces S3 (ex: s3.amazonaws.com, s3.wasabisys.com)
- region: Region du bucket
- accessKey: Cle d'acces AWS/S3
- secretKey: Cle secrete AWS/S3

## Raccourcis clavier
- F1: Aide
- F3: Voir fichier
- F4: Editer fichier
- F5: Copier
- F6: Deplacer
- F7: Nouveau dossier
- F8/Suppr: Supprimer
- F9: Menu
- F10: Quitter
- Tab: Changer de panneau
- Ctrl+R: Rafraichir
- Ctrl+F: Rechercher
- Ctrl+A: Tout selectionner

## Support S3 Compatible
- Amazon S3
- Wasabi
- MinIO
- Backblaze B2
- DigitalOcean Spaces
- Et tout service compatible S3

## Auteur
Emmanuel FORGUES - 2026

## Licence
Voir fichier LICENSE pour les details.
