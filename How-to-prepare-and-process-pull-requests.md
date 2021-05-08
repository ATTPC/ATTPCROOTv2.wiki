https://github.com/AnarManafov/GitWorkflow/blob/master/GitWorkflow.markdown#user-content-process-pull-requests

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