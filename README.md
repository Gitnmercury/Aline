<p align="center"><img src="captures/logo.png" alt="" width="96"></p>

<h1 align="center">Aline</h1>

<p align="center"><strong><em>à vos livres.</em></strong><br>
Un lecteur de livres léger : ePub, FB2 et MOBI.<br>
Windows et Ubuntu</p>

<p align="center">Rouvre chaque livre là où vous l'avez laissé.</p>

<p align="center">
  <a href="https://github.com/OhtnaStudio/Aline/releases/latest/download/Aline.exe"><strong>Télécharger pour Windows</strong></a> ·
  <a href="https://github.com/OhtnaStudio/Aline/releases/latest"><strong>Paquet Ubuntu (.deb)</strong></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="captures/accueil_sombre.png">
    <img src="captures/accueil_clair.png" alt="L'accueil d'Aline : le bouton Ouvrir un livre et les derniers livres" width="860">
  </picture>
</p>

## Lire

Un livre s'ouvre sur deux pages côte à côte, ou une seule, au choix ou dans une fenêtre étroite. Aline propose d'ouvrir vos
livres par défaut.

Surlignez en trois teintes et annotez : glissez sur les mots. Un clic sur un mot propose « Rechercher avec Le Robert »,
qui ouvre sa définition dans votre navigateur. Surlignages et notes sont gardés à part, le livre n'est pas modifié.

<p align="center"><img src="captures/surlignages.png" alt="Des passages surlignés en trois teintes et la bulle d'un mot : sa note, Rechercher avec Le Robert, Effacer" width="860"></p>

<p align="center"><img src="captures/lecture_clair.png" alt="Deux pages d'un livre sur papier clair" width="860"></p>

Le sommaire mène au chapitre voulu, et la recherche retrouve un mot dans tout le livre.

<p align="center"><img src="captures/sommaire_sombre.png" alt="Le sommaire ouvert sur papier sombre" width="860"></p>

Cinq tailles de texte, quatre polices (dont OpenDyslexic), papier clair, sépia ou sombre ; une ou deux pages.

<p align="center"><img src="captures/confort_sepia.png" alt="Le panneau Confort de lecture sur papier sépia : taille, police, papier, pages" width="860"></p>

## Formats

ePub, FB2 et MOBI (MOBI 6 / PalmDoc), **sans protection**. Les livres protégés (DRM), AZW3 / KF8, les MOBI
compressés en Huffman, le PDF et les bandes dessinées en images (CBZ) ne s'ouvrent pas.

## Installer

- Windows : lancez `Aline.exe`. Il n'est pas signé : si Windows affiche « Windows a protégé votre ordinateur »,
  « Informations complémentaires » puis « Exécuter quand même ».
- Ubuntu : `sudo apt install ./aline_1.1.0.a_all.deb`

Empreintes SHA-256 : fichier `SHA256SUMS.txt` de la [dernière version](https://github.com/OhtnaStudio/Aline/releases/latest).

## Léger

- Windows 10 ou 11 : un seul fichier d'environ 570 Ko, sans installation (.NET Framework 4.8, intégré à Windows).
- Ubuntu : un paquet `.deb` d'environ 335 Ko (dépend de `python3-tk` ; `python3-pil.imagetk`, facultatif, pour la couverture).

## Vos données

Aucun compte, aucun cloud, aucune télémétrie, aucune connexion au réseau. Voir [PRIVACY.md](PRIVACY.md).

## Licence et contact

Logiciel propriétaire, libre d'usage ; vente interdite sans accord écrit : [LICENSE.md](LICENSE.md) ·
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)<br>
Questions : [apps@ohtna.fr](mailto:apps@ohtna.fr)

Application réalisée par Anthony BELKACEM EI, assistée par IA : Claude Code (Anthropic).

<sub>Les livres montrés sur les images sont fictifs, sauf les extraits de Victor Hugo et de Gustave Flaubert (domaine public).</sub>
