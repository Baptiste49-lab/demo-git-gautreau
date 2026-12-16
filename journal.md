# Journal TP 05 - Git distant avec GitHub

## Etape 3 - pari (10:37)
- Prediction : je lirai `[origin/main]` entre crochets : le nom est `origin/main`, la branche `main` du remote `origin`, vue par mon poste (le souvenir local de GitHub).
- Ecart : aucun, `git branch -vv` affiche `[origin/main]`.
```text
$ git remote -v
origin	https://github.com/Baptiste49-lab/demo-git-gautreau.git (fetch)
origin	https://github.com/Baptiste49-lab/demo-git-gautreau.git (push)

$ git branch -vv
* main a90ed49 [origin/main] init: journal du TP 5
```

## Etape 4 - second protocole
- Clone en HTTPS (`origin`), second remote en SSH (`ssh-origin`) : `git remote -v` affiche 4 lignes, 2 remotes. HTTPS demande un jeton (gestionnaire d'identifiants), SSH demande une cle ajoutee au compte.

## Etape 7 - pari (10:38)
- Prediction avant `git pull` : **avance rapide**, car je n'ai aucun commit local que GitHub n'a pas ; seul GitHub a avance.
- Ecart : aucun (voir la sortie ci-dessous).
```text
$ git pull
git : From https://github.com/Baptiste49-lab/demo-git-gautreau
Au caractère Ligne:5 : 7
+ $p = (git pull 2>&1) | Out-String; $p
+       ~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (From https://gi...mo-git-gautreau:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
   7bdafaa..e41bec5  main       -> origin/main
Updating 7bdafaa..e41bec5
Fast-forward
 README.md | 3 ++-
 1 file changed, 2 insertions(+), 1 deletion(-)
```

## Etape 8 - pari (10:38)
- Prediction : apres `git fetch`, le nouveau commit sera sur `origin/main` (et `HEAD -> main` restera en retard) ; il ne sera pas encore sur ma branche locale `main`.
- Ecart : aucun, le graphe ci-dessous le confirme.
```text
$ git log --oneline --all --graph
* 8c7887f (origin/main, origin/HEAD) docs: deuxieme modification du README en ligne
* e41bec5 (HEAD -> main) docs: modifie le README en ligne
* 7bdafaa docs: ajoute le README
* a90ed49 init: journal du TP 5
```

