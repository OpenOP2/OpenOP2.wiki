To get started with making changes to the OpenOP2 mod, first you'll need a git client.

I recommend [SourceTree](https://www.sourcetreeapp.com/). Download that, install Git for Windows sub-package (add it to your PATH), skip the BitBucket integration, enter some base details, and you should be good to go.

You can read the [SourceTree setup guide and documentation here](https://confluence.atlassian.com/get-started-with-sourcetree).

Once you're ready, click the Clone button to start cloning the OpenOP2 repo to your machine.

You'll need the Github repo address, go to the [main repo page](https://github.com/OpenOP2/OpenOP2) and click the green `Code` button to get the URL of your repo.

![clone openop2](https://drogoganor.net/op2/wiki/github.png)

I recommend using SSH but you may need to set up an SSH certificate in your github account first. The URL for SSH is:

```
git@github.com:OpenOP2/OpenOP2.git
```

Enter this into the Clone dialog in SourceTree, specify the branch `develop`, specify the directory you'd like to clone it to, then click OK.

Then you will hopefully see a nice tree of all the commits and branches:

![clone openop2](https://drogoganor.net/op2/wiki/sourcetree.png)

## Making changes

If you want to start making changes, you will want to click `Branch`, and give your branch a name. You will make commits to this branch as you go, and if you make a mistake and want to undo your changes, you can revert to a previous commit by right-clicking a commit in the main window and selecting "Revert to this revision". You can also `Push` this branch to the remote repository (on Github) if you have permissions to do so. If you want to switch to another branch, you can right-click the branch in the Branches list to the left, and select `Checkout <branch>`.

If someone else has made changes to `develop` (or another branch) on Github, you can `Pull` changes from the remote. This will integrate their changes into your local copy. Sometimes there can be conflicts if two people are editing something at the same time, but hopefully this can be avoided with good communication. If you get conflicts you may need to go into the conflicted files manually and sort them out.

Typically, once your changes are good, you will `Push` your branch to Github. Then, open up the [Pull requests tab](https://github.com/OpenOP2/OpenOP2/pulls) in the OpenOP2 repo. If you've just pushed, you will be prompted with a big green button to Create Pull Request, with your branch selected. If so, click it. Otherwise, click "New Pull Request" and select your branch, targeting develop, e.g. `develop` <-- `<your branch>`.

Fill in some details in your pull request, then save it. Post a link to your pull request in the OpenOP2 discord and ask someone to review it. They can suggest changes or just approve it. Once approved, you can merge your branch into `develop` and delete Github's copy of your branch.

Once you're done with your branch, go back in to SourceTree and `Checkout develop` again, and `Pull` again to obtain the newly-merged changes.

You can read the [git documentation](https://git-scm.com/book/en/v2) if you want more details of how pushing, pulling, and merging works.

There is also the [git workflow documentation](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) which describes good practice for working with branches and creating releases.