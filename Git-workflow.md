We will keep the git work flow very simple. For each one of the issues we will do the following: 
* First, check that you're on the master branch with the following command:
>> git checkout master
* Create a new local branch with a name that refers to a specific issue before starting on that task. This can be done with the following command if you for example work with the volume control issue: 
>> git checkout -b volumeControl
* Do the coding that needs to be done for the task and commit the changes. They will be committed in the local branch for now. Remember to reference the issue in the commit messages. Then all related commits can be viewed under one specific issue in the github web-UI. Use commit messages such as: 
>> git commit -m "fix X, relates to #9" or

>> git commit -m "closes #9" (when the issue is resolved)
* When you're done with the work, push your branch to the remote repository so that the other team members can see it. This can be done with the following command:
>> git push -u origin volumeControl
* The team member that has the chipKit needs to check that the code in the new branch works and merge it with master. We can do this together when we meet. 

