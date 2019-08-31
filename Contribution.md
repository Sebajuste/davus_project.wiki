Pour installer git : https://git-scm.com/downloads
Lancez Git Bash

Avant de télécharger les sources, vous pouvez changer l'endroit où vous souhaitez mettre le projet avec la commande cd(pour change directory ) exemple cd c:/godot/ ( il faut créer le répertoire godot )

Pour téléchargez les sources : `git clone https://github.com/Sebajuste/davus_project.git`
Ce qui donne :

```bash
mkdir -p c:/godot
cd c:/godot
git clone https://github.com/Sebajuste/davus_project.git
```

---

Pour participer au développement, vous devez avant tout créer une branche spécifique lié à la feature que vous souhaitez implémenter
`git checkout -b feature/nom_de_votre_fonctionnalité origin/develop`
_Note : tous les noms doivent être sans accents, et sans espaces !_

N'oubliez pas d'enregistrer régulièrement vos modifications avec `git add *` et` git commit -m "un message sur ce que vous venez de changer/sauvegarder"`

Ensuite, envoyez vos modifications au serveur : `git push origin feature/nom_de_votre_fonctionnalité`

Une fois votre fonctionnalité terminée, créez une Pull Request ici : https://github.com/Sebajuste/davus_project/pulls

***
**Informations sur les branches**

La branche `master` est réservées aux releases _stables_.
La branche de travail commune est `develop`. Et c'est depuis celle-ci que vous devez faire vos checkout, et vos merges.


***

**--- IMPORTANT ---**

Il est préférable de toujours créer de nouveaux dossiers et fichier pour rajouter une fonctionnalité, et de ne pas modifier eux existants !