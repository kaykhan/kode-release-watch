# Release Watch

See the ten most recent public GitHub releases in KODE Terminal or Desktop. Requires
experimental `panelApi: "1.0"` with public JSON feed support. No account or build step.

1. In a saved project use **Ctrl+K → Plugins: manage installed plugins → Install and enable**.
   Paste `kaykhan/kode-release-watch` in Terminal; copy it first in Desktop.
   Review the source, commit, version and project. Confirm to install.
2. Try **Open offline feed** with the contents of `sample.json` (Desktop: **Open feed from
   clipboard JSON**). Expect `v2.4.0` and `stable/2.3`. Offline rows have no actions.
3. To follow a public repository, choose **Connect live feed** and enter its owner and
   repository name. Desktop reads `owner/repo` from the clipboard. To try this example,
   use `kaykhan/kode-release-watch` again. This can also be a different
   repository from the one you installed the plugin from. Review the exact URL and confirm.
4. Open **Ctrl+K → Plugin: Recent releases**. Open and Refresh each request public release
   metadata from `api.github.com`. GitHub sees the server address and repository name.
   There is no polling. Empty lists and anonymous rate limits are possible.
5. Press Enter on a release in Terminal or use the row buttons in Desktop. Copy the tag
   or review a GitHub link. Tags containing `/` cannot be used as a single link segment.
   Opening a link requires a separate decision.
6. With a thread open, choose **Preview draft** to review the release tag and name.
   **Add to draft** appends the excerpt to your existing text. It does not send a message.
   **Disconnect** removes the command here.

## Updating from 1.0.0

In Plugins choose **Update** and provide `kaykhan/kode-release-watch` again. Check the
new version and commit before confirming. Both **Update** and **Roll back** turn the
plugin off across projects. Enable and reconnect it where you want to use it.

The only installed file is `plugin.json`. Use **Disable here** to stop the feed in this
project or **Remove** to uninstall across projects. This sample has no sign-in or write access.
