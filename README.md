# Agent File Tools

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sheepdontmoo-agent-file-tools-mcp-6004e1a4/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sheepdontmoo-agent-file-tools-mcp-6004e1a4)

Turn an order into a PDF invoice, a course completion into a certificate, or a blog title into a social PNG. You can also merge PDFs, extract text, resize images and convert files using the same remote MCP connection.

[Get a free key](https://agent-file-tools.basdesignco.workers.dev/?utm_source=github) · [Try a template](https://agent-file-tools.basdesignco.workers.dev/templates?utm_source=github) · [n8n workflows](https://agent-file-tools.basdesignco.workers.dev/guides/n8n?utm_source=github)

## Connect your MCP client

| Setting | Value |
| --- | --- |
| Server | Agent File Tools |
| Transport | Streamable HTTP |
| Endpoint | `https://agent-file-tools.basdesignco.workers.dev/mcp` |
| Required header for tool calls | `Authorization: Bearer <your key>` |
| Registry ID | `dev.workers.basdesignco.agent-file-tools/agent-file-tools` |

Keep the key in your client's secret store or a local environment variable. Keep it out of prompts, URLs and version control. The free key covers 100 operations a month, including up to 20 browser renders. The three templates below use one operation each and no browser renders.

For Codex, set `AGENT_FILE_TOOLS_API_KEY` in your environment, then run

```sh
codex mcp add agent_file_tools --url https://agent-file-tools.basdesignco.workers.dev/mcp --bearer-token-env-var AGENT_FILE_TOOLS_API_KEY
```

For a client with a remote server form, choose Streamable HTTP and enter the endpoint and header above. No local server installation is needed.

## Try a file

Pass the sample JSON to the corresponding tool. For example, call `create_certificate` with the [certificate sample](examples/create_certificate.json). Decode the first file's `data_base64` to save the PDF.

| Tool | Example | Output |
| --- | --- | --- |
| `create_invoice` | [Invoice](examples/create_invoice.json) | A4 PDF with itemised integer-cent prices |
| `create_certificate` | [Course certificate](examples/create_certificate.json) | Landscape A4 PDF |
| `create_graphic` | [Article card](examples/create_graphic.json) | Open Graph PNG |

You can also download the sample directly over REST. From this repository's root, with the same environment variable set, run

```sh
curl -fsS 'https://agent-file-tools.basdesignco.workers.dev/v1/create_invoice?download=1' \
  -H "Authorization: Bearer $AGENT_FILE_TOOLS_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary @examples/create_invoice.json -o invoice.pdf
```

## All 18 tools

- **Templates** · `create_invoice`, `create_certificate`, `create_graphic`
- **PDFs** · `merge_pdfs`, `split_pdf`, `compress_pdf`, `watermark_pdf`, `extract_pdf_text`
- **Document rendering** · `html_to_pdf`, `html_to_image`, `office_to_pdf`, `markdown_to_pdf`, `markdown_to_image`
- **Images** · `image_to_webp`, `resize_image`, `transform_image`, `strip_exif`, `make_og_image`

## Discovery

This repository contains the public [server manifest](server.json), setup instructions and example inputs for the hosted service.

[Live manifest](https://agent-file-tools.basdesignco.workers.dev/.well-known/mcp.json) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/dev.workers.basdesignco.agent-file-tools%2Fagent-file-tools/versions/latest) · [Glama connector](https://glama.ai/mcp/connectors/dev.workers.basdesignco.agent-file-tools/agent-file-tools) · [REST schema and limits](https://agent-file-tools.basdesignco.workers.dev/openapi.json)
