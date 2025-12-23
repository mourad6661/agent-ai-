# Agent IA Multimodal pour l’Assistance Médicale Dermatologique

## Introduction

L’objectif de ce projet est de développer un **assistant médical intelligent multimodal** capable de :

- analyser des images dermatologiques,
- comprendre des descriptions textuelles fournies par le patient,
- fournir un **diagnostic raisonné** accompagné de **recommandations personnalisées**, à titre informatif.

Pour atteindre cet objectif, le système repose sur l’intégration de **trois modules complémentaires** combinant vision par ordinateur, recherche documentaire médicale et raisonnement multimodal.

---

## Architecture du Système

### 1. Module Vision – Modèle YOLO11

Ce module repose sur un modèle de **vision par ordinateur YOLO11**, entraîné sur un vaste jeu de données dermatologiques (environ **15 000 images annotées**).

Il permet de :
- détecter différents types de lésions cutanées,
- localiser précisément les régions pertinentes à l’aide de *bounding boxes*,
- fournir des **scores de confiance** pour chaque détection.

Ce composant constitue la **base de l’analyse visuelle** du patient.

---

### 2. Module RAG – Moteur de Recherche Médical

Le système intègre un moteur de recherche documentaire basé sur l’approche **RAG (Retrieval-Augmented Generation)**.

Il s’appuie sur :
- une base de **205 documents médicaux spécialisés**,
- une vectorisation des documents via des **embeddings** pour une recherche rapide et précise,
- une récupération automatique de **sources médicales fiables** afin de justifier chaque réponse.

Ce module garantit que les recommandations produites sont **fondées sur des références médicales validées**.

---

### 3. Agent IA Multimodal – Diagnostic Raisonné

L’agent multimodal fusionne trois types d’informations :

- les sorties du modèle YOLO (analyse d’image),
- les documents pertinents fournis par le module RAG (preuves médicales),
- les informations textuelles issues du dialogue avec le patient (symptômes, contexte, historique).

Grâce à cette approche intégrée, l’agent est capable de :
- produire un **diagnostic raisonné**, structuré et compréhensible,
- générer des **recommandations adaptées** au patient,
- citer les **sources médicales utilisées**,
- ajuster son raisonnement en fonction :
  - de nouvelles images,
  - d’échanges successifs (conversation multi-tour),
  - de nouvelles informations fournies par le patient.

---

## Avantages par rapport à un chatbot classique

Cet assistant médical se distingue par sa capacité à :

- analyser des **images médicales réelles** et non uniquement du texte,
- maintenir une **conversation multi-étapes**,
- adapter progressivement ses conclusions,
- s’appuyer sur un moteur RAG garantissant la **fiabilité et la vérifiabilité** des réponses,
- combiner intelligemment **texte + image** pour un raisonnement cohérent et robuste.

---

## Exemple d’Utilisation

### Input du patient
- **Image envoyée** : photo d’une lésion sur l’avant-bras gauche  
- **Texte du patient** :  
  > Bonjour. J’ai remarqué cette tache sur mon bras depuis environ deux mois.  
  > Elle a un peu grossi et change légèrement de couleur.  
  > Elle ne me fait pas mal mais parfois elle gratte un peu.  
  > Pouvez-vous me dire si c’est inquiétant ?

---

### Output du chatbot multimodal  
*(Fusion YOLO11 + RAG + conversation)*

#### Analyse de l’image
- Lésion cutanée détectée avec une **confiance de 92%**
- Caractéristiques observées :
  - bordure irrégulière,
  - pigmentation hétérogène (zones plus foncées),
  - diamètre estimé à environ **7 mm**

#### Preuves médicales (RAG)
Selon plusieurs documents dermatologiques spécialisés :
- les changements de couleur,
- l’augmentation progressive de la taille,
- les démangeaisons

sont des critères nécessitant une **évaluation médicale** (règle **ABCDE**).

#### Diagnostic raisonné *(informatif uniquement)*
Les caractéristiques visuelles suggèrent une anomalie pigmentaire nécessitant une **consultation dermatologique**.  
Bien que ce type de lésion puisse être bénin, la combinaison des facteurs observés justifie une vérification médicale.

---

## Avertissement

⚠️ Ce projet est **strictement informatif et pédagogique**.  
Il ne remplace en aucun cas un avis médical professionnel.

---

## Auteur

**Mourad**  
Projet académique – Intelligence Artificielle Multimodale
