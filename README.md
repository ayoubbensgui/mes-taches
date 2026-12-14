# mes-tache

Tableau des tâches pour une équipe de QA, avec ses tests automatisés dans le même dépôt.

```
app/                         L'application (HTML, CSS, JavaScript) — voir app/README.md
tests/                       Les scénarios Cucumber + Playwright, rapport Allure — voir tests/README.md
.github/workflows/app.yml    Pipeline de l'app : tests → déploiement → tests sur le site
.github/workflows/tests.yml  Étapes des tests : appelé par app.yml, chaque nuit, ou à la main
```

Les deux workflows doivent rester directement dans `.github/workflows/` : GitHub ne lit ni ses sous-dossiers, ni ceux de `app/` ou `tests/`.

## Pipeline

À chaque push sur `main`, `app.yml` :

1. **appelle `tests.yml`** sur la nouvelle version de l'app, servie en local ;
2. **déploie** sur GitHub Pages, seulement si tous les scénarios passent (`needs: tests`) ;
3. **appelle à nouveau `tests.yml`** sur le site déployé.

Sur une pull request : seulement l'étape 1. Si l'étape 3 échoue, le site est déjà en ligne : il n'y a pas de retour arrière automatique.

Le rapport Allure des tests d'avant déploiement est publié avec le site, dans `/rapport-allure/`. Les rapports de chaque run sont aussi en artefacts (14 jours) ; en cas d'échec, c'est là qu'il faut les lire.

## Mise en route dans un compte GitHub

Activer GitHub Pages avec la source « GitHub Actions » (Settings › Pages) avant le premier push sur `main`. Aucun secret ni variable à créer.

## Lancer en local

```bash
node app/scripts/serveur.mjs      # l'app sur http://127.0.0.1:4173

cd tests
npm ci
npx playwright install chromium
npm test                          # démarre l'app tout seul et lance tous les scénarios
```
