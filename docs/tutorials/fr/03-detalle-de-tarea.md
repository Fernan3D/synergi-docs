# Tutoriel 3 — Détail de la tâche

**Langue :** [Español](../es/03-detalle-de-tarea.md) · [English](../en/03-detalle-de-tarea.md) · [Português](../pt/03-detalle-de-tarea.md) · Français · [Deutsch](../de/03-detalle-de-tarea.md) · [Italiano](../it/03-detalle-de-tarea.md) · [日本語](../ja/03-detalle-de-tarea.md) · [中文](../zh/03-detalle-de-tarea.md)

**Durée estimée :** 12 minutes  

---

## Ouvrir le détail

- **Un clic** sur une carte : panneau de détail à droite.
- **Second clic** sur la même tâche : agrandit le détail. Sur le tableau, le double-clic fonctionne aussi.
- Depuis **Liste** : un clic ouvre le détail ; un autre l’agrandit.
- Dans l’**agenda du jour** : un clic agrandit la tâche.
- Clic à l’extérieur ou `Esc` ferme la vue agrandie. Clic au centre, sans tâche, ou `Esc` encore ferme le détail latéral.
- En vue agrandie, `←` `→` changent d’étape et `↑` `↓` de tâche.
- Une notification de la cloche ou de Windows ouvre le détail agrandi.

[imagen]

---

## Contenu de base

| Champ | Usage |
|-------|--------|
| Titre | Nom visible sur la carte |
| Description | Texte libre ; mise en forme selon l’éditeur |
| Étape | Colonne Kanban actuelle |
| Assignation | Personne responsable |
| Suiveurs | Personnes qui reçoivent les notifications de cette tâche |
| Priorité | Aucune / basse / moyenne / haute / urgente |
| Discipline | Liste du projet ; vous pouvez en saisir une propre |
| Date de début | Début ; le roadmap l’utilise pour la barre |
| Date limite | Échéance ; le calendrier peint ce jour |
| Heure de livraison | Rappel à cette heure, pas seulement le jour |
| Durée | Bloc de travail dans l’agenda du jour |
| Répéter | Chaque jour, chaque semaine, chaque mois, jours ou dates précises, ou personnalisée |
| Jalon | Planification sur le roadmap |

La date limite ne peut pas précéder la date de début.

[imagen]

---

## Checklist et images

- Ajoutez des éléments de **checklist** et cochez-les une fois faits.
- **Ajouter une image** dans la description ou les pièces jointes selon l’UI du détail.

[imagen]

---

## Outil / logiciel

Champ avec recherche : choisissez des outils du catalogue du projet ou créez-en un pour ce projet (par exemple moteur, DCC, gestionnaire d’assets).

[imagen]

---

## Champs personnalisés

Si le projet a ses propres champs (texte ou nombre), ils apparaissent dans le détail. Ces valeurs entrent dans la recherche, les filtres et le tri de la liste.

[imagen]

---

## Commentaires et fichiers

- Écrivez des **commentaires** dans l’activité de la tâche.
- `@nom` mentionne un membre de l’équipe.
- **Joindre un fichier** copie le fichier dans le stockage du projet (sur un projet partagé il peut se synchroniser ensuite).

[imagen]

---

## Archiver, dupliquer, supprimer

En bas du détail (selon les permissions) :

- **Archiver** — masque du tableau actif ; restaurable.
- **Dupliquer** — copie avec historique propre.
- **Supprimer** — suppression avec confirmation.

Quand vous terminez une tâche qui se répète, la suivante naît avec la date décalée.

[imagen]

---

## Étape suivante

→ [Tutoriel 4 — Équipe et synchronisation](./04-equipo-y-sincronizacion.md)


## Modèles de cartes et importation

1. Dans **Options du projet → Modèles de cartes**, sélectionnez une carte, nommez le modèle et enregistrez-le. Choisissez **Utiliser un modèle** dans la colonne de destination. Les champs sont copiés et les cases sont décochées. Les modèles sont stockés par projet sur cet ordinateur.
2. Dans **Options du projet → Importer des cartes**, choisissez un CSV avec en-têtes ou le JSON d’un tableau Trello. L’administrateur central peut associer les champs et les colonnes, vérifier l’aperçu et ajouter les cartes. Le JSON reprend les listes de contrôle et les étiquettes. Les commentaires, pièces jointes et cartes Trello archivées sont exclus.
