# Discord Permission Checklist for `binance_futures`

## Goal

Give the bot only the permissions it needs to run the first workflow safely and keep the setup easy to audit.

## Required OAuth Scopes

- `bot`
- `applications.commands`

## Required Bot Permissions

- `View Channel`
- `Send Messages`
- `Read Message History`
- `Use Application Commands`
- `Manage Channels`
- `Manage Roles`

## Why These Are Needed

- `View Channel` lets the bot see the workflow channel
- `Send Messages` lets the bot post alerts and confirmations
- `Read Message History` lets the bot inspect context in the channel
- `Use Application Commands` enables slash commands and button-driven control
- `Manage Channels` lets the bot create and edit workflow channels
- `Manage Roles` lets the bot set channel permission overwrites and channel policies

## What We Are Not Granting Yet

- `Administrator`
- `Manage Server`
- `Ban Members`
- `Kick Members`
- `Message Content` intent

## Safety Notes

- Only grant `Manage Roles` if the bot truly needs to change channel access rules.
- Keep the bot in a limited test server or a dedicated workflow category first.
- Revisit the permission list when the workflow grows beyond the first release.

