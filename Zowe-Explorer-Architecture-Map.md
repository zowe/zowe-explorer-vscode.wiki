## Overview

Zowe Explorer separates its user interface from the protocol implementations used to access z/OS resources. Tree views, filesystem providers, and command handlers use common API contracts; the selected profile determines which implementation handles an operation.

The supported connection paths include:

- **z/OSMF**, provided by the main extension.
- **SSH**, powered by Zowe Remote SSH (ZRS) and integrated into Zowe Explorer starting with version 3.6.
- **FTP**, provided by the separately installed Zowe Explorer FTP extension.
- Additional implementations registered through the extensibility API.

SSH support does not require a separate Zowe Remote SSH VS Code extension. Its Explorer integration is maintained in the `zowex-for-zowe-explorer` workspace package, while its SDK and native z/OS implementation are maintained in the [Zowe Remote SSH repository](https://github.com/zowe/zowex).

## Repository Structure

The main runtime packages in the Zowe Explorer monorepo are:

```text
zowe-explorer-vscode/
└── packages/
    ├── zowe-explorer/                # Main extension, UI, and API registry
    ├── zowe-explorer-api/            # Shared contracts and extensibility framework
    ├── zowex-for-zowe-explorer/      # Integrated SSH APIs and server lifecycle integration
    └── zowe-explorer-ftp-extension/  # Optional FTP extension
```

The SSH integration depends on `@zowe/zowex-for-zowe-sdk`. That SDK provides the SSH/JSON-RPC client and the utilities used to deploy the native server.

## High-Level Architecture

```mermaid
flowchart TB
    subgraph VSCode["VS Code Extension Host"]
        UI["Zowe Explorer<br/>Tree views, filesystem providers, and commands"]
        Registry["ZoweExplorerApiRegister<br/>Selects APIs by profile type"]
        Contracts["Zowe Explorer API<br/>MainframeInteraction contracts"]

        Zosmf["Built-in z/OSMF APIs"]
        Ssh["Integrated SSH APIs<br/>zowex-for-zowe-explorer"]
        Cache["SshClientCache"]
        Sdk["Zowe Remote SSH SDK<br/>ZSshClient"]
        Ftp["Optional zFTP extension"]

        UI --> Registry
        Registry -.-> Contracts
        Registry -->|"zosmf"| Zosmf
        Registry -->|"ssh"| Ssh
        Registry -->|"zftp"| Ftp
        Ssh --> Cache
        Cache --> Sdk
    end

    subgraph Mainframe["z/OS"]
        ZosmfService["z/OSMF REST services"]
        SshService["Existing OpenSSH service"]
        Native["Native ZRS process<br/>zo server"]
        FtpService["FTP service"]
        Resources["Data sets, USS files, jobs,<br/>and other supported resources"]

        SshService --> Native
        Native --> Resources
        ZosmfService --> Resources
        FtpService --> Resources
    end

    Zosmf <-->|"HTTPS / REST"| ZosmfService
    Sdk <-->|"SSH exec channel / JSON-RPC"| SshService
    Ftp <-->|"FTP"| FtpService
```

## Component Responsibilities

### 1. Zowe Explorer (`packages/zowe-explorer`)

The main extension owns:

- Extension activation and initialization.
- Data Sets, USS, and Jobs tree views.
- Virtual filesystem providers and editor integration.
- Command handlers, webviews, logging, and profile management.
- API registration and profile-based API lookup.

`ZoweExplorerApiRegister` registers the built-in z/OSMF and SSH implementations. Tree views and command handlers obtain an implementation through this registry rather than selecting a transport themselves.

During shared initialization, Explorer also registers the SSH utility commands and initializes the disposable `SshClientCache`.

### 2. Zowe Explorer API (`packages/zowe-explorer-api`)

This package defines the contracts shared by Explorer and its protocol implementations:

- `ICommon`: Profile identity, sessions, status, and other shared behavior.
- `IMvs`: Data set operations.
- `IUss`: USS file and directory operations.
- `IJes`: Job and spool operations.
- `ICommand`: Command operations.

The extensibility interfaces provide API registration, profile initialization, and access to Explorer services.

External extensions can obtain the registry through `ZoweVsCodeExtension.getZoweExplorerApi()` and register implementations with methods such as `registerMvsApi()`, `registerUssApi()`, `registerJesApi()`, and `registerCommandApi()`.

Implementing the same interfaces does not imply identical capabilities across protocols. See the [Zowe Remote SSH functionality tables](https://docs.zowe.org/stable/user-guide/zowe-remote-ssh/) for current SSH support.

### 3. Integrated SSH Support (`packages/zowex-for-zowe-explorer`)

The integrated SSH package supplies implementations for the `ssh` profile type:

- `SshCommonApi`: Shared profile, session, status, and client access.
- `SshMvsApi`: Data set operations.
- `SshUssApi`: USS operations.
- `SshJesApi`: Job operations.
- `SshCommandApi`: Supported command operations.

These implementations use `SshClientCache` to obtain an SDK client. The cache coordinates connection setup, reuses live clients, checks the remote server version, and manages installation, restart, and connection-error handling.

Live clients are associated with profiles. Installation-directory settings are associated with hostnames; sharing an installation directory does not mean profiles share the same live client.

### 4. Zowe Remote SSH SDK and Native Server

The `@zowe/zowex-for-zowe-sdk` package provides two distinct mechanisms:

- **Deployment utilities** upload and extract the packaged native server.
- **`ZSshClient`** starts the native server over SSH and manages operational requests.

The SDK launches `<serverPath>/zo server` through an SSH exec channel. The native process accesses z/OS resources using native APIs; this connection path does not depend on z/OSMF.

The process remains available for multiple requests rather than starting a new executable for every operation. Requests use newline-delimited JSON-RPC on the process's standard input. Successful responses and notifications use standard output; JSON-RPC errors and startup diagnostics use standard error.

Streamed content can use additional SSH exec channels connected to server-created FIFOs. SFTP archive deployment should therefore not be confused with the runtime resource-transfer mechanism.

The native ZRS server is not a replacement for OpenSSH. OpenSSH must already be configured on the target system.

### 5. FTP Extension (`packages/zowe-explorer-ftp-extension`)

The optional FTP extension accesses Explorer through the extensibility API and registers implementations for the `zftp` profile type:

- `FtpMvsApi`
- `FtpUssApi`
- `FtpJesApi`

It maintains FTP sessions and uses `@zowe/zos-ftp-for-zowe-cli` for protocol operations. Unlike the integrated SSH package, it has its own extension activation and installation lifecycle.

## Activation and API Resolution

1. The main extension initializes profiles, tree providers, filesystem providers, and shared services.
2. The API registry registers the built-in z/OSMF and SSH implementations.
3. Shared initialization registers SSH lifecycle commands and initializes the client cache.
4. Optional extensions, such as zFTP, obtain the exported API and register their own implementations.
5. When an operation is requested, Explorer uses the loaded profile's `type` to obtain the appropriate API.
6. The implementation performs the operation and returns results in the form expected by Explorer.

For example, listing data sets with an `ssh` profile obtains `SshMvsApi`, which delegates the request to the SDK's data set API. The resulting native-server response is adapted for the existing Explorer tree view.

## SSH Binary Packaging and Deployment

### Packaged Server Artifact

The native server is distributed as the prebuilt `zo` executable inside `server.pax.Z`.

The SDK includes this archive in its `bin` directory. Explorer's build copies the SDK's `bin` directory into the main extension, and extension packaging includes those files in the VSIX.

Normal deployment uploads this bundled artifact. It does not compile the server on the target system or download the latest server release from GitHub during each connection.

### Target-System Requirements

Deployment and execution require:

- A supported z/OS system with the required Language Environment runtime maintenance.
- An SSH login with permission to execute the native server.
- An available SFTP subsystem for uploading the deployment archive.
- A suitable USS installation directory and sufficient free space. The configuration guide specifies 20 MB.
- Write access when installing or updating the server, and the permissions required to read and execute the installed binary.

A compiler is a build-system requirement, not a normal deployment-target requirement.

See the [ZRS target-system prerequisites](https://github.com/zowe/zowex#prerequisites) and [configuration and deployment guide](https://docs.zowe.org/stable/getting-started/ze-configuring-zowe-remote-ssh) for current requirements.

### Installation Directory

Explorer resolves the installation directory in the following order:

1. The hostname entry in `zowe.zowex.serverInstallPath`.
2. The `ZOWE_OPT_SERVER_PATH` environment variable.
3. The SSH profile's `serverPath` property.
4. The SDK default, `~/.zowe-server`.

These values identify the directory containing `zo`, not the full executable pathname.

Explorer can also discover an executable server on the remote user's `$PATH`. This supports centrally managed installations and avoids deploying a separate copy for every user. When a server is discovered, Explorer saves its containing directory as the host's installation path.

### Connection and Update Decisions

For an ordinary connection:

1. Explorer reuses a cached client when one is available.
2. Otherwise, it attempts to start the server from the selected installation directory.
3. If the executable is missing, Explorer also searches the remote `$PATH` before deploying a new copy.
4. After startup, Explorer compares the reported server version with the version bundled with the SDK.
5. If installation or updating is required, Explorer checks destination write access and applies the deployment-confirmation setting before installing.

The version check determines whether the remote server is older than the bundled version; it is not an exact-version equality requirement.

Setting `autoUpdate: false` in an SSH profile disables automatic updates of an existing server. It does not remove the need to install a server when none is available.

An existing server in a non-writable directory can be retained without updating. If no usable server exists and the destination is not writable, Explorer reports an error.

### Deployment Sequence

When installation or updating is required, the deployment utility performs the following sequence:

```mermaid
sequenceDiagram
    participant ZE as Zowe Explorer
    participant SDK as Zowe Remote SSH SDK
    participant Host as z/OS OpenSSH and USS

    ZE->>SDK: installServer(session, serverPath)
    SDK->>Host: SSH: create/check deployment directory and space
    SDK->>Host: SFTP: upload server.pax.Z
    SDK->>Host: SSH: extract with pax -rzf server.pax.Z
    SDK->>Host: SFTP: remove uploaded archive
    SDK->>Host: SSH: run ./zo --version
    Host-->>SDK: Executable load/version result
    SDK-->>ZE: Deployment complete

    ZE->>SDK: Create operational client
    SDK->>Host: SSH exec: <serverPath>/zo server
    Host-->>SDK: Ready status and server version
    SDK-->>ZE: Connected client
```

After deployment, Explorer retains the operational client for subsequent requests. Disposing the client closes its SSH connection and associated channels.

### Lifecycle Commands

The Command Palette exposes these commands under **Zowe Explorer**:

- **Deploy SSH server to host...** (`zowe.zowex.connect`)
- **Restart SSH server on host...** (`zowe.zowex.restart`)
- **Uninstall SSH server from host...** (`zowe.zowex.uninstall`)

The explicit deployment command provides profile selection/configuration and deployment-directory prompts. After successful deployment, it adds the SSH profile to the Data Sets, USS, and Jobs tree views.

The `zowe.confirmSshServerDeploy` setting controls deployment confirmation during automatic connection setup.

## Security and Lifecycle Considerations

- SSH authentication and encrypted transport use the target system's existing SSH service.
- Native operations execute under the authenticated user's z/OS identity and remain subject to the system's authorization controls.
- Profiles and credentials use Explorer's shared profile-management facilities; deployment does not grant additional resource permissions.
- Shared server installations should have permissions appropriate for their users. Updating a shared installation requires write access and should follow the site's administration policy.
- Cached clients and server installations have separate lifecycles: closing a connection does not uninstall the executable.
- Explorer disposes cached SSH clients when the owning extension context is disposed.

## Extensibility

Additional protocols can be introduced by implementing the shared API contracts and registering them with Explorer. Existing tree views and filesystem providers can then use the new implementations through the registry.

SSH demonstrates this separation while being integrated into the main extension. FTP demonstrates the independently installed extension model.

## Implementation References

- [Core API registry](https://github.com/zowe/zowe-explorer-vscode/blob/main/packages/zowe-explorer/src/extending/ZoweExplorerApiRegister.ts)
- [Shared initialization](https://github.com/zowe/zowe-explorer-vscode/blob/main/packages/zowe-explorer/src/trees/shared/SharedInit.ts)
- [Mainframe interaction contracts](https://github.com/zowe/zowe-explorer-vscode/blob/main/packages/zowe-explorer-api/src/extend/MainframeInteraction.ts)
- [Integrated SSH implementation](https://github.com/zowe/zowe-explorer-vscode/tree/main/packages/zowex-for-zowe-explorer/src)
- [SSH client cache and deployment decisions](https://github.com/zowe/zowe-explorer-vscode/blob/main/packages/zowex-for-zowe-explorer/src/SshClientCache.ts)
- [Native artifact packaging](https://github.com/zowe/zowe-explorer-vscode/blob/main/packages/zowe-explorer/scripts/copyPrebuilds.js)
- [Zowe Remote SSH SDK](https://github.com/zowe/zowex/tree/main/packages/sdk)
- [Zowe Remote SSH configuration and deployment](https://docs.zowe.org/stable/getting-started/ze-configuring-zowe-remote-ssh)