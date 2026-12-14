NKS osTicket MCP connects an AI assistant to the osTicket help desk. The agent can go through the queue, read the whole thread of a ticket, answer the customer by e-mail or leave an internal note for a colleague. It is useful where the same questions repeat, or where new tickets need to be summarized for a person.

## What the agent can do

- List and search tickets, read them with their attachments and download a file from the customer.
- Create, change, assign or delete a ticket.
- Answer in the name of a specific agent, attach a local file and choose who receives the reply.
- Put reports of the same fault under one parent ticket.
- Get the numbers of open, closed and overdue tickets.

The permissions of the API key in osTicket decide what is really allowed. With a key that has no right to delete, the agent cannot delete a ticket.

## What it needs

The [NKS osTicket API](https://github.com/nks-hub/nks-osticket-plugin) plugin has to be installed in osTicket, with a key bound to the IP address the server runs from. The server needs Node.js 18 and runs as a process of the MCP client over stdio.

## How to start

```sh
npx @nks-hub/osticket-mcp
```

The endpoint address and the key are passed in the variables `NKS_OSTICKET_URL` and `NKS_OSTICKET_API_KEY`. The server is free under the MIT licence, and the code and list of tools are on [GitHub](https://github.com/nks-hub/nks-osticket-mcp).
