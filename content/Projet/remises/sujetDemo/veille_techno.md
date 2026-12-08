+++
title = "Veille technologique"
weight = 1
+++

## Objectif de la veille technologique

Maintenir un contenu de cours actuel sur l'architecture des processeurs (avec un focus sur le pipeline, la hiérarchie mémoire et RISC-V) en combinant l'exploration assistée par LLM, la vérification rigoureuse des sources et le suivi de la communauté technique, tout en conservant un contrôle éditorial strict.

## Premiers prompts et réponse avec un LLM

* **Outil, modèle et mode :** Gemini (modèle **Hydrogen**), utilisé pour cartographier les axes d'apprentissage et explorer le fonctionnement interne des processeurs.
* **Démarche de requêtage :** Éviter les demandes vagues de type *« fais-moi un cours sur... »* au profit de requêtes ciblées sur l'anatomie du CPU, les étapes du pipeline, la gestion de la mémoire et l'écosystème RISC-V.
* **Synthèse et discussion :**
  * La réponse initiale structure bien les grands thèmes (composants, exécution, mémoire, familles de CPU), mais reste synthétique sur les cas limites matériels (aléas, cohérence, détails de spécification).
  * Par rapport à mes connaissances préalables, elle aide surtout à organiser la progression pédagogique et à identifier des outils pratiques comme le simulateur Ripes.

## Audit des citations et vérification des sources

Avant d'intégrer une information dans les notes de cours, chaque source est vérifiée pour distinguer une explication pédagogique fidèle d'une simplification ou d'une extrapolation :

* **Simulateur RISC-V (Hackster.io — *Ripes RISC-V Simulator*) :** `https://www.hackster.io/patrick-fitzgerald2/ripes-risc-v-simulator-9c8a51` — Utile pour visualiser le chemin de données (*datapath*), les registres et l'exécution d'instructions ; à croiser avec la documentation du projet ou la spécification RISC-V pour les détails d'ISA.
* **Architecture CPU :** `https://youtu.be/GtVDTp826DE?si=Vw5M_fxJIhLpYhKp`
* **Fonctionnement CPU :** `https://youtu.be/Fs9WVyb2Ols?si=dlzDR-OrXCfXinca`
* **Fonctionnement mémoire (registres) :** `https://youtu.be/N_42ZemuYyk?si=EkR4aBFw45x3H9Pg`
* **Fonctionnement mémoire (cache) :** `https://youtu.be/yi0FhRqDJfo?si=t3Kk1TPi1NxIlXpk` et `https://youtu.be/trbdlM2UO8Y?si=Hc4-8pIlVyyCpUNW`
* **Cœurs et threads CPU :** `https://youtu.be/z80inke28CM?si=uitxdkVaLXlZa0U2`

**Critères d'audit appliqués :** vérifier que les analogies vidéo (ex. rapidité des registres ou du cache) ne laissent pas croire que les caches sont infinis ou que les *threads* doublent toujours la puissance de calcul, et recouper les termes techniques avec des références écrites.

## Comparaison méthodologique

* **LLM vs moteur de recherche classique :** Le LLM accélère la structuration d'un sujet large et reformule des concepts abstraits, mais peut lisser des nuances techniques ; un moteur de recherche permet d'accéder directement aux pages techniques, discussions et documents originaux.
* **LLM vs documentation officielle et dépôts GitHub :** Les documentations officielles, manuels d'architecture et dépôts de simulateurs/noyaux font foi sur les règles exactes (registres, encodage, comportements matériels), là où le LLM fournit surtout une carte mentale et des pistes d'exploration.
* **Comparaison inter-modèles :** Croiser un premier modèle avec un second modèle (ou un mode de recherche approfondie) aide à repérer les angles morts et à tester la stabilité des explications.

## Source pivot
 **Ripes RISC-V Simulator :** Les informations founit par l'IA sur ce site corresponde à mes besoins et en vérifiants le site, toutes les informations que j'ai besoin sont là. Il est aussi possible d'installer le simulateur avec ce dépot git: `https://github.com/mortbopet/Ripes/releases`.

* **Ressource pivot retenue :** La informations sur le **simulateur RISC-V Ripes** (`https://www.hackster.io/patrick-fitzgerald2/ripes-risc-v-simulator-9c8a51`), complétée par les vidéos ciblées sur le CPU, les registres et le cache.
* **Rôle dans la veille :** Sert de point d'ancrage concret pour relier la théorie (étapes d'exécution, registres, hiérarchie mémoire) à une observation visuelle et expérimentale.

## Corpus pour les notes de cours

* **Sources primaires et techniques visées :** Spécifications officielles d'architecture (notamment RISC-V), documentations de simulateurs et notes de cours académiques sur l'architecture des ordinateurs et la mémoire.
* **Justification du choix :** Privilégier des sources stables, vérifiables et techniquement précises pour éviter les approximations des résumés automatiques ou des contenus purement promotionnels.

## Réseaux sociaux, chaînes YouTube et suivi de la communauté

* **Chaînes YouTube de vulgarisation et d'architecture matérielle :** Utilisées pour suivre les explications visuelles sur le CPU, les registres, le cache et le parallélisme (`GtVDTp826DE`, `Fs9WVyb2Ols`, `N_42ZemuYyk`, `yi0FhRqDJfo`, `trbdlM2UO8Y`, `z80inke28CM`).
* **Veille communautaire (hors annonces marketing) :** Forum pour les CPUs globales`https://www.reddit.com/r/computerarchitecture/` - Forum pour les CPUs globales `https://www.reddit.com/r/RISCV/`