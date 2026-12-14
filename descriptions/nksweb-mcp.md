NKS-Web MCP gives an AI assistant access to the NKS-Web content management system. Instead of clicking through the administration you write "add a redirect from the old price list address to the new one", and the assistant calls the right tool. It is for editors and administrators of websites that run on this system.

## What it can do

- Write and edit pages, articles, categories, news and redirects.
- Change a single block of a page, such as the opening heading, and leave the rest alone.
- Read messages from the contact form and mark them as handled.
- Report traffic, the most visited pages and traffic sources.
- Manage users, files and settings.

One key can cover several websites. The assistant then has to select a website first, so an edit does not end up in the wrong place.

## What the assistant cannot do

The scope of the API key decides. With a key for reading statistics it can neither change nor delete anything. The tools also tell the client which of them only read and which delete, so that it can ask for confirmation.

## What it needs and how to start

A website on NKS-Web with the API enabled, and Node.js 18. Other content management systems are not supported.

```sh
npx @nks-hub/nksweb-mcp
```

The website address and the key go into the variables `NKSWEB_URL` and `NKSWEB_API_KEY`. The licence is MIT, and the list of tools is on [GitHub](https://github.com/nks-hub/nksweb-mcp).
