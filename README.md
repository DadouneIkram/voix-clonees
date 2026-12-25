# Détection de voix clonées par IA

Projet pour le cours de réseaux de neurones (UVSQ, 2026-2027). Il est encore en cours, je complète ce README au fur et à mesure.

## 1. Problématique

Avec les outils d'IA actuels, on peut copier la voix de quelqu'un à partir d'un petit enregistrement et lui faire dire n'importe quoi. C'est impressionnant, mais ça peut aussi servir à arnaquer des gens au téléphone ou à se faire passer pour quelqu'un d'autre.

J'ai donc voulu entraîner un modèle qui écoute une voix et dit si elle est vraie ou fausse.

Le problème, c'est que de nouvelles IA sortent tout le temps. Un modèle peut être très bon sur les fausses voix qu'il connaît et se tromper sur les autres. C'est ce que je veux vérifier ici :

**est-ce que mon modèle arrive à repérer des fausses voix créées par des IA qu'il n'a jamais entendues ?**

Pour ça, je compare deux modèles : un CNN que j'entraîne de zéro, et wav2vec 2.0, qui est déjà pré-entraîné sur de la parole.
