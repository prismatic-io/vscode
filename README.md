# Prismatic extension for VS Code and Cursor

Import, configure, test, and debug [Prismatic](https://prismatic.io/docs/) code-native integrations from your editor.

![Execution results for a flow, with its executions, step results, and step output](resources/marketplace-execution-results.png)

## Features

- **Import**: build your project and import it into Prismatic with one command.
- **Config wizard**: set config variables and connections for your test instance in an editor tab.
- **Test runs**: run a flow, optionally with a saved test payload, and view its executions, step outputs, and logs.
- **Test payloads**: create and manage JSON payload files for each flow.
- **Development instance**: check configuration state, choose the active flow, and authorize OAuth connections.
- **Multiple integrations**: list every code-native integration in your workspace and switch between them.
- **Multiple tenants**: log in through your browser and switch tenants from the status bar.

## Install

Install from the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=prismatic.prismatic-io) or [Open VSX](https://open-vsx.org/extension/prismatic/prismatic-io), or search for "Prismatic" in the Extensions view.

To use the extension, you need:

- VS Code 1.116.0 or later, or a compatible version of Cursor
- A Prismatic account
- The [Prism CLI](https://prismatic.io/docs/cli/), which the extension uses to import integrations: `npm install -g @prismatic-io/prism`

## Quick start

1. Open a code-native integration project. To create one, run `prism integrations:init my-integration`. The extension activates only when your workspace contains a `.spectral` directory, which this command creates.
2. From the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`), run **Prismatic: Prismatic URL**. Accept `https://app.prismatic.io`, or enter your URL if your organization uses a different Prismatic stack. The extension then opens your browser so you can log in. If the URL is already set, run **Prismatic: Login** instead.
3. Run **Prismatic: Import Integration** to build your project and import it into Prismatic. Prismatic deploys a test instance of the integration, which appears in the **Development Instance** view.
4. Run **Prismatic: Config Wizard** to configure the test instance.
5. Run **Prismatic: Test Integration** to run the active flow. The results appear in the **Execution Results** view. To test another flow, select it under **Active Flow** in the **Development Instance** view.

![Config wizard in an editor tab, with fields for config variables and a connection](resources/marketplace-config-wizard.png)

## Commands

![Command palette filtered to Prismatic commands](resources/marketplace-commands.png)

| Command | Description |
| --- | --- |
| `Prismatic: Login` | Log in to Prismatic through your browser. Set the Prismatic URL first. |
| `Prismatic: Logout` | Clear your stored session. |
| `Prismatic: Switch Tenant` | Switch to another tenant you have access to. |
| `Prismatic: Prismatic URL` | Set the URL of your Prismatic stack, then log in again. |
| `Prismatic: Me` | Show your name, email, organization, and Prismatic URL. |
| `Prismatic: Select Integration` | Choose the active integration in your workspace. |
| `Prismatic: Import Integration` | Build the active integration and import it into Prismatic. |
| `Prismatic: Config Wizard` | Configure the active integration's test instance. |
| `Prismatic: Test Integration` | Run the active flow, with a payload if you've created one. |
| `Prismatic: Create Flow Payload` | Create a JSON test payload for the active flow. |
| `Prismatic: Refresh Execution Results` | Reload the list of executions. |
| `Prismatic: Refresh Integration Details` | Reload flows, connections, and configuration state. |
| `Prismatic: Open Integration in Browser` | Open the active integration in the Prismatic web app. |

To show an integration's folder in the file explorer, use **Reveal in Explorer** in the **Integrations** view.

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| `prismatic.prismCliPath` | Empty | Absolute path to the Prism CLI, such as `/opt/homebrew/bin/prism`. If empty, the extension looks for `prism` on your `PATH`, then falls back to `npx`. |
| `prismatic.debugMode` | `off` | How much the extension logs about the commands it runs. `basic` logs the command, working directory, and Node version. `verbose` also logs all environment variables, which can include secrets. |

If the `PRISMATIC_URL` environment variable is set when the extension starts, it replaces the URL you set with **Prismatic: Prismatic URL**.

## Troubleshooting

- **See what went wrong**: open **View** > **Output** and select **Prismatic Debug**. For more detail, set `prismatic.debugMode` to `basic`.
- **Import fails**: run `prism --version` to confirm that the Prism CLI is installed, or set `prismatic.prismCliPath`.
- **Login fails**: run **Prismatic: Prismatic URL** and enter the URL of your Prismatic stack. The extension has no default URL, so you must set one before you log in.

To report a bug or request a feature, [open an issue](https://github.com/prismatic-io/vscode/issues).

## Documentation

- [VS Code extension](https://prismatic.io/docs/dev-tools/vscode-extension/)
- [Build your first code-native integration](https://prismatic.io/docs/get-started/build-integrations/first-integration-code-native/)
- [Code-native integrations](https://prismatic.io/docs/integrations/code-native/)
- [Testing code-native integrations](https://prismatic.io/docs/integrations/code-native/testing/)

## Related tools

- [Spectral](https://github.com/prismatic-io/spectral): the TypeScript SDK for code-native integrations and custom connectors.
- [Agent skills](https://github.com/prismatic-io/agent-skills): Prismatic skills for AI coding assistants. Install them with `npx skills add prismatic-io/agent-skills`.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
