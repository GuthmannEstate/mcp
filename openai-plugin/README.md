# ChatGPT plugin package

The package for the [OpenAI plugin directory](https://developers.openai.com/plugins/deploy/submission): manifest (`plugin.json`, Agent Plugins format), the one remote MCP server (`mcp.json`) and the logo. The manifest also carries the listing texts, the five positive and three negative test cases the review asks for, and the release notes.

Build the ZIP from this folder:

```bash
cd openai-plugin
zip -r ../guthmann-openai-plugin.zip plugin.json mcp.json assets
```

Upload it under **Plugins → Upload new or existing plugin**, then connect `https://mcp.guthmann.estate/mcp` without authentication. Test cases and the demo link are read-only in the portal; changing them means a new ZIP.

Before submitting, `review.demo_recording_url` must point to the reviewer video instead of the placeholder.
