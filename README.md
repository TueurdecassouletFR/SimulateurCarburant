# Simulateur Coût Carburant & Viabilité Budgétaire

Outil interactif permettant de simuler l’impact des variations de prix des carburants et de l’électricité sur le budget mensuel du foyer.

## Fonctionnalités

### Configuration du Foyer
- Permet d’ajouter plusieurs salaires mensuels
- Permet d’ajouter plusieurs véhicules du foyer
- Possibilité de modifier le **nom** de chaque véhicule
- Choix du type de carburant / motorisation pour chaque véhicule :
  - Diesel, SP95/E10, SP98, E85, GPL
  - Hybride Essence ou Diesel (avec carburant principal + électrique)
  - 100% Électrique
- Paramétrage des charges fixes mensuelles (loyer, alimentation, eau/élec/gaz, internet, assurances, autres)

### Prix des Carburants et Électricité
- **Carburants** : Récupération manuelle ou saisie des prix locaux (SP95, SP98, Diesel, E85, GPL)
- **Électricité** : Simulation de différentes tarifications EDF (Bleu, Vert, Zen, Tempo…) avec puissance d’abonnement
- **Recharge extérieure** (optionnel selon le mode)

### Tableau de Viabilité Budgétaire
- Simulation des variations de prix de -50% à +50% (pas personnalisable)
- Affichage clair de l’impact sur :
  - Coût par véhicule
  - Total carburant mensuel
  - Pourcentage du revenu
  - Reste à vivre mensuel
  - Niveau de viabilité (Viable / Difficile / Critique / Déficit)
- Colonne **PRIX CARBURANTS (€/L)** : affiche uniquement les carburants utilisés par vos véhicules au format :  
  `DIESEL : 2.19 | SP95 : 1.99 | E85 : 0.81`

### Modes disponibles
- **Voitures Normal** : Mode simple (principalement thermique)
- **Voitures Multi Types** : Active les hybrides rechargeables et full électrique
- **Recharge Maison** / **Recharge Mixte** : Permet d’activer la simulation de recharge extérieure

## Comment utiliser

1. Ouvrez le fichier `simulateur.html` dans votre navigateur (aucune installation requise).
2. Remplissez les informations de votre foyer :
   - Salaires
   - Véhicules (nom, type, consommation mensuelle)
   - Charges fixes
3. Saisissez les prix actuels des carburants et de l’électricité (ou utilisez les valeurs par défaut).
4. Ajustez les paramètres du tableau (variation min, max, pas).
5. Observez en temps réel l’impact sur votre budget grâce au tableau dynamique.

## Astuces

- Vous pouvez renommer librement chaque véhicule directement dans la section « Véhicules du foyer ».
- Le tableau s’actualise automatiquement à chaque modification.
- Les colonnes inutiles ont été supprimées pour plus de lisibilité (Électricité, Alimentation ajustée, Budget global).
- Seuls les carburants réellement utilisés par vos véhicules apparaissent dans la colonne Prix Carburants.

## Technologies utilisées

- HTML5 + CSS3
- JavaScript vanilla (aucune dépendance externe)
- Design responsive et mode sombre/clair

## Auteur

Créé par **Tueurdecassoulet**

- 𝕏 Principal : [@Tueur2cassoulet](https://x.com/Tueur2cassoulet)
- 𝕏 Secondaire : [@CensureMoi](https://x.com/CensureMoi)

---

**Note** : Cet outil est à but éducatif et de simulation. Les prix réels peuvent varier selon votre localisation et votre fournisseur.
