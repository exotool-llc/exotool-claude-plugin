---
name: delivery-tracker
description: "Track the day's deliveries with proof of drop-off, as an Exotool PWA. Use when the user wants to track deliveries, drop-offs, collections or a daily route, with proof that each was done."
---

# Tracking deliveries

Builds an app with the day's stops for each driver, a status for each stop, and proof of drop-off.

This skill sets what to ask and what to build. The build-app skill sets the order of work,
and the Exotool connector carries the rules for building: follow both.

## If Exotool is not connected

If you have no Exotool tools (no `exotool_list_projects`), Exotool is not connected in this
conversation. Adding the plugin does not connect it. Exotool is also connected separately for
chats and for Claude Code sessions: a user who connected it in one can still be unconnected
in the other, so do not doubt a user who says they already connected. Do not build the
app another way. Say in one line that Exotool is not connected here.

If you have a tool that shows the user a plugin card, show the card of the exotool plugin:
its Manage button opens the page where Connect is. Give the steps in words as well:

- In a chat (the Claude app or claude.ai): Settings > Plugins > exotool, click Finish setup,
  then Open next to exotool. That opens a second page, named "Exotool", with an Add button
  and a "Community" label: it is this plugin's own connector, not another product. Click
  Connect in its Connectors row (click Add first if Connect is not offered).
- In a Claude Code session in the Claude app: Settings > Plugins > exotool, then Connect in
  the Connectors row; after signing in, click Done in that row. In Claude Code in a
  terminal: `/mcp`, then exotool.
- Sign in on Exotool's own page; an account can be created there. The plugin works on every plan.
- If the browser then shows a Claude page titled "One last check", click its Connect button.
  Without that click the connection is not made.
- Start a new conversation. One that was already open does not get the Exotool tools. The
  first time Exotool is used there, the app asks for permission: choose Always allow.

Do not suggest disconnecting and reconnecting: it does not help.

Give the user this link as well: it has the same steps, with the sign-up and sign-in links:
https://www.exotool.com/connect/?from=delivery-tracker

In the same reply, still ask the questions below, so the user is not left with setup steps
only. When they answer, write their answers up as a short brief and tell them to paste it
into the new conversation after connecting, because this conversation's answers do not carry
over.

## If the user has not said what they want

This skill can be started from a button with no request at all. Then say in one or two lines
what this skill builds, and go straight to the questions below.

## Ask first

Ask these together, in one message, in the language the user writes in. Skip any that the
user has already answered, in the conversation or in a file they gave you. If the user says
"you choose", choose sensible defaults and say what you assumed. Ask one round only: further
changes come after the first preview.

If you have a tool that asks the user questions with answers to click (in Claude Code it is
`AskUserQuestion`), ask with it and not in text. Before the call, say in one or two lines what
you are about to build. Give each question two to four likely answers as its options, fitted
to what the user has said; for the first question use the example answers listed under the
questions. The user can still type an answer of their own. If the tool takes fewer questions
in one call than you have, ask the rest in a second call straight after the first. That still
counts as one round.

If you have no such tool, ask in text. Give the example answers listed under the questions
with the first question, as examples of what an answer can look like. Ask each question once:
do not repeat one at the end of the reply.

1. What is delivered, and how do the day's stops get into the app?
2. Who delivers: one person or several drivers, each with their own list?
3. What counts as proof: a photo, a name, a signature, a time?
4. Should the customer or the office be told when a drop-off is done?
5. Is there a look to follow (a brand, a web site, a logo)? If not, I will choose one.

Example answers to the first question: Parcels to customers; Food orders; Collections and returns.

## Then build

Say in two or three lines what you are about to build, then build it:

- Stops with address, contents, order and status, assigned to a driver.
- A driver's screen for today, made for a phone, with one action to mark a stop done.
- Proof stored with the stop: a photo and the time from the server.
- An office view of the day behind sign-in.

## Take care

- Offer a signature only if `exotool_docs` (`elements`) shows an element for one; otherwise use a photo and the receiver's name, and say so.
- A message on drop-off needs a mail or SMS resource, made in the Exotool editor.
- The app does not plan routes unless the user has a maps resource and asks for it.
