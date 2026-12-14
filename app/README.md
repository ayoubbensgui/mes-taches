# Tableau des tâches QA — application

Petite application web (HTML, CSS, JavaScript, sans framework) pour une équipe de QA :

- **Compte par nom d'utilisateur** : on crée son compte une fois, puis on se connecte toujours avec ce nom ; la session reste ouverte jusqu'à « Se déconnecter ».
- **Tableau** en deux colonnes : **En cours** et **Terminées**. Tout le monde voit toutes les tâches.
- **Tâche** : titre, auteur (le QA connecté), date et heure de début, date et heure de fin. Tout le monde peut changer son statut ; seul l'auteur peut la supprimer.
- **Commentaires** : n'importe quel QA peut commenter n'importe quelle tâche ; chaque commentaire est signé.

Les tests automatisés (Cucumber + Playwright, rapport Allure) sont dans le dossier **`tests/`** du même dépôt. Le pipeline est décrit dans le README à la racine.

## Limites (à connaître)

Il n'y a pas de serveur : comptes, tâches et commentaires sont enregistrés **dans le navigateur** (localStorage). Les QA qui utilisent le même navigateur partagent le tableau ; deux ordinateurs différents ont chacun leur propre tableau. Il n'y a pas de mot de passe. Pour un tableau commun à plusieurs postes, il faudra un back-end (base de données + API).

## Contenu

```
public/                      L'application (index.html, app.js, style.css) — c'est ce qui est déployé
scripts/serveur.mjs          Serveur statique local, sans dépendance```

## Lancer en local

```bash
node scripts/serveur.mjs      # http://127.0.0.1:4173
```