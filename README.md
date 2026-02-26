# react-modal-wealthhealth

Composant **Modal React réutilisable**, converti depuis un plugin jQuery vers une architecture React moderne.

Ce composant respecte un **paradigme de programmation fonctionnel**, utilise **React Portal**, et est conçu pour être modulaire, maintenable et facilement intégrable dans n'importe quel projet React.

---

## ✨ Fonctionnalités

- ✅ Composant 100% fonctionnel (aucune classe)
- ✅ Utilisation de React Portal
- ✅ Fermeture avec la touche `Escape`
- ✅ Fermeture au clic sur l’overlay
- ✅ Blocage du scroll arrière-plan lorsque la modale est ouverte
- ✅ Gestion propre des effets et nettoyage au démontage
- ✅ Réutilisable et configurable

---

## 📦 Installation

### Depuis npm (recommandé)

```bash
npm install react-modal-wealthhealth
```

---

## 🚀 Utilisation

### 1️⃣ Ajouter un élément Portal dans `index.html`

```html
<div id="root"></div>
<div id="modal-root"></div>
```

### 2️⃣ Importer le composant

```jsx
import { Modal } from "react-modal-wealthhealth";
```

### 3️⃣ Exemple d’utilisation

```jsx
import { useState } from "react";
import { Modal } from "react-modal-wealthhealth";

function Example() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <button onClick={() => setIsOpen(true)}>Ouvrir la modale</button>

      <Modal isOpen={isOpen} onClose={() => setIsOpen(false)} title="Succès">
        Employé créé avec succès !
      </Modal>
    </>
  );
}
```

---

## 🔧 Props

| Prop     | Type     | Obligatoire | Description                           |
| -------- | -------- | ----------- | ------------------------------------- |
| isOpen   | boolean  | Oui         | Contrôle l'affichage de la modale     |
| onClose  | function | Oui         | Fonction appelée lors de la fermeture |
| title    | string   | Non         | Titre affiché en haut de la modale    |
| children | node     | Oui         | Contenu affiché à l'intérieur         |

---

## 🧠 Détails techniques

- Utilise `createPortal` pour rendre la modale en dehors de la hiérarchie DOM principale
- Utilise `useEffect` pour gérer les événements clavier
- Nettoie correctement les écouteurs au démontage
- Empêche le scroll de la page lorsque la modale est ouverte
- Architecture modulaire respectant le paradigme fonctionnel React

---

## 🏗 Architecture

react-modal-wealthhealth/
│
├── src/
│ ├── Modal.jsx
│ └── Modal.css
│
├── index.js
├── package.json
└── README.md

---

## 📌 Contexte du projet

Ce composant a été développé dans le cadre d’un projet de migration d’un plugin jQuery vers une solution React moderne, dans une optique d’amélioration des performances et de maintenabilité.

---

## 📄 Licence

ISC
