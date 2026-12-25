# Aide — Synergi

**Langue :** [Español](../es/README.md) · [English](../en/README.md) · [Português](../pt/README.md) · Français · [Deutsch](../de/README.md) · [Italiano](../it/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md)

Synergi est un tableau de tâches pour les petites équipes (2–8 personnes). Il convient aux jeux vidéo et à d’autres types de travail, selon le modèle et le domaine du projet. Il fonctionne sur bureau (Windows), avec des données **local-first** et une synchronisation optionnelle entre PC.

[imagen]

---

## Accueil

Depuis **Accueil** vous créez des projets, ouvrez ceux enregistrés ou rejoignez un projet partagé.

La barre de titre affiche le logo Synergi (retour au Hub), les notifications et les boutons de fenêtre. Dans un projet vous voyez aussi l’icône et le nom du projet, les vues, le profil, **Équipe** et **Partager**.

| Action | Effet |
|--------|--------|
| **Nouveau projet** | Nom, branche ou domaine, dossier de données et modèle de flux |
| **Projets enregistrés** | Cartes locales ou projets partagés auxquels vous participez déjà |
| **Archivés** | Projets archivés ; vous pouvez les restaurer |
| **Rejoindre** | Entrer dans un projet partagé ; vous pouvez choisir le dossier de données |

[imagen]

Dans la barre latérale : **Nouveautés**, **Aide**, **Tutoriels** et **Options** (profil, thème, langue, format de date, début de journée, notifications bureau et son).

### Branche ou domaine, et dossier de données

À la création d’un projet vous choisissez la **branche ou le domaine** (jeux vidéo, logiciel, produit, marketing, design, audiovisuel, architecture, recherche, événements ou opérations). Cela oriente les types de documents et le travail habituel.

Vous pouvez aussi choisir où sont stockés pièces jointes, documents et copies. Sinon, Synergi utilise son dossier par défaut.

Sur un projet existant, le panneau Accueil permet de **déplacer les données vers un autre dossier**. Dans **Options du projet** vous pouvez changer l’icône et la **densité** des cartes de ce projet.

---

## Vues du projet

Dans un projet vous changez de vue avec le menu du haut ou le clavier :

| Touche | Vue |
|--------|-----|
| `1` | Tableau (Kanban) |
| `2` | Liste |
| `3` | Roadmap (jalons) |
| `4` | Calendrier |
| `5` | Documentation du projet |

`Ctrl+K` ouvre la palette pour chercher une tâche, changer de vue ou lancer une action. `Ctrl+Z` annule le dernier changement de tâches sur le tableau ; `Ctrl+Shift+Z` ou `Ctrl+Y` le rétablit.

[imagen]

**Tableau :** colonnes selon le modèle du projet ; glissez les cartes ou utilisez **Déplacer vers…**.

**Liste :** tableau avec filtres. **Colonnes** affiche ou masque des champs. Sélection multiple pour changer d’étape, assigner, priorité ou archiver en lot.

**Roadmap :** jalons en couloirs. Les barres utilisent la **date de début** et la **date limite**. Chaque jalon montre l’avancement des tâches liées.

**Calendrier :** place chaque tâche à sa **date limite** (ou à la date de début s’il n’y a pas de limite). Vues **Mois** et **Semaine**. **Aller à aujourd’hui** revient au mois ou à la semaine en cours. **Agenda du jour** ouvre seulement les tâches d’aujourd’hui, sans déplacer le calendrier.

---

## Calendrier

- Clic sur un jour : agenda des 24 heures par tranches de 2 heures. La journée commence à l’heure réglée dans Options (par défaut 6:00).
- Clic sur une tranche : crée une tâche à cette heure.
- Clic sur une tâche de l’agenda : ouvre le détail agrandi. Clic à l’extérieur ou `Esc` revient à l’agenda ; `Esc` encore ferme le jour.
- Glissez une tâche vers un autre jour, une autre heure ou **Sans date**.
- Les tâches sans date apparaissent sous le mois ou la semaine, en liste.
- Une ligne rouge marque l’heure actuelle en vue semaine et dans l’agenda du jour.
- La **durée** peint un bloc dans l’agenda.
- Les répétitions (chaque jour, chaque semaine, chaque mois, jours ou dates précises, ou personnalisée) sont plus pâles que les tâches réelles.

La date limite ne peut pas précéder la date de début.

---

## Tâches

- **Clic** sur une carte ou une ligne : ouvre le détail à droite.
- **Second clic** sur la même tâche : agrandit le détail. Sur le tableau, le double-clic fonctionne aussi.
- Clic au centre, là où il n’y a pas de tâche : ferme le détail latéral. Filtres et tri le laissent ouvert.
- En vue agrandie, `←` `→` changent d’étape et `↑` `↓` de tâche.
- **`C`** : nouvelle tâche dans la première étape.
- **`Esc`** : ferme la vue agrandie, le détail ou l’agenda.

Dans le détail vous pouvez modifier titre, description, étape, assignation, suiveurs, priorité, discipline, dates, durée, répétition, champs personnalisés, checklist, images, documentation jointe, outil/logiciel, sous-tâches, dépendances et commentaires.

La **discipline** est une liste (design, art, code…) et accepte des valeurs propres au projet. Les **jalons** fonctionnent de même.

[imagen]

### Suiveurs, mentions et champs

