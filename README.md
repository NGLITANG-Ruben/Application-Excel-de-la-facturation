# 🧾 Application Excel de la facturation

Application de **gestion complète de la facturation** développée avec **Excel (macros et VBA)**. Elle permet de créer et générer au format **PDF** des **devis, bons de commande, bons de livraison et factures**, et offre un **tableau de bord interactif** pour suivre les indicateurs clés de performance (KPI).

---

## 🚀 Fonctionnalités

- **Tableau de bord dynamique** : chiffre d'affaires HT, TVA, chiffre d'affaires TTC, total payé et total impayé.
- **Filtres par année et par mois** pour analyser l'activité sur la période souhaitée.
- **Graphiques** : chiffre d'affaires par état de paiement, par mode de paiement, tendance des ventes, top 5 des clients.
- **Suivi des dernières factures** avec leur état (payée / impayée).
- **Devis, bon de commande, bon de livraison et facture** : modèles prêts à remplir, avec numérotation automatique (ex. `D2026-09-0001`, `L2026-09-0001`, `F2026-09-0001`).
- **Génération de documents en PDF** et enregistrement dans des dossiers dédiés.
- **Liste des factures** avec état de paiement, mode de paiement et lien pour consulter le document.
- **Paramétrage** des informations de l'entreprise, des produits, des clients et des dossiers d'enregistrement.

---

## 🛠️ Technologies utilisées

| Outil | Rôle |
|-------|------|
| Microsoft Excel | Interface, formules, tableaux et graphiques |
| Macros Excel / VBA | Automatisation des tâches et génération des PDF |
| Tableaux croisés dynamiques et segments | Tableau de bord interactif |

---

## 📁 Structure du dépôt

```text
Application-Excel-de-la-facturation/
├── Application de la facturation.xlsm   # Application principale (avec macros)
├── Documents/                           # Documents générés (devis, commandes, livraisons, factures)
├── Données/                             # Données de l'application
├── IMAGES/                              # Captures d'écran du README
└── README.md
```

---

## 🗂️ Feuilles du classeur

| Feuille | Rôle |
|---------|------|
| Tableau de bord | Indicateurs, graphiques et filtres |
| Devis | Création et impression d'un devis |
| Commande | Création d'un bon de commande |
| Livraison | Création d'un bon de livraison |
| Facture | Création et enregistrement d'une facture |
| Liste Factures | Historique et suivi des factures |
| Parametres | Informations entreprise, produits, clients et dossiers |
| Traitement | Calculs et traitements internes |

---

## 📸 Aperçu de l'application

### Tableau de bord
![Tableau de bord](IMAGES/Dashbord.PNG)

### Devis
![Devis](IMAGES/Devis.PNG)

### Bon de livraison
![Bon de livraison](IMAGES/Livraison.PNG)

### Création d'une facture
![Facture](IMAGES/facture.PNG)

### Liste des factures
![Liste des factures](IMAGES/Liste_factures.PNG)

### Paramètres
![Paramètres](IMAGES/Parametre.PNG)

---

## ⚙️ Installation et utilisation

1. **Téléchargez** le fichier `Application de la facturation.xlsm` (bouton vert **Code** → **Download ZIP**, ou via `git clone`).
2. **Ouvrez-le avec Microsoft Excel** (version de bureau) et cliquez sur **Activer le contenu / Activer les macros** : elles sont indispensables au fonctionnement.
3. Allez dans la feuille **Parametres** et renseignez :
   - les **informations de votre entreprise** ;
   - les **dossiers d'enregistrement** (devis, bons de commande, bons de livraison, factures) : adaptez les chemins à votre ordinateur ;
   - vos **produits** (désignation, référence, prix) et vos **clients**.
4. Créez vos documents depuis les onglets **Devis**, **Commande**, **Livraison** et **Facture** avec les boutons **Nouveau**, **Annuler**, **Imprimer** ou **Enregistrer**.
5. Suivez votre activité dans le **Tableau de bord** (bouton d'actualisation en haut à droite).

> ⚠️ Les données présentes dans le fichier (clients, produits, factures) sont des **exemples fictifs** destinés à la démonstration.

---

## 📋 Prérequis

- Microsoft Excel (Windows) avec **macros activées**
- Un dossier local accessible en écriture pour l'enregistrement des PDF

---

## 🤝 Contribution

Les suggestions sont les bienvenues : ouvrez une *issue* ou proposez une *Pull Request*.

---

## 📧 Contact

**NGLITANG Ruben** – [GitHub](https://github.com/NGLITANG-Ruben)

---

⭐ Si ce projet vous est utile, n'hésitez pas à lui donner une étoile !