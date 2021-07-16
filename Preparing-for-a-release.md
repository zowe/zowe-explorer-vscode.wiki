Before the release, we need to prepare the following:
* Update the Release Notes 
* Update the Change Log and ReadMe.
* Edit all the package.json and change the following:
   * the extension's version number:
      ```      
      "name": "@zowe/zowe-explorer-api",
      "version": "1.12.1", <---
      "description": "Extensibility API for Zowe Explorer.",
      ```

    * devDependencies version number:
       ```
       "@types/yargs": "^11.0.0",
       "eslint-plugin-zowe-explorer": "1.12.1", <----
       "@typescript-eslint/eslint-plugin": "^2.31.0",
      ```
    * dependencies version number:
      ```
       "dependencies": {
       "@zowe/zowe-explorer-api": "1.12.1", <---
       "fs-extra": "8.0.1",
      ```

4. Edit the deployment.yml file and change the version.default _(.github/workflows/deployment.yml)_
      ```
       workflow_dispatch:
         inputs:
           version:
              description: Version to be published
              default: v1.12.1 <---
              required: false
      ```

   For _Incremental Releases_, you may need to edit the branch if all the changes are not added in master
      ```
       on:
         push:
           branches:
             - master
           paths:
             - package.json

5. Once the changes are done, create a new branch named after the version. It will be in this format v[version-number].x (e.g. v1.13.x)
6. Open a PR
7. Manually upload the .vsix and .tgz files _(An issue is opened to automate this)_ 
   
## Notes: 
- execute `yarn && yarn run package` to get the vsix and tgz files. It will be generated in `dist` folder.
- Open VSX and VSC Marketplace Tokens will expire on July 15 2022. Please make sure that these are renewed before doing a release. Contact Fernando Rijo Cedeno or Mark Ackert for more info about renewing tokens


