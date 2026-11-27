# Using the AutoViral Controller from n8n

n8n's AI Agent can call MCP servers through the **MCP Client Tool** node.

1. Add an **AI Agent** node (any chat model).
2. Under **Tools**, add **MCP Client Tool**:
   - **Endpoint:** `https://avirality.com/api/mcp/controller`
   - **Server Transport:** HTTP Streamable
   - **Authentication:** Bearer Auth → a new credential whose token is your AutoViral API key
   - **Tools to Include:** All (or pick `phones`, `screen`, `tap`, `type`, `open_app`, `workflows_read`, `workflows_write`)
3. Give the agent a goal, for example: *"On my iPhone, open Notes and add a note titled 'Orders' with the items from the previous node."*

Tip: for jobs that repeat, have the agent do it once, save it with `workflows_write` (action `save`), then have n8n call `workflows_write` (action `run`) with new inputs each time. A saved workflow replays without model calls on screens it already knows.
