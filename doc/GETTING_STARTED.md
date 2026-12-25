# Getting Started with Octocode

Index a project, run your first searches, and connect an AI assistant.

## Prerequisites

Before you start, make sure you have:

- **Octocode installed** - See [Installation Guide](../INSTALL.md)
- **Git repository** - Indexing needs one by default. For a plain directory, use `octocode index --no-git`

You don't need an API key to index and search: the default models run locally and download on first use. AI commands such as `octocode commit` and `octocode review` need a key for an LLM provider. See [API Keys Setup](API_KEYS.md).

## First Steps

### 1. Navigate to Your Project

```bash
cd /path/to/your/project
```

### 2. Index Your Codebase

```bash
# Index current directory
octocode index

# List all files currently indexed
octocode index --list-files
```

**What happens during indexing:**
- Scans all supported files in your project
- Extracts code symbols and structure
- Generates embeddings for semantic search
- Indexes commits when you are on the default branch, so you can search git history
- Saves a graph of how your files relate, if GraphRAG is enabled (off by default)
- Stores everything in a local database outside your repository

### 3. Try Your First Search

```bash
# Basic semantic search
octocode search "user authentication"

# Search specific content types
octocode search "database connection" --mode code
octocode search "API documentation" --mode docs
```

### 4. Explore Multi-Query Search

```bash
# Search for several related terms at once
octocode search "authentication" "middleware"
octocode search "jwt" "token" "validation"
octocode search "database" "connection" "pool"
```

## Basic Workflow

### Daily Development Cycle

```bash
# 1. Start watching for changes (optional)
octocode watch &

# 2. Work on your code...
# Files are automatically indexed as you work

# 3. Search for relevant code
octocode search "error handling patterns"

# 4. Review your staged changes (needs an LLM key)
git add .
octocode review --focus security

# 5. Commit with a generated message (needs an LLM key)
octocode commit
```

## Configuration Basics

### View Current Configuration

```bash
octocode config --show
```

### Essential Configuration

```bash
# Use smaller, faster local models (needs the fastembed feature, included in default builds)
octocode config \
  --code-embedding-model "fastembed:BAAI/bge-small-en-v1.5" \
  --text-embedding-model "fastembed:multilingual-e5-small"

# Or use cloud models (higher quality, requires API keys)
octocode config \
  --code-embedding-model "voyage:voyage-code-3" \
  --text-embedding-model "voyage:voyage-3.5-lite"

# Save the file graph with the index and enable the "octocode graphrag" commands
# (the MCP graphrag tool works without this)
octocode config --graphrag-enabled true

# Set search limits (used only when the reranker is off; it is on by default)
octocode config --max-results 20 --similarity-threshold 0.65
```

## MCP Server for AI Assistants

### Basic MCP Setup

1. **Start the server:**
   ```bash
   octocode mcp --path /path/to/your/project
   ```

2. **Configure in Claude Desktop:**
   ```json
   {
     "mcpServers": {
       "octocode": {
         "command": "octocode",
         "args": ["mcp", "--path", "/path/to/your/project"]
       }
     }
   }
   ```

3. **Use with AI assistant:**
   - Ask: "Search for authentication functions in my codebase"
   - Ask: "What are the main components in this project?"
   - Ask: "Which files depend on src/auth/mod.rs?"

### With LSP Integration

```bash
# Start with language server support
octocode mcp --path /path/to/rust/project --with-lsp "rust-analyzer"
octocode mcp --path /path/to/python/project --with-lsp "pylsp"
```

## Common Use Cases

### Code Exploration

```bash
# Understand new codebase
octocode view "**/*.rs" --format md > project-overview.md

# Save a graph overview (enable GraphRAG and run "octocode index" first)
octocode graphrag overview --format md > architecture.md

# Also show code for the symbols found in the results
octocode search "error handling" --expand
```

### Structural Code Search

```bash
# Find code patterns by AST structure
octocode grep '$FUNC.unwrap()' --lang rust
octocode grep 'new $CLASS($$$ARGS)' --lang javascript
octocode grep 'return nil' --lang go
```

### Debugging and Maintenance

```bash
# Find related code
octocode search "authentication" "session" "login"

# Search for specific patterns
octocode search "TODO" "FIXME" --mode all

# Review recent changes
git add .
octocode review --severity high
```

### Documentation Generation

```bash
# Generate API documentation
octocode view "src/**/*.rs" --format json > api-docs.json

# Save a graph overview (enable GraphRAG and run "octocode index" first)
octocode graphrag overview --format md > STRUCTURE.md
```

## Troubleshooting

### Slow Indexing

```bash
# Use a smaller embedding model
octocode config --code-embedding-model "fastembed:sentence-transformers/all-MiniLM-L6-v2"

# Stop saving the GraphRAG file graph
# (the MCP graphrag tool keeps working)
octocode config --graphrag-enabled false
```

### Poor Search Results

```bash
# Adjust the similarity threshold (used only when the reranker is off; it is on by default)
octocode config --similarity-threshold 0.4  # More results
octocode config --similarity-threshold 0.7  # Fewer, more relevant results

# Try different search modes
octocode search "your query" --mode code     # Only code
octocode search "your query" --mode docs     # Only documentation

# Use multi-query search
octocode search "authentication" "login" "security"

# Check available models
octocode models list
```

### API Rate Limits

```bash
# Switch to local models (needs the fastembed feature, included in default builds)
octocode config \
  --code-embedding-model "fastembed:Xenova/all-MiniLM-L6-v2" \
  --text-embedding-model "fastembed:intfloat/multilingual-e5-small"
```

## Next Steps

Once you're comfortable with the basics:

1. **Explore Advanced Features** - See [Advanced Usage](ADVANCED_USAGE.md)
2. **Optimize Performance** - See [Performance Guide](PERFORMANCE.md)
3. **Set Up MCP Integration** - See [MCP Integration](MCP_INTEGRATION.md)
4. **Configure for Your Workflow** - See [Configuration Guide](CONFIGURATION.md)

## Getting Help

- **Documentation**: Browse all guides in the `doc/` directory
- **Issues**: [GitHub Issues](https://github.com/Muvon/octocode/issues)
- **Email**: [opensource@muvon.io](mailto:opensource@muvon.io)
