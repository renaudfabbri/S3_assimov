# Quiz — « Cercle vicieux » (Runaround)

Quiz HTML interactif autonome, niveau **A2 (CECRL)**, sur la nouvelle d'Isaac Asimov **« Cercle vicieux »** (titre original : *Runaround*, 1942), extrait du *Cycle des Robots*.

## 📋 Contenu

- **20 questions** réparties en 4 thèmes (5 questions chacun) :
  - 📖 Compréhension du texte
  - 🔄 Conjugaison (présent, passé composé, imparfait, plus-que-parfait, futur simple)
  - ✍️ Grammaire (articles partitifs, comparatifs, démonstratifs, prépositions, négation)
  - 📚 Vocabulaire (mots-clés de la nouvelle)
- Saisie obligatoire du nom et prénom
- Feedback pédagogique après chaque réponse
- Détail des résultats par thème
- **Envoi automatique des résultats par e-mail** à `r.fabbri@fjt-tarbes.fr`

## 🚀 Déploiement sur GitHub Pages

### 1. Créer un nouveau dépôt GitHub

Sur [github.com](https://github.com), créer un dépôt public, par exemple :
- Nom : `quiz-runaround-a2`
- Visibilité : **Public**

### 2. Téléverser le fichier `index.html`

Sur la page du dépôt, cliquer sur **« Add file » → « Upload files »**, glisser-déposer `index.html`, puis **« Commit changes »**.

### 3. Activer GitHub Pages

- Aller dans **Settings → Pages**
- Source : **Deploy from a branch**
- Branche : **main** (ou `master`), dossier : **/(root)**
- Cliquer **Save**

L'URL publique apparaît au bout de 1 à 2 minutes :
```
https://<votre-utilisateur>.github.io/quiz-runaround-a2/
```

### 4. Partager le lien aux apprenants

Le quiz fonctionne sur ordinateur, tablette et smartphone. Aucune installation, aucun compte. Le lien peut être :
- envoyé par e-mail aux stagiaires,
- partagé via QR-code en classe,
- intégré dans un LMS / Moodle / ENT.

## 📧 Réception des résultats

Quand un apprenant termine le quiz et clique sur **« Envoyer mes résultats au formateur »**, son client e-mail s'ouvre avec :
- **Destinataire** pré-rempli : `r.fabbri@fjt-tarbes.fr`
- **Objet** : `[Runaround A2] Nom Prénom — XX%`
- **Corps** : score global + détail par thème + détail des 20 réponses

L'apprenant n'a plus qu'à cliquer **Envoyer**.

## 🧪 Tests effectués

- ✅ Distribution équilibrée des bonnes réponses (A=5, B=5, C=5, D=5)
- ✅ Séquence non prévisible (`CACDBABCDBCABDABDACD`), aucune triple identique
- ✅ Simulation complète des 20 questions → résultats → envoi e-mail
- ✅ Toutes les bonnes réponses revérifiées manuellement
- ✅ Données passées via `json.dumps` (pas de bug d'apostrophe)
- ✅ Couverture du livre embarquée en base64
- ✅ Questions **toutes différentes** de celles du dossier papier

## 📚 Note pédagogique

Ce quiz est **complémentaire** du dossier papier : aucune question n'est reprise telle quelle.
Idéal pour une **deuxième séance** de révision, ou pour évaluer ce qui a été retenu après le travail sur le dossier.

---

**FJT-Tarbes** · Niveau A2 (CECRL) · Quiz pédagogique pour la formation linguistique.
