# A11y-Toolbox

# 🧰 Boîte à outils Accessibilité Web

Bienvenue dans cette boîte à outils dédiée à l’**accessibilité numérique** (a11y).  
Ce repo a pour but de centraliser des **ressources, outils, snippets de code et bonnes pratiques** pour aider les développeurs à créer des sites web accessibles à tous.

---

## 📖 Sommaire
1. [Pourquoi l’accessibilité ?](#-pourquoi-laccessibilité-)
2. [Audit & Vérification](#-audit--vérification)
3. [Guides & Documentation](#-guides--documentation)
4. [Snippets & Composants accessibles](#-snippets--composants-accessibles)
5. [Outils d’automatisation](#-outils-dautomatisation)
6. [Ressources de formation](#-ressources-de-formation)
7. [Checklist rapide](#-checklist-rapide)

---

## 🌍 Pourquoi l’accessibilité ?
- Garantir l’accès aux contenus pour **tous les utilisateurs**, y compris les personnes en situation de handicap.  
- Respecter les standards internationaux (**WCAG**, **RGAA** en France).  
- Améliorer l’**expérience utilisateur** (navigation clavier, contrastes, ergonomie).  
- Réduire les risques légaux pour les organisations.

---

## 🔍 Audit & Vérification
**Extensions navigateurs :**
- [WAVE](https://wave.webaim.org/extension/)  
- [axe DevTools](https://www.deque.com/axe/devtools/)  
- [Accessibility Insights](https://accessibilityinsights.io/)  

**Outils en ligne :**
- [Lighthouse](https://developers.google.com/web/tools/lighthouse/)
- [Contrast Checker](https://contrast-ratio.com/)  
- [Color Oracle](https://colororacle.org/) (simulateur de daltonisme)  

---

## 📘 Guides & Documentation
- [WCAG – Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)  
- [RGAA – Référentiel français](https://www.numerique.gouv.fr/publications/rgaa-accessibilite/)  
- [Inclusive Components](https://inclusive-components.design/)
- [Checklist A11Y Project](https://www.a11yproject.com/checklist/)  

---

## 🧩 Snippets & Composants accessibles
Exemples de code dans le dossier [`/snippets`](./snippets) :
- Boutons accessibles  
- Formulaires avec labels et messages d’erreur  
- Modales avec gestion du focus  
- Navigation clavier pour menus  

---

## ⚙️ Outils d’automatisation
- **Tests automatisés :**
  - [axe-core](https://github.com/dequelabs/axe-core)  
  - [pa11y](https://pa11y.org/)  
  - [jest-axe](https://github.com/nickcolley/jest-axe)

- **Intégration CI/CD :**
  - [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci)  
  - Plugins GitHub Actions pour audits automatiques  

---

## 🎓 Ressources de formation
- [Access42](https://access42.net/) (français)  
- [Deque University](https://dequeuniversity.com/)  
- Talks & vidéos :  
  - [Marcy Sutton – Accessibility Talks](https://marcysutton.com/)  
  - [YouTube W3C Web Accessibility Initiative](https://www.youtube.com/user/w3cwebaccessibility)  

---

## ✅ Checklist rapide
Avant de livrer un projet, vérifier :  
- [ ] Contraste suffisant entre texte et arrière-plan  
- [ ] Chaque image a un attribut `alt` pertinent  
- [ ] Navigation au clavier possible et focus visible  
- [ ] Les formulaires ont des labels liés aux champs  
- [ ] Les titres sont hiérarchisés correctement (`h1`, `h2`, etc.)  
- [ ] Pas uniquement la couleur pour transmettre une information  
- [ ] Les rôles et attributs ARIA sont utilisés avec parcimonie et correctement   
