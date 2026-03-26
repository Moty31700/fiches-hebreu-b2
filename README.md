# 📜 Fiches Pédagogiques Hébreu-Français · B2

Fiches HTML **autonomes** (un seul fichier, aucune dépendance) pour l'apprentissage de l'hébreu niveau B2.  
Charte parchemin · Noto Serif Hebrew + Crimson Pro · Approche Montessori · Responsive bureau / iPad / iPhone

---

## 📂 Fiches disponibles

| Fichier | Thème | Niveau | Source |
|--------|-------|--------|--------|
| [`fiche_masken_v2.html`](./fiche_masken_v2.html) | **מסכן · מסכנות** — Voyage étymologique du mot « pauvre » : des entrepôts d'Akkad aux banlieues de Paris | B2 | Article original |
| [`fiche_nowruz.html`](./fiche_nowruz.html) | **נורוז · ליל הסדר** — Comment nous avons emprunté le Seder à l'Iran | B2 | נתי גבאי, 23.03.26 |

---

## ✨ Fonctionnalités communes

| Fonction | Détail |
|----------|--------|
| 🔊 **Audio TTS** | Lecture hébreu voix `he-IL`, vitesse réglable (lente / normale / rapide), bouton par paragraphe + lecture globale |
| 👁 **Cacher le français** | Un bouton masque/révèle toutes les traductions simultanément (paragraphes, vocabulaire, tableaux) |
| 🧩 **Jeu de tuiles** | 10 phrases à reconstituer par clic ou glisser-déposer, vérification stricte mot à mot, bouton « Voir la réponse » + audio de la solution |
| 📚 **Vocabulaire** | Verbes (racine + binyan), Noms, Adjectifs, Mots de liaison, Slang & Expressions — mots surlignés en jaune dans le texte |
| 🗺️ **Tableau comparatif / récapitulatif** | Synthèse étymologique ou comparaison culturelle selon la fiche |
| 🗂 **Menu de navigation** | Nav latérale sticky (bureau), icônes compactes (iPad), tiroir coulissant ☰ (mobile) |
| 📱 **PWA-ready** | Meta Apple incluses — installable sur écran d'accueil iPad/iPhone via Safari |

---

## 📱 Utilisation sur iPad / iPhone

1. Ouvrir le fichier `.html` dans **Safari**
2. Icône **Partager** → **« Sur l'écran d'accueil »**
3. La fiche se lance comme une app, sans barre d'adresse

> Les icônes PWA centralisées sont hébergées sur  
> `https://moty31700.github.io/assets/`

---

## 🖥 Breakpoints responsive

| Largeur | Mode |
|---------|------|
| > 900 px | Nav latérale sticky complète |
| 601 – 900 px | Nav réduite aux icônes emoji (iPad) |
| ≤ 600 px | Bouton FAB ☰ + tiroir coulissant du bas (iPhone) |

---

## 🎨 Charte graphique

- **Couleurs** : fond parchemin `#f5ecd7`, accent bordeaux `#8b3a0f`, or `#c9960c`, vert `#5a6e2c`
- **Polices** : [Noto Serif Hebrew](https://fonts.google.com/noto/specimen/Noto+Serif+Hebrew) (texte hébreu) + [Crimson Pro](https://fonts.google.com/specimen/Crimson+Pro) (texte français)
- **Mots de vocabulaire** : surlignés en jaune `#ffe066` dans le texte
- **Sans nikoud** (hébreu non vocalisé) — niveau B2

---

## 📖 Sources

- **fiche_masken_v2** : article original sur l'étymologie de מסכן
- **fiche_nowruz** : נתי גבאי, *כך שאלנו מהאיראנים את ליל הסדר*, 23.03.2026  
  Basé sur : Dr. Esther Shkalim, *מה נשתנה באמת? השפעות ראש השנה הפרסי הנוכרי הקדום (הנורוז) על מנהגי פסח וההגדה בעדות ישראל*

---

## 🔧 Standard technique

Chaque fiche est un **fichier HTML unique autonome** :
- Aucun serveur requis — ouverture directe dans le navigateur
- Polices chargées depuis Google Fonts (connexion internet nécessaire)
- Audio via Web Speech API native du navigateur (`he-IL`)
- Jeu de tuiles : drag & drop natif + clic tactile

---

*Projet personnel d'apprentissage de l'hébreu · Approche Montessori · Charte parchemin*
