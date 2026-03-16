# BarForge — Générateur de codes-barres professionnel

![BarForge](https://img.shields.io/badge/version-1.0.0-E8C872?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/deploy-GitHub%20Pages-blue?style=flat-square)

**Générez des codes-barres et QR codes professionnels, scannables et prêts pour la production.**

🔗 **[Voir l'application en ligne](https://nmr-gtb.github.io/barforge/)**

---

## Fonctionnalités

### 10 formats de codes-barres
- **EAN-13** — Commerce retail international (GS1)
- **EAN-8** — Petits produits
- **UPC-A** — Amérique du Nord
- **Code 128** — Logistique et transport
- **Code 39** — Industrie et défense
- **ITF-14** — Cartons et palettes
- **Pharmacode** — Industrie pharmaceutique
- **MSI** — Gestion de stock
- **Codabar** — Bibliothèques
- **QR Code** — Scannage mobile universel

### Personnalisation complète
- **Dimensions** : largeur, hauteur des barres, marge
- **Couleurs** : barres et fond, picker + hex
- **Typographie** : 12 polices, taille, graisse, alignement, position
- **QR Code** : 4 niveaux de correction d'erreur, taille module

### 5 formats d'export
- **PNG HD** — ×3 résolution pour impression
- **SVG** — Vectoriel, qualité infinie
- **JPG** — Universel, léger
- **WebP** — Web optimisé
- **PDF** — Prêt pour impression pro

### Génération par lot
- Jusqu'à 50 codes en une fois
- Un code par ligne

---

## Utilisation

1. Choisissez un format de code-barres
2. Saisissez vos données
3. Personnalisez (dimensions, couleurs, typographie)
4. Cliquez **Générer**
5. Exportez dans le format souhaité

**Raccourci clavier** : `Ctrl + Entrée` pour générer rapidement.

---

## Déploiement

L'application est un fichier HTML unique — aucun build nécessaire.

### GitHub Pages
Le site est automatiquement déployé via GitHub Pages depuis la branche `main`.

### Self-hosted
Copiez simplement `index.html` sur n'importe quel serveur web.

---

## Technologies

- **HTML/CSS/JS** — Zéro framework, zéro dépendance build
- **JsBarcode** — Génération de codes-barres (via CDN)
- **QRCode.js** — Génération de QR codes (via CDN)
- **Google Fonts** — Playfair Display, DM Sans, JetBrains Mono

---

## Normes & conformité

Les codes-barres générés respectent les normes **GS1 internationales**. Pour commercialiser des produits en retail avec un EAN-13 ou UPC-A, un préfixe entreprise GS1 est nécessaire (obtenu auprès de [GS1 France](https://www.gs1.fr)).

Pour un usage interne (logistique, inventaire), les formats Code 128, Code 39, MSI sont libres d'utilisation.

---

## Licence

MIT — Utilisation libre, y compris commerciale.
