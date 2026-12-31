# SV Number plugin for Cursor

Gives the Cursor agent a private phone number in any country and the SMS code that arrives on it. Useful when an agent has to pass a phone check during signup, login or account recovery.

The plugin runs the [`sv-number-mcp`](https://www.npmjs.com/package/sv-number-mcp) server through `npx`.

## Setup

1. Create an account on [sms-verification-number.com](https://sms-verification-number.com) and copy the API key from your profile.
2. Set the environment variable `SVN_API_KEY` to that key before starting Cursor.
3. Install the plugin from the Cursor Marketplace.

## Tools

The server lists its tools to the agent: balance, countries, services with prices, order a number, get status, wait for the code, request another SMS, finish and cancel an activation, plus a local TOTP code generator. Full list in the [server README](https://github.com/sv-number/mcp-server).

A cancelled activation returns the money to the balance. Finish an activation after the code is used.

## Links

- [sms-activate compatible API](https://sms-verification-number.com/en/api-sms-activate/)
- [SV Number for AI agents](https://sms-verification-number.com/en/number-for-ai-agents/)
- [MCP server source](https://github.com/sv-number/mcp-server)

## License

MIT
