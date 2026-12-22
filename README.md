# PokeMerch

Look up Pokémon TCG cards, regional promos and sealed releases. Compare the public one-month and six-month charts for 16 US and Japanese indexes covering Vintage, Mid Era, Modern and Ultra Modern singles and sealed products.

## Connect

Use the Streamable HTTP endpoint `https://mcp.pokemerchandise.com/mcp`. No API key, PokeMerch account or local server is required. Use only catalog keywords and filters. Your AI provider's access requirements and usage limits still apply.

### Gemini CLI

    gemini extensions install https://github.com/pokemerchandise-team/pokemerch-mcp

### Claude Code

    claude mcp add --transport http pokemerch https://mcp.pokemerchandise.com/mcp

### Cursor

Merge the pokemerch entry from [.mcp.json](.mcp.json) into the mcpServers object of your Cursor MCP settings.

### VS Code with GitHub Copilot

Add a server of type http to your workspace MCP configuration.

    {"servers":{"pokemerch":{"type":"http","url":"https://mcp.pokemerchandise.com/mcp"}}}

## Examples

- Which collector tins came out in the USA in 2009?
- Find Japanese Dragonite promos and link to each printing.
- Compare the six-month changes for Vintage singles in Japan and the US.

## Tools and limits

- **search_catalog** searches a dated public snapshot by kind, keywords, year and market. Page through results using nextOffset. Card and promo records can overlap.
- **get_price_index** returns public chart dates, index levels and percentage change. Index points are not individual prices. Public charts use PriceCharting as a source.

The service is read-only. It cannot trade, access personal collections or return Premium sealed prices. This repository contains client configurations only. PokeMerch is independent of The Pokémon Company.

[Website](https://pokemerchandise.com/) · [Privacy](https://mcp.pokemerchandise.com/privacy) · [Support](mailto:support@pokemerchandise.com)
