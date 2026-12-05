# Linux-Master-quiz

from pathlib import Path

content = """# Linux Master Quiz — Vanschoor

**Propriétaire :** Vanschoor  
**Version :** 1.0  
**Année :** 2026  
**Langue :** français  
**Format :** application web autonome (HTML)

## Présentation

Linux Master Quiz est un outil personnel de révision des commandes et des notions essentielles du terminal Linux. Il est conçu pour apprendre et s'entraîner progressivement, sans objectif de certification professionnelle d'administration système.

Le quiz fonctionne directement dans un navigateur web. Il ne nécessite pas d'installation ni de serveur.

## Fonctionnalités

- **Apprendre :** consulter les thèmes et les fiches de cours.
- **S'entraîner :** répondre à des questions à choix multiples et à des questions avec saisie de réponse.
- **Mémoriser :** retrouver les questions à revoir et les éléments favoris.
- **Missions :** s'exercer avec des petits scénarios pratiques.
- **Niveaux :** choisir entre plusieurs niveaux de difficulté.
- **Progression :** suivre les points et les réussites.
- **Révision :** utiliser l'aide-mémoire des commandes et sa recherche.
- **Temps :** utiliser les options de chronométrage disponibles.

Le quiz couvre 12 grands thèmes de révision du terminal Linux.

## Démarrage

1. Télécharge le fichier `linux_master_quiz_vanschoor_protege.html`.
2. Enregistre-le sur ton ordinateur.
3. Ouvre le fichier avec un navigateur récent (Firefox, Chrome, Edge ou équivalent).
4. Choisis un thème ou commence une séance d'entraînement.

Aucune installation n'est nécessaire. Une connexion Internet n'est normalement pas requise pour utiliser le fichier.

## Sauvegarde de la progression

La progression est enregistrée dans le stockage local (*localStorage*) du navigateur utilisé.

À savoir :
- les données restent liées au navigateur et au profil utilisateur de l'ordinateur ;
- elles ne sont pas automatiquement synchronisées entre plusieurs appareils ou navigateurs ;
- effacer les données du site ou le stockage du navigateur peut supprimer la progression.

## Important : environnement d'entraînement

Ce quiz est un outil pédagogique. **Il n'exécute aucune commande Linux sur ton ordinateur.** Les exercices servent à vérifier tes connaissances et à t'aider à mémoriser les commandes.

Pour pratiquer réellement, utilise un terminal Linux, une machine virtuelle ou un environnement de test adapté. Vérifie toujours une commande avant de l'exécuter, en particulier si elle peut supprimer ou modifier des fichiers.

## Propriété et conditions d'utilisation

Copyright © 2026 Vanschoor. Tous droits réservés.

Ce projet est identifié comme propriété de **Vanschoor**. Sans autorisation écrite préalable du propriétaire, il est demandé de ne pas :
- redistribuer ou republier le fichier ;
- vendre ou commercialiser le quiz ;
- modifier puis diffuser une version dérivée ;
- retirer les mentions de propriété ou de copyright.

L'utilisation personnelle du fichier pour réviser Linux est autorisée. Pour toute autre utilisation ou demande d'autorisation, contacter le propriétaire.

**Note technique :** les mentions de propriété identifient l'auteur et expriment les conditions d'utilisation souhaitées. Un fichier HTML exécuté localement peut être copié ou modifié par une personne ayant accès à son contenu ; ces mentions ne constituent donc pas un verrou technique ou une protection anticopie garantie.

## Fichiers

- `linux_master_quiz_vanschoor_protege.html` — application de révision Linux.
- `README.md` — ce document de présentation et d'utilisation.

---

*Créé pour la révision personnelle du terminal Linux.*  
*Propriété : Vanschoor — © 2026, tous droits réservés.*
"""

path = Path("/mnt/data/README_Linux_Master_Quiz_Vanschoor.md")
path.write_text(content, encoding="utf-8")
print(f"README créé : {path}")
