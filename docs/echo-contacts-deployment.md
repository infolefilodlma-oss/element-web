# Écho PC — déploiement Contacts

## Référence

- Element Web: `1.12.33`
- Dépôt: `infolefilodlma-oss/element-web`
- Branche: `echo-contacts`
- Commit déployé: `4e9b2ca9810207f48a81bff4d72f50cf27935697`
- Intégration: `apps/web/src/components/views/spaces/SpacePanel.tsx`
- Workflow: `.github/workflows/echo-contacts-build.yml`
- Run GitHub Actions: `47513988565` (`success`)
- Artefact: `echo-element-web-4e9b2ca9810207f48a81bff4d72f50cf27935697.tar.gz`

## Preuve de fabrication

Le workflow validé a utilisé Node.js `22.18.0`, pnpm `12.11.2`,
`pnpm install --frozen-lockfile`, puis les contrôles Nx de typage et de
construction. Aucune nouvelle compilation n'a été exécutée pour ce déploiement.

SHA-256 de l'artefact:

`c5c9f8380feade4e673df0a99e3246f46451cf1fac332f83318570aca1883ea2`

## Déploiement

- Destination: `/var/www/element`
- Bundle servi: `27168eb8b9706f545dfa`
- Version servie: `v1.12.33`
- Sauvegarde de rollback: `/var/www/element-before-contacts-20261205`
- Archive de sauvegarde: `/home/philippea/echo-pc-build/rollback/element-before-c310fe2bb7.tar.gz`
- SHA-256 de l'archive: `515bfe61fa23457f77580fea7e81caf3ddbda2c3243f7d096f8891901ee064de`

Le déploiement a conservé la configuration et les personnalisations Écho
présentes (`config.json`, logo, accueil, traductions, PWA et styles). L'index
servi a été basé sur l'existant Écho, avec uniquement les références vers le
nouveau bundle mises à jour.

## Preuves post-déploiement

- `https://echo.le-fil.net/`: HTTP `200`
- `https://echo.le-fil.net/config.json`: JSON valide
- Nouveau `bundle.js`: HTTP `200`
- `custom-logo.css`: HTTP `200`
- `welcome-customization.js`: HTTP `200`
- L'index public référence `bundles/27168eb8b9706f545dfa/`
- Permissions du service: propriétaire `element`, groupe `www-data`

## Statut par critère

| Critère | Statut | Preuve |
| --- | --- | --- |
| Contacts dans le composant natif | PASS technique | Source et build GitHub validé |
| Dialogue natif de recherche | PASS technique | `Action.CreateChat` vers le circuit Element |
| Bundle compilé déployé | PASS | Hash et réponse HTTP vérifiés |
| Espaces et salons privés | PASS de conservation | Aucun changement serveur/configuration Matrix |
| Logo, accueil, Poppins, pied de page | PASS technique | Personnalisations conservées et empreintes comparées |
| Recette visuelle authentifiée | NON EXÉCUTÉE | Validation visuelle manuelle encore requise |

La preuve technique est complète pour le déploiement statique. La recette
visuelle et les clics utilisateur doivent être authentifiés séparément; aucun
résultat visuel n'est déclaré ici sans observation directe.
