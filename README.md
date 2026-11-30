# Test d’arborescence – Élections Canada (DES-6020, équipe 8)

Application Web d’un test d’arborescence (tree testing) pour la nouvelle arborescence de la section « À propos de nous » et de la nouvelle section « Cadre légal ».

Tout tient dans un seul fichier : `index.html`. Il n’y a rien à installer.

## Utiliser le test

1. Ouvrir la page publiée (GitHub Pages) ou le fichier `index.html` dans un navigateur.
2. Choisir le code du participant (Pilote, P1 à P5). L’ordre des tâches suit le protocole.
3. Le participant parcourt l’arborescence et clique sur « C’est ici que je chercherais ».
4. À la fin, cliquer sur « Copier les résultats » et coller le texte dans la grille ou le tableau synthèse.

Résultats : à la fin de chaque tâche, une ligne est envoyée automatiquement au Google Forms de l’équipe (onglet Réponses → Google Sheets). Le bouton « Copier les résultats » reste disponible en secours.

Le code « Pilote » ne garde rien en mémoire et n’envoie rien au formulaire : on peut le refaire autant de fois que nécessaire.

## Modifier le test

Tout se modifie en haut du script, dans la section `CONFIGURATION (équipe)` :

- `TREE` : l’arborescence. Chaque entrée est `["Libellé", [enfants], "Tâche"]`. Le 3e champ indique la tâche dont ce nœud est une bonne réponse (ex. `"T6"`). Les sous-pages d’une bonne réponse sont aussi acceptées : choisir « Contexte opérationnel » sous « Plan ministériel 2026-2027 » réussit la tâche T5. Un code précédé de `~` (ex. `"~T8"`) fait compter le choix de ce nœud lui-même comme une réussite indirecte, sans accepter ses sous-pages pour autant.
- `TASKS` : les scénarios lus aux participants (T1 à T8).
- `ORDERS` : l’ordre des tâches pour chaque participant.
- `FORM` : l’adresse du Google Forms et l’identifiant de chaque champ (entry.…).

Toute modification doit rester identique à la diapo de l’arborescence et au protocole.

L’arbre reprend la diapo de l’arborescence (version du 29 novembre 2026), jusqu’au niveau 6. Les liens de renvoi (pointillés dans la diapo) et les liens externes n’y figurent pas : chaque page n’apparaît qu’à son emplacement principal, comme le veut la recommandation 1.

## Publier avec GitHub Pages

Settings → Pages → Source : « Deploy from a branch » → branche `main`, dossier `/ (root)`.

## Codes de participant utilisables une seule fois

Une fois qu’un code (P1 à P5) a envoyé des résultats, il apparaît comme « déjà fait » et ne peut plus être choisi, sur tous les ordinateurs. Le Pilote reste toujours disponible.

Mise en place (une seule fois, par la personne propriétaire du Google Sheets des réponses) :

1. Dans le Google Sheets lié au formulaire, ajouter un onglet nommé « Codes utilisés ».
2. En A1 de cet onglet, écrire `=UNIQUE('Réponses au formulaire 1'!B2:B)` (adapter le nom de l’onglet et la colonne « Participant » si besoin).
3. Fichier → Partager → Publier sur le Web → choisir l’onglet « Codes utilisés » (et non tout le document) → format « Valeurs séparées par des virgules (.csv) » → Publier.
4. Copier l’adresse obtenue dans `USED_CSV`, en haut du script de `index.html`.

Seule la liste des codes est publique, pas les résultats. Google met parfois quelques minutes à rafraîchir le fichier publié.

Pour refaire une séance (par exemple après une interruption), supprimer les lignes de ce code dans les réponses du formulaire. Si la liste en ligne ne peut pas être lue, le test bloque seulement les codes déjà faits sur cet ordinateur et l’indique sous la liste.
