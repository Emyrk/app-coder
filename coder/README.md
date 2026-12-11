# Home Assistant App: Coder

Runs the [Coder](https://coder.com) control plane (`coderd`) on Home Assistant.

- Workspaces are built only by external provisioner daemons. The app runs no
  built-in provisioners.
- Coder state is stored in an external PostgreSQL database.
- Users and provisioners reach Coder over Tailscale.
- Add a Home Assistant Webpage dashboard to embed Coder in the sidebar. See
  [sidebar setup](./DOCS.md#show-coder-in-the-home-assistant-sidebar) for the
  required embedding policy and browser limitations.

See the Documentation tab for setup steps.
