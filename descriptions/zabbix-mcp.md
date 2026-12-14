Zabbix MCP connects an AI assistant to Zabbix monitoring. After an outage an administrator asks what failed, on which machine and how the metric looked before the incident, and the assistant fetches the data itself. It replaces searching through several Zabbix screens and scripts that answer only a question prepared in advance.

## What the assistant can read

- Host groups, and hosts with their interfaces, macros and inventory.
- Current and recent problems by time, severity and whether somebody acknowledged them.
- The timeline of events, and triggers with their dependencies.
- Items with the last value, and the history of measurements.

## What it can change

Only events: acknowledge them, add a message, suppress or close them, or change the severity. It cannot edit the configuration of hosts or triggers.

## Versions and sign-in

The server has been tested against Zabbix 6.0, 7.0, 7.4 and 8.0 and handles the differences between their APIs. It signs in with an API token or with a user name and password. Long answers are shortened and say how to narrow the query.

## How to start

It needs Node.js 18 and Zabbix with the API enabled.

```sh
npx @nks-hub/zabbix-mcp
```

The address and token go into the variables `ZABBIX_URL` and `ZABBIX_API_TOKEN`. The server is free under the MIT licence, and the code is on [GitHub](https://github.com/nks-hub/zabbix-mcp).
