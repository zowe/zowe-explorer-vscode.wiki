Before the release, we need to prepare the following:
1. Update the release notes 
2. Update the Change Log and ReadMe.
3. Change the version number in package.json. Make sure to check the devDependencies as well.
4. _For incremental releases,_ Change the branch in the deployment workflow.
5. Create a branch and Open a PR
6. Manually upload the .vsix and .tgz files _(An issue is opened to automate this)_

**Note:** Please make sure that the branch indicated in the deployment workflow is set to master.