- **Suivre** une tâche : vous recevez les notifications de son activité.
- Dans les commentaires, `@nom` mentionne un membre de l’équipe.
- L’administrateur peut définir et **modifier des champs personnalisés** (texte ou nombre). Ils servent à la recherche, aux filtres et au tri.

### Sous-tâches et epics

- Une tâche **epic** peut avoir des tâches enfants.
- Une tâche normale peut avoir des **sous-tâches** (`parentTaskId`).
- **×** sur une sous-tâche la **détache** du parent ; la carte reste sur le tableau.

### Dépendances

- **Dépend de** liste les prédécesseurs à résoudre avant de travailler la tâche.
- Les cycles sont interdits. Si vous supprimez un prédécesseur, la dépendance est nettoyée sur les autres.

[imagen]

### Blocage et bugs

- Marquez **bloquée** avec un motif ; retirez-le une fois résolu.
- Type **bug** avec gravité pour le triage.

---

## Filtres et boîte

- Barre latérale de filtres enregistrés et vue **Triage**.
- **+ Filtre** inclut la date : en retard, aujourd’hui, cette semaine ou sans date.
- Dans le résumé du projet, **En retard** liste les tâches échues.
- Option pour **inclure les sous-tâches** dans les résultats.
- La recherche porte sur le titre et les autres champs, y compris les personnalisés.

[imagen]

---

## Équipe et synchronisation

### Projet local

Il n’existe que sur votre PC jusqu’à ce que vous le partagiez en tant qu’**administrateur central**.

### Projet partagé

1. L’administrateur central active le partage et donne le chemin/code.
2. Les autres membres utilisent **Rejoindre** sur Accueil.
3. La synchronisation périodique aligne le tableau et les métadonnées ; les pièces jointes peuvent se télécharger en arrière-plan.

[imagen]

| Rôle | Résumé |
|------|--------|
| **Administrateur central** | Invite, approuve les demandes, permissions, options du projet |
| **Second** | Peut prendre le relais si le central est absent |
| **Membre** | Selon les permissions : créer/modifier seulement le sien ou l’assigné |

Les demandes d’accès s’acceptent ou se refusent dans **Partager**. **Quitter le projet** est dans les propriétés (panneau Accueil et engrenage).

Dans **Options du projet** (engrenage) : partage, champs personnalisés, densité, export/import, archiver ou quitter le projet.

État sur la carte Accueil : synchronisé, en attente, pas de connexion au central, progression des fichiers.

---

## Notifications

La cloche montre assignations, mentions, activité des tâches que vous suivez et échéances. Le compteur de non lus est rouge. Chaque notification peut être supprimée. L’icône de la zone de notification montre un point rouge s’il reste des notifications non lues.

Si la fenêtre n’a pas le focus, Windows peut afficher une notification bureau (icône Synergi). Elle n’arrive que si la tâche vous est assignée ou si vous la suivez. Dans **Options** vous pouvez désactiver ces notifications, choisir les types ou changer le son ; le choix d’un son joue un aperçu.

Un clic sur la notification bureau ouvre le projet et le détail de la tâche, y compris depuis Accueil.

Si vous changez l’heure d’une tâche déjà notifiée, le rappel peut revenir au moment voulu.

[imagen]

---

## Raccourcis clavier (résumé)

| Touche | Action |
|--------|--------|
| `C` | Nouvelle tâche (première étape) |
| `Esc` | Fermer la vue agrandie, le détail ou l’agenda |
| `←` `→` | Vue agrandie : étape précédente ou suivante |
| `↑` `↓` | Vue agrandie : tâche précédente ou suivante |
| `1`–`5` | Changer de vue |
| `Ctrl+K` | Chercher une tâche, une vue ou une action |
| `Ctrl+Z` | Annuler un changement de tâches sur le tableau |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Rétablir |

---

## Tutoriels pas à pas

- [Index des tutoriels](../../tutorials/fr/README.md)
- [Créer votre premier projet](../../tutorials/fr/01-crear-proyecto.md)
- [Tableau et vues](../../tutorials/fr/02-tablero-y-vistas.md)
- [Détail de la tâche](../../tutorials/fr/03-detalle-de-tarea.md)
- [Équipe et synchronisation](../../tutorials/fr/04-equipo-y-sincronizacion.md)
- [Sous-tâches et dépendances](../../tutorials/fr/05-subtareas-y-dependencias.md)

---

## Suggestions et support

Depuis l’app : **Aide → Envoyer une suggestion** (ouvre votre client mail).

Version installée : sur Accueil, en bas du menu latéral (`Synergi x.x.x`).

---

*Documentation utilisateur de Synergi. Mise à jour à chaque version.*


## Modèles de cartes et importation

Dans **Options du projet → Modèles de cartes**, sélectionnez une carte, nommez le modèle et enregistrez-le. Choisissez **Utiliser un modèle** dans la colonne de destination. Les champs sont copiés et les cases sont décochées. Les modèles sont stockés par projet sur cet ordinateur.

Dans **Options du projet → Importer des cartes**, choisissez un CSV avec en-têtes ou le JSON d’un tableau Trello. L’administrateur central peut associer les champs et les colonnes, vérifier l’aperçu et ajouter les cartes. Le JSON reprend les listes de contrôle et les étiquettes. Les commentaires, pièces jointes et cartes Trello archivées sont exclus.
