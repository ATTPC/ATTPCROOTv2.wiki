From Anar Manafov guide. Please refer to the link for a detailed explanation. https://github.com/AnarManafov/GitWorkflow/blob/master/GitWorkflow.markdown#user-content-process-pull-requests

### Request to pull

1. Always rebase to the main dev before requesting to pull.

    ~~~~~~~~~~~~~~~~~~~~~    
    git fetch mainrepo
    git checkout featureXXX
    git rebase mainrepo/dev
    ~~~~~~~~~~~~~~~~~~~~~
    * Resolve conflicts if any.
    * Stage each modified file "git add <file_name>" after conflicts are resolved. 
    * You can also use "git checkout --theirs/--ours <filename>" to help to resolve conflicts. 
    * Use "git rebase --continue" to continue rebasing.

1. Squash all of your commits. Once your code is perfect, clean up its history.

    ~~~~~~~~~~~~~~~~~~~~~    
    git rebase -i mainrepo/dev
    ~~~~~~~~~~~~~~~~~~~~~
    
    **It is very important for the history of the main repository that all of your commits are squashed. In the future nobody is interested to see your "cosmetic changes" commits or commits related to any other minor changes. The best way to introduce a feature is to introduce it as a patch. This is why, do squash all your commits into one, write a good proper comment before requesting to pull your code.**
    
1. Push your changes to your remote repo. You may need to use "push -f" since after the rebase your remote repo can be diverged from the local repo. 

    ~~~~~~~~~~~~~~~~~~~~~    
    git push -f origin
    ~~~~~~~~~~~~~~~~~~~~~

1. Request to pull. Let your release manager know that you want your patch to be merged with the central dev branch. Use a simple email or github to send a pull request.

**Stop working on the featureXXX branch, after you sent a request to pull. Create a new branch for any other feature/ticket/bug.**

### Process pull requests
You can process pull requests automatically if you are using GitLab or GitHub. Both vendors offer users a possbility to use fast forward merging.

GitLab: https://docs.gitlab.com/ee/user/project/merge_requests/fast_forward_merge.html ("Fast-forward merge")

GitHub: https://help.github.com/articles/merging-a-pull-request/ ("Rebase and merge")

1. update

    ~~~~~~~~~~~~~~~~~~~~~
    git fetch origin
    git fetch mainrepo
    ~~~~~~~~~~~~~~~~~~~~~
    
1. Add the developer's repo to your remotes. You need to do it only once per developer, when you for the first time fetch from this developer

    ~~~~~~~~~~~~~~~~~~~~~
    git remote add dev_name developerrepo_url
    git fetch dev_name
    ~~~~~~~~~~~~~~~~~~~~~
    
1. Now merge the changes the developer has provided

    ~~~~~~~~~~~~~~~~~~~~~
    git checkout -f dev
    git rebase mainrepo/dev
    git merge --ff-only dev_name/featureXXX
    ~~~~~~~~~~~~~~~~~~~~~
   If there are conflicts or git says, that it can't use fast forward, than reject the request and ask developer to rebase from the main dev branchy again, fix conflicts if needed and send a new pull request.
   
1. If no conflicts are found, push this commit to the main dev branch:

    ~~~~~~~~~~~~~~~~~~~~~
    git push mainrepo dev:dev
    ~~~~~~~~~~~~~~~~~~~~~