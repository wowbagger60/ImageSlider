# Image Slider

[English](README.md) | [Deutsch](README.de.md) | Français | [Português (Brasil)](README.pt.md)

Module pour la visualisation par tuiles d’IP-Symcon, de Ueli Schweizer / Cassanis Automation.
Préfixe : `IMGS`.

Image Slider affiche des objets média image sous forme de galerie dans une tuile.
Chaque client navigue, zoome et affiche ou masque les légendes indépendamment des
autres clients.

## Sommaire

1. [Prérequis](#1-prérequis)
2. [Installation et premier test](#2-installation-et-premier-test)
3. [Images](#3-images)
4. [Affichage](#4-affichage)
5. [Utilisation de la tuile](#5-utilisation-de-la-tuile)
6. [Fonctions de script](#6-fonctions-de-script)
7. [Mise à jour depuis la version 2](#7-mise-à-jour-depuis-la-version-2)
8. [Soutien](#8-soutien)
9. [Modifications](#9-modifications)

## 1. Prérequis

- IP-Symcon 8.1 ou version ultérieure.
- À partir de la version 9.1, la tuile peut aussi être affichée en plein écran. Les
  versions antérieures ne prennent en charge que l’affichage en tuile.

## 2. Installation et premier test

1. Installez la bibliothèque via le Module Store ou Module Control et créez une
   instance Image Slider.
2. Sous « Images », ajoutez un ou plusieurs objets média image et validez.
3. Affichez l’instance comme tuile dans la visualisation et naviguez avec les flèches
   ou par balayage.

## 3. Images

Chaque entrée de la liste se compose d’un objet média image et, en option, d’un titre
et d’une description. L’ordre se modifie par glisser-déposer.

Chaque image ne peut figurer qu’une seule fois. Une entrée vide, un objet média
supprimé ou qui n’est pas une image met l’instance à l’état « Configuration non
valide » ; la cause est indiquée dans le formulaire de configuration. Les images
valides restent affichées.

Les objets média modifiés, par exemple les images de caméra, sont actualisés
automatiquement dans la tuile.

Les images sont chargées par un WebHook que l’instance enregistre elle-même. Le
navigateur les met en cache ; l’image suivante et l’image précédente sont préchargées.
Le WebHook ne fournit que les images de sa propre instance, et uniquement avec le jeton
d’accès de celle-ci.

## 4. Affichage

| Paramètre | Par défaut | Description |
|---|---|---|
| Transition | Fondu | Fondu, glissement ou aucune transition |
| Durée de la transition | 300 ms | 0 à 5000 ms |
| Afficher les légendes par défaut | activé | État initial des légendes à l’ouverture de la tuile |
| Afficher les flèches de navigation | activé | Flèches à gauche et à droite |
| Afficher le compteur d’images | activé | « 1 / 5 » en bas à droite |
| Afficher les boutons de zoom dans la tuile | activé | Boutons `+` et `−` ; jamais affichés en plein écran |

## 5. Utilisation de la tuile

- **Naviguer :** flèches, balayage vers la gauche ou la droite, touches fléchées. Un
  balayage vertical fait défiler la page Symcon.
- **Zoomer :** pincement à deux doigts, boutons de zoom, Ctrl+molette (y compris le
  pincement sur le pavé tactile) ou touches `+`, `-` et `0`. En plein écran, la molette
  zoome sans Ctrl.
- **Déplacer :** image agrandie, avec un ou deux doigts ou la souris. Le balayage ne
  change alors pas d’image ; utilisez les flèches.
- **Légendes :** l’icône en bas à gauche affiche ou masque le titre et la description.

La position, le zoom et les légendes sont propres à chaque client. L’image et le zoom
sont conservés lorsque la tuile est rechargée dans le même onglet du navigateur.

> **Pincement dans l’application Symcon :** sur les pages défilantes, iOS intercepte
> les gestes à deux doigts dans l’application Symcon avant que la tuile ne les reçoive.
> Utilisez-y les boutons de zoom. Le pincement fonctionne dans les navigateurs et en
> plein écran.

## 6. Fonctions de script

```php
IMGS_AddImage(int $InstanceID, int $MediaID): bool;
IMGS_RemoveImage(int $InstanceID, int $MediaID): bool;
IMGS_ClearImages(int $InstanceID): bool;
IMGS_SetImageText(int $InstanceID, int $MediaID, string $Title, string $Description): bool;
```

| Fonction | Effet |
|---|---|
| `IMGS_AddImage` | ajoute temporairement une image à la suite des images configurées |
| `IMGS_RemoveImage` | retire une image temporaire, jamais une image configurée |
| `IMGS_ClearImages` | retire toutes les images temporaires |
| `IMGS_SetImageText` | modifie temporairement le titre et la description d’une image configurée ou temporaire |

Les modifications temporaires sont perdues au redémarrage d’IP-Symcon.

## 7. Mise à jour depuis la version 2

La version 3 ne prend en charge qu’une liste d’images par instance. Pour plusieurs
albums, créez plusieurs instances. La conversion s’effectue automatiquement au premier
démarrage après la mise à jour :

1. Le premier album, jusqu’ici l’album par défaut, devient la liste d’images de
   l’instance. La tuile affiche les mêmes images qu’auparavant.
2. Si l’instance contenait d’autres albums, la section « Albums de la version 2 »
   apparaît dans le formulaire de configuration et un avertissement est inscrit dans la
   fenêtre des messages. Les albums sont conservés jusqu’à ce que vous les traitiez :
   - **Créer une nouvelle instance :** crée, à côté de l’instance existante, une
     instance Image Slider portant le nom de l’album, avec ses images, ses légendes et
     les paramètres d’affichage. Placez ensuite la nouvelle instance dans la
     visualisation.
   - **Supprimer les anciens albums :** supprime définitivement les albums restants.

**Adapter les scripts :** les fonctions n’ont plus de paramètre `$AlbumName` et
`IMGS_SetAlbum()` est supprimée. Les scripts qui utilisent ces fonctions signalent une
erreur après la mise à jour et doivent être adaptés :

| Version 2 | Version 3 |
|---|---|
| `IMGS_SetAlbum($id, 'Vacances')` | supprimée ; créer une instance pour l’album et l’afficher |
| `IMGS_AddImage($id, 'Vacances', $media)` | `IMGS_AddImage($id, $media)` sur l’instance de l’album |
| `IMGS_RemoveImage($id, 'Vacances', $media)` | `IMGS_RemoveImage($id, $media)` |
| `IMGS_ClearImages($id, 'Vacances')` | `IMGS_ClearImages($id)` |
| `IMGS_SetImageText($id, 'Vacances', $media, $t, $d)` | `IMGS_SetImageText($id, $media, $t, $d)` |

## 8. Soutien

Ce module est gratuit. Pour soutenir l’auteur, vous pouvez faire un don via PayPal à
l’adresse ueli.schweizer@cassanis.fr

## 9. Modifications

**3.0 Build 19 :**

- Formulaire de configuration, messages et textes de la tuile également en français et
  en portugais du Brésil, selon la langue configurée dans IP-Symcon.
- Documentation en quatre langues.

**3.0 Build 18 :**

- Corrigé : la dernière version de Symcon refusait la migration automatique des albums
  de la version 2.

**3.0 :**

- Une liste d’images par instance au lieu de plusieurs albums, avec migration
  automatique (voir
  [Mise à jour depuis la version 2](#7-mise-à-jour-depuis-la-version-2)).
- Chaque client navigue indépendamment ; auparavant, l’image changeait sur tous les
  clients.
- Les images sont chargées par un WebHook, mises en cache et préchargées. L’accès via
  Connect et VPN est ainsi nettement plus rapide.
- Les objets média modifiés ou supprimés sont pris en compte immédiatement.
- Zoom par pincement, boutons de zoom, Ctrl+molette et clavier ; déplacement avec un ou
  deux doigts. La page Symcon reste défilante par balayage vertical.
- Options pour les flèches de navigation, le compteur d’images et les boutons de zoom.
- Affichage en plein écran à partir d’IP-Symcon 9.1.
- Les images impossibles à afficher ne bloquent plus la navigation.
- Lors des transitions, l’image précédente ne transparaît plus derrière les images
  transparentes.
- Les fonctions de script n’ont plus de nom d’album ; `IMGS_SetAlbum()` est supprimée.

**2.1 :**

- Changement d’image par balayage sur les appareils tactiles.
- Affichage et masquage des légendes avec l’icône en bas de la tuile.
- État initial des légendes configurable.
