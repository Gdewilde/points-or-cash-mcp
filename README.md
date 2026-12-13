# Points or Cash MCP server

<img src="logo.png" alt="Points or Cash" width="96" align="right">

Use points or pay cash? A remote, read-only MCP server for credit card points and travel.
It values an award in cents per point against the cash fare, with the transfer ratio for the
country the card was issued in.

- Server URL: https://pointsorcash.app/mcp (streamable HTTP, no sign-in)
- Setup for Claude, ChatGPT and other clients: https://pointsorcash.app/mcp-server
- Website: https://pointsorcash.app

## Tools

- `transfer_options`: which bank points reach an airline or hotel program, at what ratio, and the transfer bonuses running now with their end dates.
- `award_chart`: typical one-way saver award prices by program, market and cabin, each price with its own as-of date.
- `points_value`: cents per point for an award against the cash fare, per bank point spent, with the card country's ratio.
- `earn_rates`: bank points a card earns by spending category, with caps and the card's country.
- `best_cards`: which points card is worth most for a person's monthly spending, after the annual fee. Name 2 to 4 cards to compare them side by side.
- `cashback_cards`: earn rates for flat cash-back and crypto cards.
- `lounges`: lounges at an airport and which premium cards open them.
- `hotel_price_index`: what a typical hotel room costs on an event night against a quiet night checked about as far ahead.

## Add it

Claude Code:

    claude mcp add --transport http points-or-cash https://pointsorcash.app/mcp

Claude: Customize, Connectors, Add custom connector, paste the server URL, choose No sign in.

ChatGPT: add the Points or Cash app: https://pointsorcash.app/chatgpt

Other clients: use `mcp.json` in this repo.

Award prices are typical saver levels, not live seat availability. Confirm seats on the program's
site before you transfer points: transfers cannot be undone.

Data: https://pointsorcash.app/open-data (CC BY 4.0) · Facts: https://pointsorcash.app/facts

This repository holds the listing files only. The server runs at pointsorcash.app.
