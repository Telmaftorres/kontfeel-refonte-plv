Espace de présentation des maquettes de refonte Kontfeel
https://kontfeel-refonte-plv.vercel.app/

Déploiement : automatique par Vercel à chaque push sur la branche main du dépôt GitHub (projet statique, aucun build). outils/ est exclu du déploiement (.vercelignore).

Structure :
- index.html : page d'accueil listant les familles et les maquettes.
- voir.html?m=<id> : consultation d'une maquette avec une barre de retour, la maquette étant chargée telle quelle dans un cadre.
- maquettes.js : registre des familles et maquettes, à compléter pour en ajouter.
- p3.html, p4.html : présentoir de comptoir (pages générées par outils/build_p3.py et outils/build_p4.py). p2.html reste en ligne à son adresse mais n'est plus présentée sur l'accueil. seeding-box.html : seeding box (P5), avec ses images dans assets/seeding-box/. touches-a-sentir.html : touches à sentir et mouillettes, avec ses images dans assets/touches-a-sentir/. chevalet-service-a-table.html : chevalet de service à table, avec ses images dans assets/chevalet-sat/. Ces trois pages forment la famille « Nouveaux produits » de l'accueil.
- assets/apercus/ : captures du haut de chaque maquette (Chrome sans interface, 1440 × 900, réduites à 960 px).

Ajouter une maquette : déposer le HTML (et ses images) à la racine, faire sa capture dans assets/apercus/, puis ajouter une entrée dans maquettes.js.

Indexation : en-tête X-Robots-Tag noindex, nofollow (vercel.json) et balise meta robots. Noindex ne protège pas la confidentialité : toute personne ayant le lien peut consulter le site.
