# Using in Remote Environments

Now that Zowe Explorer and Zowe Explorer API no longer use `node-keytar`, some users might encounter issues when trying to interact with remote environments.  
This applies to:  
- Remote Docker
- Remote SSH
- Remote Tunnel

## "ProfInfoErr: Failed to initialize secure credential manager"

Some users might encounter this error if they are trying to connect over Remote SSH or a container where the keyring is locked:

![image](https://github.com/zowe/vscode-extension-for-zowe/assets/86500639/cee7ed12-f0a3-4a01-abfa-878bfc36f5f6)

If the keyring on the remote container/server is already unlocked, you must expose the unlocked keyring to VS Code.  
Export `DBUS_SESSION_BUS_ADDRESS` in your `.bashrc` file.

**Note:** If this environment variable changes, issue the following commands from the VS Code command palette to reflect those changes:
- `Remote-SSH: Kill Current VS Code Server`
- `Developer: Reload Window`

_(credits to @zFernand0 in [#2430](https://github.com/zowe/vscode-extension-for-zowe/issues/2430))_