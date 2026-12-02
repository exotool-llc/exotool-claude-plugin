# Exotool for Claude

Exotool is a PWA builder. With this plugin you describe the app you want, and Claude builds it
in your Exotool account as a secure, full-stack Progressive Web App (PWA): the screens, the
behavior behind them, the server side and the stored data. Each save compiles the app and
updates a live preview that you can open on a phone or a computer, and install like a native app.

Everything Claude builds is an ordinary Exotool app. You can open it in the Exotool editor, read
it as a visual diagram and change it yourself at any time.

## What you can ask for

- "Build me a PWA that keeps a list of my customers and their orders."
- Create a new app, or start from one of Exotool's sample apps.
- Add or change pages, forms, lists, navigation and the logic behind them.
- Check a design for compiler errors and have them corrected.
- Get the preview link of an app, or the link that opens it in the Exotool editor.
- Upload the app's icon, background, images and files.
- Attach your existing resources (a database, mail, payment or web-server account) to an app.

## What is in the plugin

- The **Exotool connector**, a remote MCP server at `https://mcp.ops.exotool.com/mcp`.
- The **build-app** skill, which tells Claude how to go about building an Exotool PWA.

The plugin runs no code on your computer.

## Getting started

1. Install the plugin. In Claude Code:

   ```
   /plugin install exotool --marketplace exotool-llc/exotool-claude-plugin
   ```
2. Connect Exotool: in Claude, on the plugin's Connectors tab; in Claude Code, with `/mcp`.
3. Sign in with your Exotool account on Exotool's own sign-in page. If you have none, you can
   create one there. Any account, including a free one, can use the plugin.
4. Ask Claude for an app.

## A secure PWA

- Users of your app sign in, and your app's data is kept on the server side.
- Protected values, such as API keys and passwords of your resources, stay on the server side.
  Claude can see that a resource exists and attach it to an app; it cannot read or write its
  credentials.
- Photos and files are shared through secure public links.
- You sign in to Exotool on Exotool's own page. Claude never sees your password.
- Claude works only in your own projects. Sample projects can be read and copied, never changed.
- Every save first backs up the design it replaces, and the last save can be undone.
- If you changed the design in the editor meanwhile, a save is refused and nothing is written.
- Projects are deleted only in the Exotool editor.

## Help

- Documentation: https://www.exotool.com/help/
- Support: support@exotool.com
- Privacy policy: https://www.exotool.com/page_privacy.php
- Terms of service: https://www.exotool.com/page_terms.php

## License

The files of this plugin are released under the MIT License (see `LICENSE`). Exotool itself, its
service and the name Exotool are not covered by that license.
