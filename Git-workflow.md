If you want to start contributing on a new feature / issue  in the project, follow this workflow:

- Choose / create the issue you want to work on.
  For example, if you want to work on [setting up eslint and husky](https://github.com/pesto-students/batch-10-tripen/issues/3)

- Pull the latest changes to `master` from `upstream (origin)`.
In this case you should first be on the master branch
```
$ git branch
  master
```

In case you are on another branch:
```
$ git checkout master
```

From there run
```
$ git pull origin master
```

Once master has all the latest changes
```
$ git log
```

checkout to a new branch, where you will work on the issue / feature ( ex: setting up eslint, husky in this case).
```
$ git checkout -b personName/feat-eslint_husky_setup
```

Follow the [branch naming convention](https://github.com/pesto-students/batch-10-tripen/wiki/Branch-naming-convention) for naming your branch.

Once you have made the changes you wanted to make and feel that you are ready to push your changes upstream (to `origin master`),
create a commit:
``` 
git add .
git commit
```
Follow the [commit message guidelines](https://github.com/pesto-students/batch-10-tripen/wiki/Commit-message-guidelines) to create a new commit.

Once you are done with committing your changes, push your branch to upstream:
```
$ git push origin personName/feat-eslint_husky_setup
```
This will create a copy of your local branch in the upstream(origin) github repo.

Now your changes are ready to become a PR.
Create a PR from your upstream branch now! 🎊