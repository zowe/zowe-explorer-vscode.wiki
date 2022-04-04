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

5. Once the changes are done, create a new branch named after the version. It will be in this format v[version-number].x (e.g. v1.13.x)
6. Open a PR

## After the release is published

After the release is published, the following branches need to be updated with snapshot versioning:
- [Update the master branch with snapshot versioning](#update-the-master-branch-with-snapshot-versioning)
- [Update the release branch with snapshot versioning](#update-the-release-branch-with-snapshot-versioning)

### Update the master branch with snapshot versioning

1. Create a branch with the base as `master`
2. Edit all the package.json and change the following to the pre-release version with `-SNAPSHOT`:
- In the following example, release 1.18.1 was just published, so the version number should be changed to “1.19.0-SNAPSHOT”.
   * the extension's version number:
      ```      
      "name": "@zowe/zowe-explorer-api",
      "version": "1.19.0-SNAPSHOT", <---
      "description": "Extensibility API for Zowe Explorer.",
      ```

    * devDependencies version number:
       ```
       "@types/yargs": "^11.0.0",
       "eslint-plugin-zowe-explorer": "1.19.0-SNAPSHOT", <----
       "@typescript-eslint/eslint-plugin": "^2.31.0",
      ```
    * dependencies version number:
      ```
       "dependencies": {
       "@zowe/zowe-explorer-api": "1.19.0-SNAPSHOT", <---
       "fs-extra": "8.0.1",
      ```
3. Once the changes are done, open a PR to `master` to update the pre-release version.

### Update the release branch with snapshot versioning

1. Create a branch with the release branch as the base. For example, if release 1.18.1 was just published, the base branch would be `v1.18.x`.
2. Edit all the package.json and change the following to the next _patch_ pre-release version with `-SNAPSHOT`:
- In the following example, release 1.18.1 was just published, so the next potential patch version number is 1.18.2. The version number should be changed to “1.18.2-SNAPSHOT”.
   * the extension's version number:
      ```      
      "name": "@zowe/zowe-explorer-api",
      "version": "1.18.2-SNAPSHOT", <---
      "description": "Extensibility API for Zowe Explorer.",
      ```

    * devDependencies version number:
       ```
       "@types/yargs": "^11.0.0",
       "eslint-plugin-zowe-explorer": "1.18.2-SNAPSHOT", <----
       "@typescript-eslint/eslint-plugin": "^2.31.0",
      ```
    * dependencies version number:
      ```
       "dependencies": {
       "@zowe/zowe-explorer-api": "1.18.2-SNAPSHOT", <---
       "fs-extra": "8.0.1",
      ```
3. Once the changes are done, open a PR to the base release branch (for example, `v1.18.x`) to update the pre-release version.

## Notes: 
- `pre-release` format for publishing follows as version (ie: 2.0.0) followed by `-next.<year><month><day><militaryTime>` for example `2.0.0-next.202204041200`
- If you ever need to manually generate the vsix and tgz files, run the command `yarn && yarn run package`. They will be generated in `dist` folder.
- Open VSX and VSC Marketplace Tokens will expire on July 15 2022. Please make sure that these are renewed before doing a release. Contact Fernando Rijo Cedeno or Mark Ackert for more info about renewing tokens


