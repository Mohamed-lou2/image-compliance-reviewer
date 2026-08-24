# 🖼 Image Compliance Reviewer

A lightweight, browser-based image compliance review tool built with pure HTML, CSS, and JavaScript — no frameworks, no server, no installation required.

---

## 🇬🇧 English

### What it does
This tool was built to audit field photos at scale (1,000+ images per session). It allows a reviewer to go through a list of image URLs one by one and mark each photo as **Compliant** or **Not Compliant**, with the option to skip.

### Features
- ✅ **Compliance verdict** — mark each image as COMPLIANT, NOT COMPLIANT, or SKIP
- 🔍 **Zoom / Lightbox** — click any image to view it fullscreen
- 🏪 **Store ID verification** — paste a store ID next to each URL; it is displayed prominently during review so you can check it against the receipt in the photo
- 💾 **Save & Resume** — saves progress to localStorage so you can pause and come back later without losing your work
- ⚡ **Auto-save** — automatically saves every 10 images
- 📊 **Results summary** — shows a count breakdown at the end of the session
- ⬇️ **CSV export** — download all results as a spreadsheet-ready CSV file

### How to use
1. Download `image-reviewer.html`
2. Open it in any browser (Chrome, Firefox, Edge…)
3. Paste your image URLs, one per line, in this format:
```
IMAGE_URL | STORE_ID
```
Example:
```
https://example.cloudfront.net/files/XXXX.jpg | ST-00142
https://example.cloudfront.net/files/YYYY.jpg | ST-00789
```
> Store ID is optional — you can paste just the URL if you don't need it.

4. Click **Start Review**
5. For each image, click **COMPLIANT**, **NOT COMPLIANT**, or **SKIP**
6. Click **💾 Save** anytime to save progress (or press **S** on your keyboard)
7. When done, click **Finish** to see the summary and export the CSV

### Tech stack
| Technology | Usage |
|---|---|
| HTML | App structure and screens |
| CSS | Dark theme, layout, animations |
| JavaScript | Logic, localStorage, lightbox, CSV export |

### No dependencies
This is a single `.html` file. No npm, no build step, no internet connection required to run it.

---

## 🇫🇷 Français

### Description
Cet outil a été conçu pour auditer des photos terrain à grande échelle (1 000+ images par session). Il permet à un auditeur de passer en revue une liste d'URLs d'images une par une et de marquer chaque photo comme **Conforme** ou **Non Conforme**, avec la possibilité de passer.

### Fonctionnalités
- ✅ **Verdict de conformité** — marquer chaque image COMPLIANT, NOT COMPLIANT ou SKIP
- 🔍 **Zoom / Lightbox** — cliquer sur une image pour la voir en plein écran
- 🏪 **Vérification de l'identifiant du point de vente** — coller un ID de magasin à côté de chaque URL ; il s'affiche clairement pendant la revue pour le comparer au ticket visible sur la photo
- 💾 **Sauvegarde & Reprise** — la progression est sauvegardée dans le localStorage pour reprendre plus tard sans perdre son avancement
- ⚡ **Sauvegarde automatique** — sauvegarde automatique toutes les 10 images
- 📊 **Résumé des résultats** — affiche un bilan complet à la fin de la session
- ⬇️ **Export CSV** — télécharger tous les résultats dans un fichier CSV compatible avec Excel

### Comment l'utiliser
1. Télécharger `image-reviewer.html`
2. L'ouvrir dans n'importe quel navigateur (Chrome, Firefox, Edge…)
3. Coller les URLs des images, une par ligne, dans ce format :
```
IMAGE_URL | STORE_ID
```
Exemple :
```
https://example.cloudfront.net/files/XXXX.jpg | ST-00142
https://example.cloudfront.net/files/YYYY.jpg | ST-00789
```
> L'identifiant du magasin est facultatif — vous pouvez coller uniquement l'URL si besoin.

4. Cliquer sur **Start Review**
5. Pour chaque image, cliquer sur **COMPLIANT**, **NOT COMPLIANT** ou **SKIP**
6. Cliquer sur **💾 Save** à tout moment pour sauvegarder (ou appuyer sur **S** au clavier)
7. À la fin, cliquer sur **Finish** pour voir le résumé et exporter le CSV

### Stack technique
| Technologie | Usage |
|---|---|
| HTML | Structure de l'application et des écrans |
| CSS | Thème sombre, mise en page, animations |
| JavaScript | Logique, localStorage, lightbox, export CSV |

### Aucune dépendance
Il s'agit d'un seul fichier `.html`. Pas de npm, pas d'étape de compilation, pas de connexion internet nécessaire pour l'exécuter.

---

## 📁 Files

| File | Description |
|---|---|
| `image-reviewer.html` | The full application — open this in your browser |
| `README.md` | This file |

---

## 👤 Author

**Mohamed Loubachria**  
Data Analyst & IT — Iris Studios  
[github.com/Mohamed-lou2](https://github.com/Mohamed-lou2)
