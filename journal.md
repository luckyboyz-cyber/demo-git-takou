# Journal de bord — TP 05 (Git distant avec GitHub)

## Socle

3. Prédiction : `git branch -vv` va afficher `[origin/main]` entre crochets, qui désigne la branche distante de suivi sur `origin` liée à `main`.

Sortie de `git remote -v` (étape 3) :

```text
origin	https://github.com/luckyboyz-cyber/demo-git-takou.git (fetch)
origin	https://github.com/luckyboyz-cyber/demo-git-takou.git (push)
```

Sortie de `git branch -vv` (étape 3) :

```text
* main e2340cb [origin/main] Ajoute fichier.txt initial
```

Sortie de `git remote -v` après ajout de `ssh-origin` (étape 4, 4 lignes) :

```text
origin	https://github.com/luckyboyz-cyber/demo-git-takou.git (fetch)
origin	https://github.com/luckyboyz-cyber/demo-git-takou.git (push)
ssh-origin	git@github.com:luckyboyz-cyber/demo-git-takou.git (fetch)
ssh-origin	git@github.com:luckyboyz-cyber/demo-git-takou.git (push)
```

7. Prédiction (18/12/2026 à 11h33) : avance rapide (*fast-forward*), car aucun commit local n'a été créé sur `main` depuis le dernier `git push`.

Sortie de `git pull` :

```text
From https://github.com/luckyboyz-cyber/demo-git-takou
   ace1e1f..7ce0b49  main       -> origin/main
Updating ace1e1f..7ce0b49
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)
```

8. Prédiction : après un `git fetch` seul, le nouveau commit sera sur `origin/main` et pas encore sur la branche locale `main`.

Sortie de `git log --oneline --all --graph` après `git fetch` (`017e5a1` est sur `origin/main`, `main` est resté sur `7ce0b49`) :

```text
* 017e5a1 Modifie README.md en ligne (étape 8)
* 7ce0b49 Add first online modification note in READMEModifie README.md en ligne (étape 6)
* ace1e1f Ajoute le README
* e2340cb Ajoute fichier.txt initial
```

## Approfondissement

11. Message de rejet de `git push` après `git commit --amend` sur A :

```text
To https://github.com/luckyboyz-cyber/demo-git-takou.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/luckyboyz-cyber/demo-git-takou.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

13. Prédiction (18/12/2026 à 11h35) : `git push --force-with-lease` va **refuser**, car `origin/main` sur le poste A pointe encore sur `X` alors que GitHub a reçu `B1`.

Réponse verbatim de Git :

```text
To https://github.com/luckyboyz-cyber/demo-git-takou.git
 ! [rejected]        main -> main (stale info)
error: failed to push some refs to 'https://github.com/luckyboyz-cyber/demo-git-takou.git'
```

14. Sortie de `git log --oneline --graph --all` après `git fetch` sur A :

```text
* 7463661 (origin/main, origin/HEAD) Ajoute IDEES.md
* 1c93390 modif readme
| * 3855898 (HEAD -> main) Complète le README avec les notes du poste A
|/  
* 017e5a1 Modifie README.md en ligne (étape 8)
* 7ce0b49 Add first online modification note in READMEModifie README.md en ligne (étape 6)
* ace1e1f Ajoute le README
* e2340cb Ajoute fichier.txt initial
```

- Sort de `B1` si l'on relançait `git push --force-with-lease` maintenant : `B1` (`7463661`) serait écrasé et supprimé sur GitHub, car `origin/main` local vient d'être mis à jour sur `7463661`.

15. Sortie de `git rebase origin/main` et de `git push` :

```text
warning: skipped previously applied commit 3855898
hint: use --reapply-cherry-picks to include skipped commits
hint: Disable this message with "git config set advice.skippedCherryPicks false"
Successfully rebased and updated refs/heads/main.
```

```text
Everything up-to-date
```

- Il fallait faire le `git commit --amend` à l'étape 10 **avant** de lancer `git push`.

18. Liens vérifiés sur GitHub (Issue fermée automatiquement par `Closes #1`) :
- URL de l'Issue `#1` : https://github.com/luckyboyz-cyber/demo-git-takou/issues/1
- URL du commit : https://github.com/luckyboyz-cyber/demo-git-takou/commit/3f88e860e03144a49d4ef8ba27c6f741a7811b0a

## Pour aller plus loin (optionnel)

- Si un collègue clone le dépôt : il voit `X` (`1c93390`) et `B1` (`7463661`), mais **pas** `X'` (`3855898`), car `X'` n'a jamais été publié sur GitHub.
- Sortie de `git push --dry-run` avant la publication du commit `3f88e86` :

```text
To https://github.com/luckyboyz-cyber/demo-git-takou.git
   7463661..3f88e86  main -> main
```
