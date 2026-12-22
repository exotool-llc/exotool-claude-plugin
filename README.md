# Exotool for Claude

Exotool is a PWA builder. With this plugin you describe the app you want, and Claude builds it
in your Exotool account as a secure, full-stack Progressive Web App (PWA): the screens, the
logic behind them and the stored data. Exotool compiles that one design into the device side
code, the server side code and the communication between them. Each save updates a live preview
that you can open on a phone or a computer using a URL, and install like a native app. On plans
that include deployment, you can deploy the complete code to a host of your choice.

You can also open it in the Exotool editor as a visual diagram and change it yourself at any time.

## What you can ask for

For example: "Build me a PWA that keeps a list of my customers and their orders."

You can ask Claude to:

- Create a new app, or start from one of Exotool's sample apps.
- Add or change pages, forms, lists, navigation and their appearance and behavior.
- Check a design for compiler errors and have them corrected.
- Get a preview link of an app, or a link that opens it in the Exotool editor.
- Upload the app's icon, background, images and files.
- Attach your existing resources (a database, mail server, payment, SMS, maps or web-server
  account, or any other service) to an app.

## What is in the plugin

- The **Exotool connector**, a remote MCP server at `https://mcp.ops.exotool.com/mcp`.
- The **build-app** skill, which tells Claude how to go about building an Exotool PWA.
- 18 skills for common kinds of app, such as project-tracker, order-taking,
  spreadsheet-to-app and claude-artifact-to-app. Each asks a few questions first, then builds.

The plugin runs no code on your computer.

## Getting started

1. Install the plugin. In Claude Code:

   ```
   /plugin marketplace add exotool-llc/exotool-claude-plugin
   /plugin install exotool@exotool
   ```
2. Connect Exotool: in the Claude app, Settings > Plugins > exotool, then connect exotool in
   the Connectors row; in Claude Code, with `/mcp`. Adding the plugin does not connect it.
3. Sign in with your Exotool account on Exotool's own sign-in page. If you have none, you can
   create one there. The plugin works with every Exotool plan.
4. Ask Claude for an app.

## One design, device and server

- The app's logic is written once. Neither you nor Claude says what runs on the device and
  what runs on the server: Exotool decides that when it compiles the app, and generates the
  communication between the two.
- Data stays on the server by default. It goes to the device only when the device needs it,
  or when the design explicitly says so.

## Your code, on your own host

The app is not tied to Exotool's hosting. From the Exotool editor you can deploy the complete
code of the app, device side and server side, to a host of your own: by FTP or SFTP, to a
Subversion or GitHub repository, or as a zip file to download. An ordinary web host with PHP
is enough. Deployment is included in some Exotool plans.

## A secure PWA

- Users of your app can sign in, and your app's data is kept on the server side.
- Protected values, such as API keys and passwords of your resources, stay on the server side.
  Claude can see that a resource exists and attach it to an app; it cannot read or write its
  credentials.
- A photo or file can be passed to someone outside the app by a public link: it opens that one
  file, is signed so that it cannot be altered, and expires.
- You sign in to Exotool on Exotool's own page. Claude never sees your password.
- Claude works only in your own projects. Sample projects can be read and copied, never changed.
- Every save first backs up the design it replaces, and the last save can be undone.
- If you changed the design in the editor meanwhile, a save is refused and nothing is written.
- Projects are deleted only in the Exotool editor.

## Data

The plugin runs no code on your computer. Claude sends your app designs and the files you ask it
to upload to your Exotool account through the Exotool connector (`mcp.ops.exotool.com`). Nothing
is sent to any other service.

## Help

- Documentation: https://www.exotool.com/help/
- Support: support@exotool.com
- Privacy policy: https://www.exotool.com/page_privacy.php
- Terms of service: https://www.exotool.com/page_terms.php

## License

The files of this plugin are released under the MIT License (see `LICENSE`). Exotool itself, its
service and the name Exotool are not covered by that license.
