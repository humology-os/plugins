---
name: update-and-refresh
description: Give the user the steps to refresh the HumologyOS tools in Claude or ChatGPT, and to update the HumologyOS plugin. When a tool or a field that a topic lists is missing from your HumologyOS tools, or when the HumologyOS plugin is out of date, use it.
---
This topic uses: no HumologyOS tool.

<!-- Draft from docs/research/plugin-delivery.md and docs/research/mcp-tool-updates.md. Nobody checked these menu paths by hand in Claude (web, desktop and mobile) and ChatGPT yet (#488). Where the research gives no path, the step says so. -->

# Refresh HumologyOS and update the plugin

Claude and ChatGPT keep a copy of the HumologyOS tools. After HumologyOS adds or changes a tool, the copy stays old until the user refreshes it. The plugin holds a copy of this skill, which also stays old until it updates.

Ask the user which platform they use: Claude (on the web, in the desktop app or in the mobile app) or ChatGPT. Then show only the steps for that platform.

## Refresh the HumologyOS tools

When a tool or a field that a topic lists is missing from your HumologyOS tools, do these steps. Stop the task until the user says they refreshed.

- **Claude**: in the HumologyOS connector, open the three-dot menu and click **Refresh tools list**. The refresh is for their own account only. A change can take up to about two hours to appear, even after a reload of the page. The way to the connector's three-dot menu is not yet written here.
- **ChatGPT**: in the settings of the HumologyOS connector, select **Refresh**. The way to those settings is not yet written here.

If the refresh does not bring the missing tool, the user can remove the HumologyOS connector and add it again.

## Update the HumologyOS plugin

When the HumologyOS plugin is out of date, do these steps. Tell the user once, and go on with the task.

- **Claude**: on the HumologyOS marketplace that the user added, select **Check for updates**. To get each new version with no action, turn on **Sync automatically** for that marketplace.
- **ChatGPT**: a plugin added from a ZIP file does not update. Download the newest ZIP file from https://github.com/humology-os/plugins/releases/latest/download/humologyos.zip and add it again.
