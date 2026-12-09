<!--
DOCUMENT INFORMATION
Document Name: SPECIFICATIONS_GLOBAL_FR.md
Author: Bruno Delnoz
Email: bruno.delnoz.chatgpt@pm.me
Version: v1.0.0
Date / Time: 2026-11-12 21:08
Project: smplayer_move
Short description: Traduction française de la base globale
-->

# smplayer_move — Spécification globale

## Objectif
Fournir sous Kali Linux XFCE et SMPlayer un outil sûr de tri vidéo piloté au clavier. Copier le fichier actuellement chargé par SMPlayer vers un dossier cible configurable, y compris pendant une pause.

## Périmètre global
Application CLI locale versionnée, installateur facultatif de raccourci global XFCE, suite de tests et documentation de dépôt. Opérations uniquement sur des fichiers multimédias locaux ordinaires.

## Comportement stable vérifié du dépôt
L'utilisateur a fourni une sortie indiquant un dépôt Git local situé dans `/mnt/data2_78g/Security/scripts/Projects_multimedia/smplayer_move`, sur `main`, avec le distant public `https://github.com/bdelnoz/smplayer_move`. Il a supprimé le `README.md` généré automatiquement. Ces faits proviennent de la sortie du terminal, pas d'un accès direct au dépôt. Aucun code applicatif existant n'a été vérifié.

## Architecture du dépôt
- `smplayer_move.py` : point d'entrée CLI et copie.
- `install_shortcut.sh` : installation/suppression facultative du raccourci XFCE.
- `tests/test_smplayer_move.py` : tests unitaires de résolution et de copie.
- Documentation racine : `README.md`, `CHANGELOG.md`, `INSTALL.md`, `WHY.md` et quatre spécifications.
- `.gitignore` : préserver le fichier existant, sans écrasement sans examen.

## Exigences fonctionnelles globales
1. Identifier le fichier local exactement chargé dans SMPlayer, et non un autre élément de la playlist.
2. Fonctionner pareillement en lecture et en pause.
3. Copier sans interrompre la lecture ni modifier la source.
4. Ne jamais écraser une destination existante : suffixe unique ou création exclusive atomique.
5. Distinguer lecteur absent, instances ambiguës, source introuvable, URL réseau et erreur de copie.
6. Permettre un raccourci configurable, `Ctrl+Shift+C` par défaut, en protégeant les raccourcis existants.
7. Prévoir notifications et codes de sortie CLI.
8. Prévoir `--help`, `--changelog`, `--prerequis`, `--simulate`, `--exec` et `--dest_dir` lorsque pertinents.

## Exigences non fonctionnelles globales
- Bibliothèque standard Python 3 pour les copies ; pas de privilèges root.
- Linux uniquement, cible Kali Rolling XFCE.
- Chemins contenant espaces, Unicode et métacaractères shell.
- Ne pas présenter les heuristiques de ligne de commande des processus comme identification garantie.
- Utiliser une interface fiable du moteur actif de SMPlayer si accessible ; valider sur Kali/SMPlayer avant sortie.
- Avertir si la source risque de changer pendant la copie.
- Ne pas exposer de secrets ni de chemins privés complets dans des fichiers publics.

## Entrées globales
Session SMPlayer, média local actif, dossier cible, configuration CLI et environnement éventuels.

## Sorties globales
Fichier séparé au contenu conservé, métadonnées si possible, notification, code retour explicite, logs locaux facultatifs.

## Fichiers et dossiers globaux
Indépendance du répertoire d'installation. Par défaut `~/Videos/TRI`, configurable. Installation uniquement dans des emplacements utilisateur tels que `~/.local/bin` si demandée.

## Interfaces et commandes globales
`smplayer_move.py --help`, `--prerequis`, `--simulate --dest_dir PATH`, `--exec --dest_dir PATH`, `--changelog`. L'installateur de raccourci permet installer/vérifier/désinstaller sans écraser silencieusement une affectation existante.

## Contraintes globales et sécurité
- Ne jamais supprimer ni déplacer l'original en v1.
- Ne jamais écraser un autre fichier de destination.
- Ne pas changer les branches ni pousser sur GitHub.
- Ne pas modifier AGENTS.md, CLAUDE.md, leurs liens ou `.gitignore` existant.
- Aucun secret ni transfert externe.
- En cas d'instances multiples, refuser l'ambiguïté plutôt que choisir le PID le plus élevé.

## Validation globale et critères d'acceptation
- La vidéo SMPlayer est copiable en lecture et en pause.
- La pause conserve l'identification du même média.
- Les destinations homonymes restent intactes.
- URL, fichiers absents, instances ambiguës et erreurs de permissions échouent sans danger.
- Lecture non interrompue.
- Tests sur Unicode, espaces et caractères spéciaux.
- Raccourcis préexistants préservés jusqu'à approbation explicite.

## Frontière avec la spécification de tâche
Les détails comportementaux, options de version et mécanismes d'implémentation figurent dans `SPECIFICATIONS.md`. Cette base globale ne change que par modification versionnée.

## Hors périmètre
Suppression, renommage, déplacement, transcodage, étiquetage, synchronisation cloud, téléchargement distant et opérations Git.

## Historique
### v1.0.0 — 2026-11-12 21:08
- AJOUT : spécification globale initiale du dépôt de tri vidéo SMPlayer.
