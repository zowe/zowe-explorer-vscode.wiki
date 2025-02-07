## Working with Proxy Servers in Zowe Explorer

- [User setup](#user-setup)
  - [Environment Variables](#environment-variables)
  - [VS Code Settings](#vs-code-settings)
- [Extender adoption](#extender-adoption)

### User setup

z/OSMF profile types are supported out of the box, please check with extenders that introduce new profile types for z/OS connections for added support.

#### Environment Variables

For proxy use across Zowe Explorer and Zowe CLI are best set as environment variables to be picked up by both client programs.  Environment variables checked and used for proxy support include:

- `HTTPS_PROXY`
- `HTTP_PROXY`
- `NO_PROXY`

#### VS Code Settings

Users working in only the VS Code space can make use of the VS Code proxy settings. Open the VS Code settings GUI and search `proxy` to view and edit the different proxy settings offered by VS Code and other extensions.  The first setting to be aware of when connecting using a proxy with Zowe Explorer will be `http.proxySupport`, this will need to be set to `on` for Zowe Explorer to consider the other proxy settings. Once proxy support is turned on the following settings can be updated for use with Zowe Explorer.

- `http.noProxy`
- `http.proxy`
- `http.proxyAuthorization`
- `http.proxyStrictSSL`

### Extender adoption

Extenders will want to call `ProfilesCache.getProfileSessionWithVscProxy(session)` within their Zowe Explorer API file methods `getSessionFromCommandArgument()` && `getSession()` after preparing session as normal. Calling this will add the VS Code Proxy values as part of the Session to be used with the rest request, [ISession.proxy](https://github.com/zowe/zowe-cli/blob/9340db946a2e2ebf2453407ca9c025d50d3e7900/packages/imperative/src/rest/src/session/doc/ISession.ts#L197).

Example of `getSessionFromCommandArguments()` from [ZoweExplorerZosmfApi.ts](https://github.com/zowe/zowe-explorer-vscode/blob/eeeaf84a62a0a83b076b49e6bc7a1eb5ed9f0abc/packages/zowe-explorer-api/src/profiles/ZoweExplorerZosmfApi.ts#L44).

```typescript
const sessCfg = zosmf.ZosmfSession.createSessCfgFromArgs(cmdArgs);
imperative.ConnectionPropsForSessCfg.resolveSessCfgProps(sessCfg, cmdArgs);
const sessionToUse = new imperative.Session(sessCfg);
return ProfilesCache.getProfileSessionWithVscProxy(sessionToUse);
```

For extenders that use the existing Zowe SDK for preparing and making the rest calls, this is all that is required to add the proxy support for thier profile type in Zowe Explorer. Extenders that are handling their own rest calls can use the Zowe imperative SDK [ProxySettings](https://github.com/zowe/zowe-cli/blob/master/packages/imperative/src/rest/src/client/ProxySettings.ts) methods to prepare the proxy agent.
