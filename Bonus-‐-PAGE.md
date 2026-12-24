# Fonctionnalités supplémentaires

## 1. Interaction entre la console et l'interface graphique (Threading)

Lors de la création d'un niveau, une console est lancée afin que la professeure puisse renseigner, à l'aide de différents inputs, les informations nécessaires à la création du niveau.

Pour permettre une interaction simultanée entre la console et l'interface graphique (GUI), nous avons utilisé le module **`threading`** de Python.

Celui-ci permet de lancer deux threads indépendants :
- **Thread 1 :** gère l'interface graphique.
- **Thread 2 :** gère le terminal et les inputs de la professeure.

Cette séparation est nécessaire car les deux interfaces utilisent des opérations bloquantes. Grâce à cette organisation, la console et l'interface graphique peuvent communiquer entre elles.

Par exemple, le bouton **« Enregistrer le niveau »** de l'interface graphique permet de déclencher une action liée à la création du niveau depuis la console.

**Réalisé par : Mehdi**

[Lien vers le code créant les workers](https://github.com/MedUseer/Dev2Projet-2026-2027/blob/506a3d6103616973bacb4628c10ab82c73b180f8/src/utils.py#L3)

---

## 2. Création d'un exécutable pour la partie Player

Afin de faciliter l'utilisation du jeu par les élèves, nous avons créé un **exécutable pour la partie Player**.

L'élève n'a donc pas besoin de lancer manuellement le programme depuis un environnement de développement ou un terminal. Il lui suffit de double-cliquer sur l'icône du jeu présente sur son bureau pour lancer directement l'application.

L'objectif est de rendre le jeu facilement accessible et de simplifier son utilisation.

**Pour la réfléxion, l'idée : Mehdi, Robin, Hongkun et Maxime**

**Pour la réalisation (techniques ) : Mehdi**

[Lien vers le code de création de l'exécutable](À compléter)