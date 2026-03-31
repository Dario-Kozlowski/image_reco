# Note decisionnelle - Projet detection image reelle vs image IA

## 1) Resume executif
Objectif: mettre en place un systeme de pre-filtrage qui estime si une image est probablement reelle, probablement generee par IA, ou incertaine.

Valeur business:
- Reduction du tri manuel
- Priorisation des cas sensibles
- Meilleure tracabilite des decisions

Positionnement:
- Outil d aide a la decision
- Pas une preuve absolue
- Decision finale humaine sur les cas incertains

Decision attendue: lancer un pilote de 30 jours avec criteres Go/No-Go explicites.

## 2) Probleme adresse
Les contenus visuels generes par IA augmentent fortement. Sans outil, les equipes passent du temps a verifier manuellement et le risque d erreur augmente.

Le projet cible un besoin pragmatique:
- Trier vite les cas faciles
- Isoler les cas douteux
- Conserver des traces d audit

## 3) Solution proposee
Approche hybride en 3 etages:
1. Modele IA de classification image (score realite)
2. Regles expertes (signaux visuels explicables)
3. Fusion des scores avec 3 sorties:
   - Probablement reelle
   - Incertaine
   - Probablement generee

Pourquoi ce choix:
- Plus robuste qu un modele seul
- Plus explicable pour les parties prenantes
- Plus prudent grace a la zone incertaine

## 4) Ce que le projet n est pas
- Ce n est pas un detecteur infaillible
- Ce n est pas un outil legal de preuve definitive
- Ce n est pas un remplacement complet de la revue humaine

## 5) Criteres de fiabilite
Metriques de reference avant generalisation:
- AUC >= 0.90
- Faux positifs sur images reelles <= 5%
- Recall classe IA >= 80%
- Taux de cas incertains <= 30% en phase pilote

Interpretation:
- Si les seuils sont atteints: passage en usage operationnel assiste
- Si non atteints: prolongation pilote et amelioration dataset/modele

## 6) Conditions de succes
1. Donnees de qualite
- Mix reel + IA multi-generateurs
- Variantes reelles (compression, recadrage, screenshot)
- Split strict train/validation/test sans fuite

2. Gouvernance claire
- Journalisation des decisions
- Revue humaine des cas incertains
- Boucle d amelioration continue

3. Cadre legal et confiance
- Base legale du traitement
- Retention minimale des images
- Message de prudence visible pour les utilisateurs

## 7) Risques et parades
Risque 1: faux positifs sur images reelles
- Parade: seuil prudent, zone incertaine, revue humaine

Risque 2: derive face a de nouveaux generateurs
- Parade: benchmark mensuel, re-entrainement periodique

Risque 3: dataset non representatif
- Parade: diversification des sources, audit qualite annotation

Risque 4: mauvaise interpretation du score
- Parade: format de sortie standardise et explicatif

## 8) Plan pilote 30 jours
Semaine 1:
- Cadrage usage, risques, metriques cibles
- Politique de decision et de revue humaine

Semaine 2:
- Constitution dataset v1
- Nettoyage et split anti-fuite

Semaine 3:
- Entrainement baseline
- Calibration des seuils et zone incertaine

Semaine 4:
- Pilote interne sur flux reel
- Rapport d evaluation et recommandation Go/No-Go

## 9) Livrables du pilote
- Rapport metriques + erreurs typiques
- Recommandation de seuils operationnels
- Procedure de revue humaine
- Plan d exploitation et de re-entrainement

## 10) Decision demandee au partenaire
Valider le lancement du pilote avec:
- Objectifs mesurables
- Gouvernance des erreurs
- Budget et ressources dedies sur 30 jours

Recommandation: Go pilote immediat, avec decision finale de generalisation conditionnee aux metriques cibles.
