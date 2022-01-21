# Nomenclatura per a treballar amb GitFlow a aquest repositori

## Branques
La branca principal (main) s'anomenarà "dev-teams".   
La branca develop, en aquest cas, serà "dev-teams-develop".   
Cada branca feature tindrà com a nom "dt-feature/featurename" fent referència a Dev Teams amb el "dt" inicial i substituint "featurename" pel nom de la funcionalitat que estem desenvolupant (sempre tot amb minúscules i amb guions en compte d'espais).   

Sols crearem una branca release just abans d'entregar la tasca. La branca serà "dt-release-1.0" i partirà de la versió més actualitzada de "dev-teams-develop" i es farà el merge amb "dev-teams".   
Si detectem algun error un cop acabem de desenvolupar la tasca, o si hem de fer correccions amb el que ens digui el mentor, crearem una branca anomenada "hotfix/X.X.X" canviant les dos primeres X pel número de release i l'última pel número de hotfix. La rama partirà de dev-teams i es farà merge a dev-teams i dev-teams-develop.
