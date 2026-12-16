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

## Approfondissement - etape 11
- Rejet de `git push` apres `--amend` (verbatim) :
```text
git : To https://github.com/Baptiste49-lab/demo-git-gautreau.git
Au caractère Ligne:12 : 9
+ $rej = (git push 2>&1) | Out-String; $rej
+         ~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (To https://gith...it-gautreau.git:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/Baptiste49-lab/demo-git-gautreau.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

## Etape 13 - pari (10:39)
- Prediction avant `git push --force-with-lease` : **refus**. Mon `origin/main` pointe sur X, mais GitHub est sur B1 : le bail ne correspond plus, donc Git ne publie pas X' et B1 est protege.
- Reponse de Git (verbatim) :
```text
git : To https://github.com/Baptiste49-lab/demo-git-gautreau.git
Au caractère Ligne:5 : 5
+ $r=(git push --force-with-lease 2>&1) | Out-String; $r
+     ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (To https://gith...it-gautreau.git:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/Baptiste49-lab/demo-git-gautreau.git'
```

## Etape 14
- Apres le fetch, `origin/main` pointe sur B1. Si je relancais `git push --force-with-lease` maintenant, le bail serait valide (origin/main = GitHub) : X' ecraserait B1 sans que je l'aie integre. B1 disparaitrait de GitHub.
```text
$ git log --oneline --graph --all
* fc674f1 (origin/main, origin/HEAD) feat: ajoute IDEES.md (commit B1)
* 9ea5431 docs: ajoute une ligne au REDME (commit X)
| * e3a29cb (HEAD -> main) docs: ajoute une ligne au README (commit X)
|/  
* 502c9ef docs: journal du socle (etapes 3, 4, 7, 8)
* 8c7887f docs: deuxieme modification du README en ligne
* e41bec5 docs: modifie le README en ligne
* 7bdafaa docs: ajoute le README
* a90ed49 init: journal du TP 5
```

## Etape 15
- Le rebase a ecarte mon commit amende X' (contenu deja present en amont via X) : ma correction de message n'a pas survecu. Elle devait se faire **avant le premier push** (etape 10), ou alors il fallait un nouveau commit.
```text
$ git rebase origin/main
git : warning: skipped previously applied commit e3a29cb
Au caractère Ligne:4 : 6
+ $rb=(git rebase origin/main 2>&1) | Out-String; $rb
+      ~~~~~~~~~~~~~~~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (warning: skippe... commit e3a29cb:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
hint: use --reapply-cherry-picks to include skipped commits
hint: Disable this message with "git config set advice.skippedCherryPicks false"
Rebasing (1/1)
Successfully rebased and updated refs/heads/main.

$ git push
git : To https://github.com/Baptiste49-lab/demo-git-gautreau.git
Au caractère Ligne:5 : 6
+ $ps=(git push 2>&1) | Out-String; $ps
+      ~~~~~~~~~~~~~
    + CategoryInfo          : NotSpecified: (To https://gith...it-gautreau.git:String) [], RemoteException
    + FullyQualifiedErrorId : NativeCommandError
 
   fc674f1..2dccd09  main -> main
```

## Etape 18
- Commit : https://github.com/Baptiste49-lab/demo-git-gautreau/commit/672366f45c300033f9c316f6fd2192a8bf3d5405
- Issue : https://github.com/Baptiste49-lab/demo-git-gautreau/issues/1

