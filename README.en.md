# Recall do Veículo

### Recall do Veículo for Claude, ChatGPT and AI agents

Checks whether a vehicle has a pending recall from its plate, with manufacturer, name, and description of each recall campaign. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Recall do Veículo` and **URL** `https://api.mcp.ai/p_veiculo_recall`.

### Cursor

[➕ Install Recall do Veículo in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=veiculo_recall&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF92ZWljdWxvX3JlY2FsbCJ9)

### VS Code (Copilot Chat)

[➕ Install Recall do Veículo in VS Code](vscode:mcp/install?name=veiculo_recall&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_veiculo_recall%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_veiculo_recall
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Does the vehicle with plate ABC1D23 have a pending recall?
Recalls for plate ABC1D23
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `veiculo_recall_consultar` | Verifica se um veículo tem recall pendente a partir da placa, com montadora, nome e descrição de cada chamado de fábrica. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_veiculo_recall`.


---

## Support

- 📧 [veiculo_recall@mcp.ai](mailto:veiculo_recall@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/veiculo_recall-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_veiculo_recall` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
