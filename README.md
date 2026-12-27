![Red954 — Applications, photo et jeux vidéo](./red954.svg)

Je crée des outils pour gagner du temps et j’explore des idées de jeux pour en perdre un peu, avec plaisir.

## PhotoClasse

**Retrouver, trier et archiver ses photos sur Windows.**  
`Windows x64` · `Hors ligne` · `Sans abonnement` · `Français et anglais`

Dix ans de photos, trois disques et des centaines de fichiers nommés `IMG_0001.jpg`. C’est ce qui m’a donné envie de créer PhotoClasse.

> **Tests privés en cours.** La version stable n’est pas encore disponible au téléchargement.

[![Galerie de PhotoClasse avec filtres, notes et groupes de doublons](./images/galerie.png)](./images/galerie.png)

*Galerie de démonstration en thème clair. Les notes proposées vous aident à trier. Vos choix restent prioritaires.*

### De la carte mémoire aux archives

1. **Explorer** les dossiers et sous-dossiers de plusieurs disques dans un seul catalogue.
2. **Comparer** les doublons, noter les images au clavier et protéger les photos à conserver.
3. **Prévisualiser** le classement par date avant de lancer la copie, puis contrôler son intégrité par empreinte SHA-256.

<details>
<summary><strong>Voir le tableau de bord en thème sombre</strong></summary>

![Tableau de bord de démonstration avec les doublons et les dates à vérifier](./images/bilan.png)

Sur les 51 images de cet exemple, PhotoClasse signale 5 groupes de doublons exacts et 12 dates à vérifier avant le classement.

</details>

### Et si deux photos différentes portent le même nom ?

| Avant | Après |
| --- | --- |
| `Carte A/IMG_0001.jpg` | `2025/08/IMG_0001.jpg` |
| `Disque B/IMG_0001.jpg` | `2025/08/IMG_0001_2.jpg` |

Les deux photos sont conservées. La seconde reçoit un suffixe pour éviter d’écraser la première.

## En exploration

- **Applications et utilitaires** — Simplifier les tâches répétitives, comme renommer une série de fichiers avec un aperçu avant validation.
- **Photographie** — Imaginer des outils qui facilitent le passage de la carte mémoire à la sélection finale.
- **Jeux et mini-jeux** — Commencer par une mécanique simple, une partie courte et une bonne raison de rejouer.

---

**Outils de travail**　`Python`　`PySide6`　`SQLite`　`PowerShell`
