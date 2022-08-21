## 2022

## 08

- Naming Convention
  - https://codingsight.com/git-branching-naming-convention-best-practices/
- NoJekyl
  
```
It is now possible to completely bypass Jekyll processing on [GitHub Pages](http://pages.github.com/) by creating a file named .nojekyll in the root of your pages repo and pushing it to GitHub. This should only be necessary if your site uses files or directories that start with underscores since Jekyll considers these to be special resources and does not copy them to the final site.
```

## 07

- Git Branch Rename from "docs" to "docs-bak2022"
- https://stackoverflow.com/questions/4753888/renaming-branches-remotely-in-git
- You just have to create a new local branch with the desired name, push it to your remote, and then delete the old remote branch:
```
$ git branch new-branch-name origin/old-branch-name
$ git push origin --set-upstream new-branch-name
$ git push origin :old-branch-name
```

Then, to see the old branch name, each client of the repository would have to do:

```
$ git fetch origin
$ git remote prune origin
```