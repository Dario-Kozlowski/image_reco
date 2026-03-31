# Cahier de mise en place

## 1) Objectif du projet
Concevoir un systeme de pre-filtrage capable d'estimer si une image est:
- probablement reelle
- probablement generee par IA
- incertaine (revue humaine obligatoire)

Ce systeme ne doit pas etre presente comme une preuve absolue, mais comme un outil d'aide a la decision.

## 2) Cas d'usage et niveau de risque
Definir des le depart l'usage exact:
- moderation de contenus
- tri editorial
- verification interne
- assistance a l'enquete

Puis definir le cout des erreurs:
- faux positif (image reelle classee IA)
- faux negatif (image IA classee reelle)

Regle pratique:
- si le faux positif est critique, privilegier la prudence et augmenter la zone "incertaine".

## 3) Architecture fonctionnelle recommandee
Pipeline en 4 couches:
1. Ingestion image (upload, URL, lot)
2. Analyse modelee (classifieur reelle vs generee)
3. Regles expertes (indices visuels + contexte)
4. Fusion et decision finale (reelle / generee / incertaine)

Sortie minimale a stocker:
- score_modele (0 a 1)
- score_regles (0 a 1)
- score_final (0 a 1)
- decision
- raison_principale
- version_modele
- horodatage

## 4) Donnees: exigences de fiabilite
La robustesse depend d'abord du dataset.

### 4.1 Sources recommandees
- Images reelles: photos smartphone, reflex, reseaux sociaux (si legalement permis)
- Images IA: plusieurs generateurs (ex: SDXL, Midjourney, DALL-E, Flux, autres)

### 4.2 Diversite obligatoire
Inclure des variations:
- resolution basse et haute
- compression forte et faible
- recadrage, redimensionnement, screenshot
- bruit, filtres, retouches legeres
- scenes difficiles (peau, cheveux, texte, foule, architecture)

### 4.3 Split anti-fuite
Separations strictes:
- train: ~70%
- validation: ~15%
- test: ~15%

Contraintes:
- aucune image quasi-identique entre train/val/test
- idealement, au moins un generateur reserve uniquement au test pour mesurer la generalisation.

## 5) Annotation et gouvernance data
Pour chaque image, conserver:
- label principal: real ou ai
- source
- generateur (si connu)
- transformations appliquees
- niveau de confiance annotation

Ajouter une politique de qualite:
- echantillon audite chaque semaine
- taux d'accord annotateurs mesure
- correction des labels litigieux

## 6) Strategie modeles
Approche en 2 etages:

1. Baseline rapide
- modele pre-entraine de classification image
- fine-tuning binaire sur dataset v1

2. Version robuste
- entrainement avec hard negatives (cas qui trompent souvent)
- eventuellement ensemble de modeles

Conseil:
- garder une baseline simple pour comparaison continue.

## 7) Regles expertes (couche explicable)
Exemples de signaux utiles:
- texte incoherent ou illisible dans l'image
- details anatomiques improbables
- motifs repetitifs anormaux
- artefacts de fusion lumiere/ombres
- incoherences de perspective locale

Attention:
- ces regles ne remplacent pas le modele
- elles servent a augmenter l'explicabilite et la prudence.

## 8) Fusion des scores et seuils
Utiliser un score final calibre:

score_final = w1 * score_modele + w2 * score_regles

Puis appliquer 3 zones:
- [0.00, T1): probablement reelle
- [T1, T2]: incertaine
- (T2, 1.00]: probablement generee

Exemple de depart:
- T1 = 0.35
- T2 = 0.65

Ces seuils doivent etre calibres sur validation, pas choisis arbitrairement.

## 9) Metriques a suivre avant mise en prod
Minimum obligatoire:
- precision (classe IA)
- recall (classe IA)
- F1
- AUC ROC
- taux de faux positifs sur classe reelle

Evaluation complementaire:
- performance par type de source
- performance par niveau de compression
- performance par generateur (vu/non vu)

## 10) Critere d'acceptation (go/no-go)
Definir des seuils metier avant developpement final.

Exemple (a adapter):
- AUC >= 0.90
- faux positifs <= 5% sur reel
- recall IA >= 80%
- couverture "incertaine" <= 30%

Si ces criteres ne sont pas atteints:
- pas de mise en production automatique
- rester en mode assistance humaine.

## 11) Securite, legal et conformite
Verifier:
- base legale de collecte et traitement des images
- conservation minimale des donnees
- anonymisation si necessaire
- politique d'acces et journalisation

Ajouter un avertissement utilisateur:
"Le resultat est probabiliste et ne constitue pas une preuve definitive."

## 12) Exploitation et amelioration continue
En production:
- monitorer les metriques dans le temps
- detecter la derive (drift)
- rejouer periodiquement un benchmark fixe
- alimenter une boucle de re-entrainement avec cas corriges par humains

Cadence recommandee:
- revue metriques hebdomadaire
- re-entrainement mensuel (ou selon derive observee)

## 13) Plan de mise en oeuvre (30 jours)
### Semaine 1: cadrage
- finaliser usage, risques, metriques cibles
- definir schema de donnees et protocole annotation

### Semaine 2: dataset v1
- collecter, nettoyer, dedoublonner
- creer split strict train/val/test

### Semaine 3: baseline + calibration
- entrainer baseline
- calibrer T1/T2
- ajouter regles expertes v1

### Semaine 4: pilote
- deploiement interne en pre-filtrage
- revue des erreurs
- backlog priorise pour v2

## 14) Check-list de lancement
- objectifs et limites formalises
- dataset versionne et audite
- split anti-fuite valide
- metriques cibles atteintes
- zone incertaine activee
- logs et monitoring actifs
- message de prudence visible
- procedure de re-entrainement documentee

## 15) Livrables attendus
- specification fonctionnelle
- protocole data + annotation
- rapport d'evaluation (metriques + erreurs)
- guide d'exploitation (monitoring + retrain)
- politique de conformite et retention
