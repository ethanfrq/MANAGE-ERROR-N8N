# MANAGER_ERROR

Workflow **n8n** de **monitoring d’erreurs** : il détecte automatiquement les échecs d’exécution et envoie des **notifications** (email HTML + option Telegram), puis peut **classer** les emails (labels).

---

## 🧩 Objectif

- Être alerté dès qu’un workflow n8n échoue
- Recevoir un email HTML clair avec les infos utiles (node, message, execution id, date)
- Optionnel : envoyer une notification Telegram
- Optionnel : appliquer un label Gmail pour organiser les alertes

---

## ✅ Fonctionnalités

- **Error Trigger** : déclenchement sur erreur
- **Email HTML** : résumé lisible et actionnable
- **Telegram** (optionnel) : ping instantané
- **Gmail Label** (optionnel) : rangement automatique

---

## 🔐 Configuration (sans secrets)

Tout doit être géré via **Credentials n8n** (ne jamais commit des tokens / IDs / emails privés).

### Gmail (OAuth2)
- Configurer un credential Gmail OAuth2 dans n8n
- Utiliser le node Gmail pour :
  - envoyer un email de récap
  - (optionnel) ajouter un label sur un message

### Telegram (optionnel)
- Configurer un credential Telegram Bot
- Définir le **chat id** côté node Telegram

---

## ✉️ Contenu de l’email (recommandé)

Inclure (si disponible via Error Trigger) :
- **Workflow name**
- **Node name**
- **Error message**
- **Execution ID**
- **Timestamp**
- **Action recommandée** : ouvrir l’exécution, corriger le node, relancer

---

## 🚀 Installation / Import

1. Ouvrir n8n → Workflows
2. Importer le workflow (JSON)
3. Associer les credentials (Gmail / Telegram)
4. Activer le workflow

---

## 🛠️ Bonnes pratiques

- Créer un label Gmail dédié (ex: `n8n-alerts`)
- Ajouter un filtre Gmail (optionnel) pour regrouper les alertes
- Ajouter une liste de destinataires (admin + backup)
- Ajouter un “throttle” (si tu as beaucoup d’erreurs) pour éviter le spam

---

## 🗂️ Structure conseillée du repo

```text
.
├─ workflow.json        # export n8n (sans secrets)
├─ README.md
└─ create-readme.js
```

---

## 📜 Licence

À définir (MIT / privé / etc.).
