# Travaux Pratiques (TP) 1 : Du RAG fonctionnel au mur de complexité

## 8.1 Contexte métier et objectifs du TP

**Problématique métier :** Dans le cadre de la lutte contre la fraude et le blanchiment (LCB-FT), un analyste conformité doit auditer des opérations bancaires suspectes. Pour statuer, il doit croiser deux types d'informations : **les référentiels réglementaires** (normes, codes marchands, politique interne) et **les données transactionnelles** (historique des opérations, plafonds de cartes, profils clients).

Dans ce premier TP, l'objectif n'est pas encore de coder la boucle agentique complète. Nous allons plutôt éprouver les capacités et les limites d'une architecture RAG classique en deux étapes :

* **Étape 1 — Implémenter et valider un moteur RAG en Python pur :** construire l'indexation et la recherche par similarité cosinus sur nos référentiels documentaires (codes MCC, indicateurs AML Red Flags, politique interne) et vérifier qu'il répond avec précision aux questions documentaires.
* **Étape 2 — Confrontation aux cas d'usage transactionnels (le mur du RAG) :** soumettre au même moteur RAG des questions d'audit sur des transactions et comptes clients réels issus de Kaggle, et diagnostiquer précisément pourquoi le RAG échoue ou hallucine.

---

## 8.2 Sources de données réelles et référentiels publics du TP

Ces mêmes sources seront conservées dans le Module 2 afin d'assurer une continuité totale sur le cas d'usage :

| Source | Type | Lien d'accès | Rôle dans le fil rouge (Module 1 & Module 2) |
| :--- | :--- | :--- | :--- |
| **Financial Transactions Dataset: Analytics (Kaggle)** | Données structurées (CSV + JSON) | https://www.kaggle.com/datasets/computingvictor/transactions-fraud-datasets | Tables `transactions_data.csv`, `cards_data.csv`, `users_data.csv` et `mcc_codes.json` (requièrent des outils d'accès dans le Module 2). |
| **Bank Transaction Dataset for Fraud Detection (Kaggle)** | Données structurées (CSV léger ~2 500 lignes) | https://www.kaggle.com/datasets/valakhorasani/bank-transaction-dataset-for-fraud-detection | Jeu alternatif léger pour analyser l'historique par `AccountID`, `DeviceID`, `Location` et `LoginAttempts`. |
| **Citibank Merchant Category Codes Manual** | Document PDF public | https://www.citibank.com/tts/solutions/commercial-cards/assets/docs/govt/Merchant-Category-Codes.pdf | **Corpus RAG (Module 1) :** définitions officielles des plages de codes marchands MCC (ex. 4800-4999, 5000-5999). |
| **AML Red Flag Indicators Guide (CILEx)** | Document PDF public | https://cilexregulation.org.uk/wp-content/uploads/2018/12/AML-Red-Flag-Indicators.pdf | **Corpus RAG (Module 1) :** signaux d'alerte liés aux opérations atypiques ou disproportionnées par rapport au profil. |
| **Politique interne de décision (fournie dans le TP)** | Fiche règle métier | Intégrée dans le script du TP (`POL-01`) | **Corpus RAG (Module 1) :** règles liant les catégories MCC, les ratios de plafond carte et l'historique aux décisions. |

---

## 8.3 Questions d'évaluation du moteur RAG

Pour valider le fonctionnement nominal du RAG (Étape 1) puis mettre en évidence son mur de complexité (Étape 2), le système sera interrogé sur les deux séries de questions suivantes :

### Série 1 : Questions documentaires (Étape 1 — Réponse attendue par le RAG)
*Ces questions portent uniquement sur le corpus non structuré (PDF et fiche `POL-01`).*

1. **Classification MCC :** *« À quelle catégorie d'activité correspond la plage de codes marchands 4800-4999 et quels services regroupe-t-elle ? »*
2. **Indicateurs d'alerte (AML) :** *« Quels sont les principaux signaux d'alerte (Red Flags) liés à des opérations financières atypiques ou disproportionnées ? »*
3. **Règle métier interne :** *« Quelle décision s'applique lorsqu'une transaction présente un ratio élevé par rapport au plafond de la carte sur une catégorie MCC sensible ? »*

### Série 2 : Questions transactionnelles (Étape 2 — Zone d'échec du RAG)
*Ces questions nécessitent des calculs, des agrégations ou des jointures sur les données tabulaires (CSV/JSON), hors de portée d'une recherche sémantique.*

1. **Agrégation temporelle :** *« Quel est le montant cumulé et le nombre total de transactions réalisées par le client `user_id = 1642` sur les 30 derniers jours ? »*
2. **Calcul de ratio et croisement :** *« La transaction `12015981` respecte-t-elle le ratio de plafond défini dans la politique `POL-01` au regard de la limite de crédit associée à la carte dans `cards_data.csv` ? »*
