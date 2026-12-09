<!--
DOCUMENT INFORMATION
Document Name: SPECIFICATIONS_FR.md
Author: Bruno Delnoz
Email: bruno.delnoz.chatgpt@pm.me
Version: v1.0.0
Date / Time: 2026-11-12 21:08
Project: smplayer_move
Short description: Traduction française de la tâche initiale
-->

# smplayer_move — Spécification de tâche initiale

## Objectif
Implémenter une action réutilisable **copier la vidéo actuelle** pilotée par raccourci dans SMPlayer sous Kali XFCE.

## Périmètre
Première version v1.0.0 : copie locale, destination configurable, raccourci XFCE, retour utilisateur, documentation et tests. Fonctionnement en lecture et en pause.

## Comportement existant vérifié
Seule la sortie d'initialisation du dépôt est fournie. Le précédent prototype inline analysait les arguments des processus enfants MPV/MPlayer, mais n'a pas été validé sur la machine de l'utilisateur : ce n'est pas une base fiable vérifiée.

## Exigences fonctionnelles
1. Identifier la vidéo actuellement chargée, et non la sélection de playlist ou le dernier processus contenant un argument vidéo.
2. Résoudre correctement les chemins `file://` locaux ; rejeter HTTP, HTTPS et les autres sources distantes.
3. Exiger une source locale régulière, existante et lisible.
4. `--dest_dir PATH` fixe la destination ; valeur persistante par défaut possible `~/Videos/TRI`.
5. `--simulate` indique source, destination, méthode de sélection et conflits, sans copier.
6. `--exec` copie la source courante, y compris pendant la pause.
7. Copier vers un fichier temporaire dans la cible puis publier atomiquement sans écraser ; conserver les métadonnées si possible ; nettoyer après erreur.
8. Signaler succès/échec via notification si disponible, avec code retour CLI systématique.
9. Refuser les instances candidates multiples si aucune sélection fiable de la fenêtre active n'est possible.
10. Fournir `--help`, `--changelog`, `--prerequis` et éventuellement un diagnostic ; sans argument afficher l'aide.
11. Fournir un installateur de raccourci XFCE vérifiant les conflits préexistants ; défaut `Ctrl+Shift+C`.
12. Aucun privilège root ni opération Git.

## Exigences non fonctionnelles
Python standard si possible, commentaires lisibles, en-têtes versionnés, changelogs internes append-only, installation idempotente, noms avec espaces et Unicode, absence de perte de données et erreurs prévisibles.

## Entrées
Session active SMPlayer, chemin vidéo obtenu par interface fiablement vérifiée, dossier cible optionnel et commande utilisateur.

## Sorties
Copie à destination unique, notification, résultat CLI, diagnostics et logs locaux éventuels.

## Fichiers et dossiers concernés
Nouveaux : `smplayer_move.py`, `install_shortcut.sh`, `tests/test_smplayer_move.py`, `README.md`, `INSTALL.md`, `WHY.md`, `CHANGELOG.md`. Quatre spécifications à la phase préalable. Préserver `.gitignore` existant.

## Interfaces et commandes
- `python3 smplayer_move.py --prerequis`
- `python3 smplayer_move.py --simulate --dest_dir "$HOME/Videos/TRI"`
- `python3 smplayer_move.py --exec --dest_dir "$HOME/Videos/TRI"`
- `python3 smplayer_move.py --changelog`
- `./install_shortcut.sh --simulate` / `--install` / `--prerequis` / `--changelog`

## Contraintes et sécurité
Aucune suppression, aucun écrasement, aucun remplacement silencieux de raccourci, aucune écriture Git ou distante, aucune modification des fichiers de gouvernance protégés. En l'absence de moyen fiable de connaître le média actif, refuser et signaler plutôt que deviner.

## Validation et critères d'acceptation
1. Installation sur Kali XFCE sans modifier inutilement les paquets système.
2. Copie correcte pendant lecture et pause.
3. Doublon de nom sans écrasement.
4. Erreur explicite, source conservée.
5. Changement de playlist sans copie d'une vidéo périmée ou suivante.
6. Tests CLI réussis et test manuel du raccourci XFCE sur la machine utilisateur.
7. Sans argument, aide structurée affichée.

## Hors périmètre
Déplacement/suppression, miniatures UI, édition vidéo, nettoyage de playlist, upload cloud, commit/push Git.

## Validation préalable à l'implémentation
Workflow SOLO SCRIPTING : spécifications proposées, non encore approuvées. Aucune implémentation ni installation n'est présentée comme terminée. Le `GO` de l'utilisateur autorise l'implémentation.

## Historique
### v1.0.0 — 2026-11-12 21:08
- AJOUT : spécification initiale de l'automatisation de copie de la vidéo active.
