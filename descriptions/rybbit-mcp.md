Rybbit MCP opens Rybbit Analytics to an AI assistant. It can then answer "how many people came from the newsletter today and how many of them reached the cart" in a sentence with numbers, without setting filters in the dashboard. It works with your own installation and with Rybbit Cloud.

## What you can ask about

- Traffic and how it develops over time, by the minute or by the year.
- Who is on the website now, where they came from, and their country, browser or device.
- Individual sessions and the paths of visitors.
- Goals and funnels, including the step where people leave.
- JavaScript errors and page speed by Core Web Vitals.

Data can be narrowed with filters, for example to one page or campaign, and two periods can be compared.

## What it can change

It creates and deletes a website in Rybbit, edits its settings and saves goals and funnels. Deleting a website is permanent. The tools tell the client which of them only read and which write.

## What it needs and how to start

Node.js 18, the address of a Rybbit instance and an API key from its settings.

```sh
npx @nks-hub/rybbit-mcp
```

The values go into the variables `RYBBIT_URL` and `RYBBIT_API_KEY`. The server is developed by NKS Hub, the Rybbit platform by another team. When Rybbit changes its API, a newer version of the server is needed. The licence is MIT, and all tools are described on [GitHub](https://github.com/nks-hub/rybbit-mcp).
