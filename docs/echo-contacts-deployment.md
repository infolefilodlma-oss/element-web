# Écho PC — déploiement Contacts

## Référence

- Element Web: `1.12.33`
- Dépôt: `infolefilodlma-oss/element-web`
- Branche: `echo-contacts`
- Correctif fonctionnel initial: `4e9b2ca9810207f48a81bff4d72f50cf27935697`
- Correctif ergonomique déployé: `375a71341fe557a32058d6edafbd057a6671944f`
- Intégration: `apps/web/src/components/views/spaces/SpacePanel.tsx`
- Workflow: `.github/workflows/echo-contacts-build.yml`
- Run GitHub Actions initial: `47513988565` (`success`)
- Run GitHub Actions ergonomique: `47515991201` (`success`)
- Artefact: `echo-element-web-4e9b2ca9810207f48a81bff4d72f50cf27935697.tar.gz`

## Preuve de fabrication

Le workflow validé a utilisé Node.js `22.18.0`, pnpm `12.11.2`,
`pnpm install --frozen-lockfile`, puis les contrôles Nx de typage et de
construction. Aucune nouvelle compilation n'a été exécutée pour ce déploiement.

SHA-256 de l'artefact initial:

`c5c9f8380feade4e673df0a99e3246f46451cf1fac332f83318570aca1883ea2`

SHA-256 de l'artefact ergonomique:

`659488c46bffd8584fec48340bcac313ba1221b901bcd4bf3b03fb03be441afe`

## Déploiement

- Destination: `/var/www/element`
- Bundle servi: `c8c1434462e489e13e2b`
- Version servie: `v1.12.33`
- Sauvegarde de rollback: `/var/www/element-before-contacts-20261205`
- Sauvegarde ergonomique: `/var/www/element-before-ergonomic-contacts-20261205`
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
- L'index public référence `bundles/c8c1434462e489e13e2b/`
- Permissions du service: propriétaire `element`, groupe `www-data`

## Statut par critère

| Critère | Statut | Preuve |
| --- | --- | --- |
| Contacts dans le composant natif | PASS technique | Source et build GitHub validé |
| Libellé Contacts distinct de Personnes | PASS | `label="Contacts"`, sans modification du filtre Personnes |
| Identification en barre repliée | PASS technique | libellé aria/title et classe visuelle dédiée |
| Activation `Action.CreateChat` | PASS | test React ciblé réussi dans GitHub Actions |
| Dialogue natif de recherche | PASS technique | `Action.CreateChat` vers le circuit Element |
| Bundle compilé déployé | PASS | Hash et réponse HTTP vérifiés |
| Espaces et salons privés | PASS de conservation | Aucun changement serveur/configuration Matrix |
| Logo, accueil, Poppins, pied de page | PASS technique | Personnalisations conservées et empreintes comparées |
| Recette visuelle authentifiée | NON EXÉCUTÉE | Validation visuelle manuelle encore requise |

La preuve technique est complète pour le déploiement statique. La recette
visuelle et les clics utilisateur doivent être authentifiés séparément; aucun
résultat visuel n'est déclaré ici sans observation directe.
