# Connect Local n8n to Google Antigravity with MCP

Build n8n workflows from natural-language prompts in Google Antigravity, validate them, and save them to your local Docker instance. This guide follows the Windows setup used to create **DevOps Website Health Monitor - V1** on **n8n 2.3.6**.

## Architecture

```mermaid
flowchart TB
    A["Google Antigravity on Windows"]
    N["Native n8n MCP"]
    C["Community n8n-MCP process"]
    D["n8n in Docker Desktop"]
    A -->|"MCP over HTTP"| N
    A -->|"MCP over stdio"| C
    N -->|"Built-in n8n tools"| D
    C -->|"REST API at localhost:5678"| D
```

| Connection | Purpose in this setup | Credential |
| --- | --- | --- |
| Native n8n MCP | Discover, inspect, and run eligible workflows exposed through n8n MCP | Native MCP access token |
| Community n8n-MCP | Look up nodes, validate workflow designs, and create or update workflows through the n8n API | n8n REST API key |

On n8n 2.3.6, use the community server to create workflows. Native MCP workflow creation and editing became available in n8n 2.13.0. [n8n MCP documentation](https://docs.n8n.io/advanced-ai/accessing-n8n-mcp-server/)

## 1. Check your local n8n instance

In PowerShell, confirm that the existing Docker container is running and port 5678 is published. Replace `n8n` in the second command if your container has another name.

```powershell
docker ps
docker exec n8n n8n --version
Test-NetConnection localhost -Port 5678
```

Open [localhost:5678](http://localhost:5678) on the same Windows machine that runs Antigravity. The community MCP server runs as a Windows process and reaches n8n through this published Docker port.

## 2. Connect the native MCP server

If Antigravity can already find your **Antigravity MCP Test** workflow through a working native connection, continue to step 3.

1. In n8n, go to **Settings → Instance-level MCP** and enable MCP access. Open the connection settings and copy the native access token and server URL. In this setup the URL is `http://localhost:5678/mcp-server/http`.
2. If you use an existing plugin or bridge for native MCP, enter those values in its settings. For a direct connection, use the optional `n8n-native` entry under step 4. Antigravity documents `serverUrl` and `headers` for Streamable HTTP servers. [Google Antigravity MCP documentation](https://antigravity.google/docs/mcp)
3. Publish a simple test workflow with an eligible trigger, such as a Webhook. Enable **Available in MCP** in its workflow settings or through the instance-level MCP page, depending on your n8n version.
4. Ask Antigravity to use the native `search_workflows` tool to find that test workflow by name and report its ID.

## 3. Install community n8n-MCP and create a REST API key

In PowerShell, install the community package and resolve the two executable paths. For FNM, resolving the active Node.js directory's junction target lets Antigravity use the underlying installation instead of a session-specific path.

```powershell
node --version
npm.cmd install -g n8n-mcp

$NodeDirectory = Get-Item (Split-Path (Get-Command node.exe).Source)
$StableDirectory = $NodeDirectory.FullName
if ($NodeDirectory.Target) {
    $StableDirectory = [string](@($NodeDirectory.Target)[0])
}
$NodePath = Join-Path $StableDirectory 'node.exe'

$NpmRoot = npm.cmd root -g
if ($NpmRoot.StartsWith($NodeDirectory.FullName + '\', [StringComparison]::OrdinalIgnoreCase)) {
    $NpmRoot = Join-Path $StableDirectory $NpmRoot.Substring($NodeDirectory.FullName.Length + 1)
}
$McpPath = Join-Path $NpmRoot 'n8n-mcp\dist\mcp\index.js'

$NodePath
$McpPath
Test-Path -LiteralPath $NodePath -PathType Leaf
Test-Path -LiteralPath $McpPath -PathType Leaf
```

Both checks should return `True`. If a path still includes `fnm_multishells`, check the active version's permanent directory under `%APPDATA%\fnm\node-versions\<version>\installation`, or under the `FNM_DIR` reported by `fnm env`. [Community MCP Windows setup](https://github.com/czlonkowski/n8n-mcp/blob/main/docs/ANTIGRAVITY_SETUP.md)

In n8n, open **Settings → n8n API → Create an API key**. Give it an identifiable label such as `Antigravity Community MCP` and select an expiration. Where scoped keys are available, grant the workflow read and create permissions needed for this demo. Copy the key privately. [n8n API authentication](https://docs.n8n.io/api/authentication/)

## 4. Edit Antigravity's mcp_config.json

In the Antigravity desktop app, open **Settings → Customizations → Installed MCP Servers → Open MCP Config**. The standalone app setup uses `%USERPROFILE%\.gemini\config\mcp_config.json`. Use the file opened by your app if its path differs. The `index.js` file is the server executable. Put the configuration in `mcp_config.json`. [Google Antigravity setup codelab](https://codelabs.developers.google.com/getting-started-google-antigravity#5)

The following example shows both servers for a fresh configuration. In an existing file, add `n8n-community-mcp` as a named entry inside the existing `mcpServers` object. If a plugin or bridge already provides your native connection, omit the example `n8n-native` entry.

```json
{
  "mcpServers": {
    "n8n-native": {
      "serverUrl": "http://localhost:5678/mcp-server/http",
      "headers": {
        "Authorization": "Bearer REPLACE_WITH_NATIVE_MCP_ACCESS_TOKEN"
      }
    },
    "n8n-community-mcp": {
      "command": "C:\\Users\\YOUR_USER\\AppData\\Roaming\\fnm\\node-versions\\YOUR_VERSION\\installation\\node.exe",
      "args": [
        "C:\\Users\\YOUR_USER\\AppData\\Roaming\\fnm\\node-versions\\YOUR_VERSION\\installation\\node_modules\\n8n-mcp\\dist\\mcp\\index.js"
      ],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true",
        "N8N_API_URL": "http://localhost:5678",
        "N8N_API_KEY": "REPLACE_WITH_N8N_REST_API_KEY"
      }
    }
  }
}
```

- Replace `command` and the first `args` value with your verified paths, using doubled backslashes in JSON.
- Use the n8n **base URL** for `N8N_API_URL`. The community process uses that URL to reach the REST API.
- Keep the credential-filled config out of Git and screenshots. Commit this README with its placeholders.

Save and check the syntax. This prints only the configured server names.

```powershell
$ConfigPath = Join-Path $env:USERPROFILE '.gemini\config\mcp_config.json'
$Config = Get-Content -LiteralPath $ConfigPath -Raw | ConvertFrom-Json -ErrorAction Stop
$Config.mcpServers.PSObject.Properties.Name
```

Refresh **Installed MCP Servers** in Antigravity. If the new tools are missing from an existing conversation, open a new one.

## 5. Verify the community connection

Paste this prompt into Antigravity.

> Use the `n8n-community-mcp` server to call `n8n_health_check` and list up to five workflows with `n8n_list_workflows`. Confirm that `search_nodes`, `validate_workflow`, and `n8n_create_workflow` are available. Keep this check read-only and omit credentials from the response.

A successful workflow listing verifies that the community server can read from the local n8n API. Creating the demo workflow verifies write access. [Community MCP tool reference](https://github.com/czlonkowski/n8n-mcp#tools)

## 6. Create the demo workflow

### Website health monitor workflow diagram

```mermaid
flowchart TB
    T["Manual Trigger"] --> H["HTTP Request to example.com"]
    H -->|"HTTP response"| I{"Status code is 200?"}
    H -->|"Timeout or connection error"| U["Edit Fields - unhealthy report"]
    I -->|"Yes"| S["Edit Fields - healthy report"]
    I -->|"No"| U
```

### Design prompt

> Use `n8n-community-mcp` to design **DevOps Website Health Monitor - V1** for n8n 2.3.6. Use a Manual Trigger and send a GET request to `https://example.com` with a 10-second timeout. Configure the HTTP Request node to return response metadata including the status code and pass non-2xx responses to an IF node. For network errors and timeouts, use the HTTP Request node's error output and route it to the unhealthy report. Treat HTTP 200 as UP and other outcomes as DOWN. Use Edit Fields nodes to output the website URL, status, numeric HTTP status code or null, error details or null, and an ISO timestamp. Use `search_nodes` and `get_node` to check node options, then `validate_workflow` to validate the design. Show the design and wait for approval before creating it.

### Create prompt

> Create the approved workflow with `n8n_create_workflow`. Keep it inactive. Validate the saved workflow with `n8n_validate_workflow` and return its name, ID, validation result, and n8n editor URL. Leave existing workflows untouched.

Open the new workflow in the n8n editor and click **Execute workflow**. Inspect the JSON output on the report node that ran.

| Test input | Expected report |
| --- | --- |
| `https://example.com` | `UP` with status code `200` |
| `https://httpbin.org/status/503` | `DOWN` with status code `503` if the service returns the requested response |
| `https://nonexistent.invalid` | `DOWN` with a connection error and a null status code |

Restore the original URL after testing. In the original demo, workflow creation and the healthy branch were verified. The two failure cases above are manual verification steps.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Community server missing from Antigravity | Open the active config through the app. Check that **Installed MCP Servers** lists it and that the entry is under `mcpServers`. |
| `node` or `npx` missing from PATH | Use the verified absolute `node.exe` path and permanent `index.js` path for the community server. |
| `Cannot find module` | Run `Test-Path` for the path in `args`. Re-resolve it if the Node.js version changed. |
| Documentation tools load but management tools are missing | Check the `N8N_API_URL` and `N8N_API_KEY` environment entries, then refresh Antigravity. |
| `401` or `403` from the REST API | Check the REST API key, expiration, and workflow permissions. |
| Connection refused | Check that Docker publishes port 5678 and that n8n opens in the browser from the same machine. |
| Native server returns zero workflows | Check that the intended test workflow is published and marked **Available in MCP**. |
