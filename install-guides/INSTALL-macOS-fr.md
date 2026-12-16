# Installer Jenila Mix sur macOS

Jenila Mix est gratuit.

## 1. Télécharger et copier

1. Ouvrez la **[dernière version](https://github.com/jenila-app/jenila-mix/releases/latest)** et téléchargez
   `jenila-mix-<version>-macos-arm64.dmg`.
2. Ouvrez le fichier téléchargé.
3. Glissez **Jenila Mix** sur le dossier **Applications**.
4. Éjectez le disque « Jenila Mix » dans la barre latérale du Finder.

## 2. Ouvrir

Ouvrez **Jenila Mix** depuis Applications. macOS le vérifie une fois et vous
demande de confirmer l'ouverture d'une application téléchargée sur internet :
cliquez sur **Ouvrir**.

## Vérifier le téléchargement (optionnel)

Chaque version publie l'empreinte SHA-256 de l'image disque dans `SHA256SUMS.txt` :

```sh
shasum -a 256 ~/Downloads/jenila-mix-*-macos-arm64.dmg
```

La valeur doit correspondre à celle publiée avec la version.

## Première utilisation

- Jenila Mix demande l'accès aux dossiers de musique que vous ajoutez ; il ne les envoie jamais en ligne.
- Le premier lancement affiche une courte visite guidée (modes Performance, Studio et Bibliothèque). Vous pouvez la relancer depuis **Réglages › À propos**.
- Les modèles IA se téléchargent d'eux-mêmes au premier lancement, une seule fois, depuis Hugging Face, et sont vérifiés avant usage. La séparation des stems et l'analyse neurale du tempo et de la tonalité en ont besoin ; d'ici là, les stems sont indisponibles et l'analyse est plus simple. **Réglages › Analyse** montre leur progression et la licence de chaque modèle.

## Mise à jour

Téléchargez la nouvelle version et remplacez l'application dans Applications.
Votre bibliothèque, vos réglages et vos analyses sont conservés.

## Désinstallation

Déplacez Jenila Mix d'Applications vers la Corbeille. Ses données se trouvent dans
`~/Library/Containers/com.jenila.mix` ; supprimez également ce dossier pour tout effacer.
