---
name: documentary
description: Produire un Short YouTube/TikTok/Reels de type « mini-documentaire » (histoire d'entreprise, fait insolite, « comment le géant s'est fait dépasser ») : choix du sujet, recherche et vérification des faits, script de voix off, liste des plans avec prompts d'images, montage et publication. À utiliser pour « short documentaire », « histoire d'entreprise en vidéo », « fait insolite », « script de short », « liste des plans », « storyboard de short ».
argument-hint: "[sujet] [durée en secondes]"
metadata:
  version: "1.0.0"
---

# Documentary — mini-documentaires verticaux

Chaîne de production d'un Short narratif (voix off + illustrations animées + sous-titres dynamiques), sur le modèle « un géant, une erreur, une chute » ou « un fait que personne ne connaît ».

Exemple complet : `examples/kongo-gumi-plans.md` (Short de ~2 min, 56 plans).

## Règles de fond (non négociables)

1. **Vérifier deux fois.** Chaque chiffre, date et nom du script doit venir d'au moins deux sources, dont une non-wiki quand c'est possible. Voir `references/fact-check.md`.
2. **Ce qui n'est pas confirmé ne va pas dans le script.** Soit on le retire, soit on le formule avec prudence (« selon la tradition », « d'après… »). Ne jamais arrondir ni « corriger » un chiffre de mémoire.
3. **Signaler les désaccords entre sources** à l'utilisateur, avec un niveau de confiance par fait.
4. **Dire ce qu'on n'a pas pu consulter.** Si une page est bloquée (réseau, paywall), le dire et ne pas combler avec des suppositions.
5. **Dépenser des crédits seulement avec accord** : génération d'images, de vidéos et de voix passent par des services payants (Higgsfield, ElevenLabs, vidIQ). Annoncer le coût estimé avant de lancer.

## Workflow

### 1. Sujet
Chercher un fait **visuel, absurde ou contre-intuitif**, avec un arc narratif (cause → erreur → conséquence). Tester l'idée : existe-t-il des vidéos « outliers » sur le sujet ? (vidIQ : `outliers`, `keyword_research`.) Proposer 3 candidats avec leurs points faibles, recommander un seul, laisser l'utilisateur choisir.

### 2. Recherche
Faits-clés, chronologie, chiffres, contestations. Appliquer `references/fact-check.md`. Produire un tableau « fait / source / confiance ».

### 3. Script
- **Durée cible :** 90 à 180 s. À 150 mots/min : 225 à 450 mots.
- **Structure :**
  1. Hook (0-5 s) : le fait le plus choquant, en une phrase, suivi de la question du récit.
  2. Contexte (5-30 s).
  3. Retournement.
  4. Cause de l'erreur.
  5. CTA abonnement vers la moitié (1 phrase).
  6. Conséquence.
  7. Verdict en une ligne.
  8. Question finale en commentaire (spécifique, pas « et toi ? »).
- **Écriture :** une idée par phrase, phrases courtes, pas de jargon, une phrase = un ou deux plans.
- **Titre :** forme `Sujet (explication entre parenthèses)`. Éviter les affirmations fausses (« a disparu » si c'est racheté).

### 4. Liste des plans
Un tableau avec les colonnes : `# | Temps | Durée | Voix off | Prompt visuel | Mouvement | Son`.
- **Cadence :** 1,5 à 3 s par plan. Nombre de plans ≈ durée ÷ 2,2.
- **Prompts d'image en anglais**, sans texte lisible dans l'image, avec le style global ajouté à la fin (voir `references/style.md`).
- Prévoir : un hook visuel fort, des plans noir et blanc pour les moments dramatiques, un plan avec le personnage récurrent pour chaque CTA.
- Sujets sensibles (guerre, mort, religion) : rester sobre, sans violence visible.
- Ne pas représenter de vraies personnes identifiables ni imiter de vrais logos.

### 5. Voix off
- Voix humaine de préférence. Sinon ElevenLabs : choisir la voix parmi la liste du compte, jamais de mémoire, et dire laquelle.
- Recaler les durées des plans sur la voix finale.

### 6. Visuels
- Une image de référence pour le style et une pour le personnage récurrent, réutilisées partout.
- Générer d'abord 3 à 5 plans de test, valider le style, puis le reste en lot.
- Image-vers-vidéo seulement pour 5 à 6 plans clés. Le reste : zoom/pan lents au montage.

### 7. Montage
- 9:16, 1080×1920, 30 fps.
- Coupes franches, `whoosh` à chaque coupe, musique très basse, camera shake sur les moments tendus.
- Sous-titres mot par mot, jaune vif et blanc, contour noir, centre-bas.

### 8. Publication
- Titre avec parenthèse, 3 à 5 hashtags, question en fin de vidéo.
- Épingler un commentaire avec les sources (confiance et transparence).

## Risques à rappeler à l'utilisateur
- **Contenu produit en série :** YouTube peut démonétiser les chaînes de contenus répétitifs ou « inauthentiques » (politique 2025). Apporter recherche, angle personnel et variété d'un épisode à l'autre.
- **Limite de durée des Shorts :** vérifier la limite actuelle (3 min en 2024-2025) avant de viser plus long.
- **Droits :** musiques et sons libres de droits ; ne pas copier le personnage ou le style exact d'une autre chaîne.
- **Aucune garantie de performance.** Un seul exemple qui marche ne prouve pas que la formule marche.

## Livrables
1. Tableau des faits avec niveaux de confiance.
2. Script final (avec minutage et nombre de mots).
3. Liste des plans (`examples/` pour le format).
4. Titre, description, hashtags, commentaire épinglé.
