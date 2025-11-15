# Usage Guide

## Installation in Claude Desktop

### Step 1: Locate Claude Desktop Config File

**Windows:**
```
%APPDATA%\Claude\claude_desktop_config.json
```
Full path typically: `C:\Users\YourUsername\AppData\Roaming\Claude\claude_desktop_config.json`

**macOS:**
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Linux:**
```
~/.config/Claude/claude_desktop_config.json
```

### Step 2: Add Server Configuration

Edit the config file and add the weights-and-measures server to the `mcpServers` section:

**Windows Example:**
```json
{
  "mcpServers": {
    "weights-and-measures": {
      "command": "uv",
      "args": [
        "--directory",
        "F:/Documents/GitHub/weights-and-measures-mcp-server",
        "run",
        "weights-and-measures-server"
      ]
    }
  }
}
```

**macOS/Linux Example:**
```json
{
  "mcpServers": {
    "weights-and-measures": {
      "command": "uv",
      "args": [
        "--directory",
        "/Users/username/weights-and-measures-mcp-server",
        "run",
        "weights-and-measures-server"
      ]
    }
  }
}
```

**Important:** Replace the path with your actual installation path.

### Step 3: Restart Claude Desktop

Close and reopen Claude Desktop completely for the changes to take effect.

### Step 4: Verify Installation

In Claude Desktop, look for the weights-and-measures server in the MCP section. You should see:
- 3 tools available
- 13 resources available

## Example Queries

Once the server is connected, you can ask Claude to:

### Unit Conversions

**Weight conversions:**
- "Convert 5 pounds to kilograms"
- "How many grams are in 2 troy ounces?"
- "Convert 100 milligrams to grains"

**Length conversions:**
- "Convert 10 miles to kilometers"
- "How many inches are in 2.5 meters?"
- "Convert 500 feet to yards"

**Volume conversions:**
- "Convert 5 gallons to liters"
- "How many cups are in 2 liters?"
- "Convert 3 imperial gallons to US gallons"

### Conversion Factors

- "What's the conversion factor from pounds to kilograms?"
- "How do I convert troy ounces to grams?"
- "Get the conversion factor from miles to kilometers"

### Reference Tables

- "Show me the avoirdupois weight table"
- "What are the different types of weight measurements?"
- "List all the metric length units"
- "Show me the US fluid measurements table"

### Discovery

- "What units are available for weight conversion?"
- "List all volume units"
- "What measurement systems do you support?"

## Troubleshooting

### Server not appearing in Claude Desktop

1. Check that the path in your config file is correct and absolute
2. Ensure `uv` is installed and accessible in your PATH
3. Restart Claude Desktop completely
4. Check Claude Desktop logs for error messages

### Testing the server manually

You can test the server works by running:

```bash
cd /path/to/weights-and-measures-mcp-server
uv run weights-and-measures-server
```

The server should start and wait for input (stdio mode). Press Ctrl+C to exit.

### Common Issues

**Issue:** "Command not found: uv"
**Solution:** Install uv from https://github.com/astral-sh/uv

**Issue:** "Module not found" errors
**Solution:** Run `uv sync` in the project directory to install dependencies

**Issue:** "Connection closed" error
**Solution:** Verify the path in your config file is absolute and correct

## Advanced Usage

### Using with Other MCP Clients

The server uses standard MCP protocol over stdio, so it works with any MCP client:

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

server_params = StdioServerParameters(
    command="uv",
    args=["--directory", "/path/to/weights-and-measures-mcp-server", "run", "weights-and-measures-server"]
)

async with stdio_client(server_params) as (read, write):
    async with ClientSession(read, write) as session:
        await session.initialize()
        # Use the server...
```

### Available API

**Tools:**
1. `convert_unit(value: float, from_unit: str, to_unit: str) -> str`
2. `get_conversion_factor(from_unit: str, to_unit: str) -> str`
3. `list_units(category: str = None) -> str`

**Resources:**
- Weight tables: `weights://tables/{avoirdupois,troy,apothecaries,metric-weight,cross-system-weight}`
- Length tables: `length://tables/{imperial-us,metric,cross-system}`
- Volume tables: `volume://tables/{us-fluid,imperial-fluid,metric-volume,cross-system-volume}`
- All units: `units://all`
