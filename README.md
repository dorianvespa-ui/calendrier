# 🍽️ On se fait un repas ?

Calendrier partagé pour trouver une date de repas entre Dorian, Romain, Alexis, Léa et Elisa, et choisir où manger.

## Fonctionnement

- **Identification** : en arrivant, chacun clique sur son prénom (mémorisé dans le navigateur, bouton « changer » pour en changer).
- **Disponibilités** : un clic sur un jour = dispo, deuxième clic = peut-être, troisième clic = retirer. Les pastilles de couleur montrent qui est dispo. Plus il y a de monde, plus la case est verte, et le meilleur jour est marqué d'une ★.
- **Meilleurs jours** : le top 5 des dates à venir (un « peut-être » compte pour ½), avec qui est dispo et qui manque.
- **Lieux** : chacun propose un resto (adresse, lien, commentaire) et vote ❤️ pour ceux qui le tentent. Le plus voté passe en tête 🏆.
- Les mises à jour des autres apparaissent en temps réel.

## Technique

- Un seul fichier `index.html` (HTML/CSS/JS, aucune compilation).
- Données dans Supabase (projet « Bistrot du port »), tables `repas_dispos`, `repas_lieux`, `repas_votes`. Les prénoms autorisés sont fixés par des contraintes SQL.
- Pas de mot de passe : toute personne qui a le lien peut modifier. C'est suffisant pour un groupe d'amis.

Pour ajouter quelqu'un, il faut modifier la liste `PEOPLE` dans `index.html`, ajouter sa couleur `--c-Prénom` dans le CSS, et mettre à jour les contraintes `check (personne in (...))` dans Supabase.
