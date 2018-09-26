## Récuperer le dossier Git
- copier le lien du dossier
- ouvrir git bash où vous voulez le dossier
- git clone LIEN_DU_DOSSIER

## Faire sa branche
- ouvrir git bash dans le projet
- git branche NOMBRANCHE
- git checkout NOMBRANCHE

## Faire un commit et merge
- ouvrir git bash dans le projet
- S'ASSURER QUE VOUS ETES SUR VOTRE BRANCHE
- git add --a
- git commit -m "Description de ce que vous avez fait pas genre 'branche de gab' "
- git push origin NOMBRANCHE (merge dans votre propre branche)

## Merge avec la branche master
- Aller sur le site
- faire un pull request
- s'assurer que le pull peut se faire

## Merge du master sur sa branche (Updater sa branche avec les masters)
- ouvrir bash
- s'assurer d'etre sur sa branche
- git merge origin master

## Git à l'École !!!!! (Kelly)
- export https_proxy=10.1.0.5:8080