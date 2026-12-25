# Advanced Usage

## AI-Powered Git Workflow

### AI Diff Analysis

```bash
# Analyze working directory changes
octocode diff

# Analyze staged changes only
octocode diff --staged

# Analyze a specific commit
octocode diff abc1234

# Analyze a commit range
octocode diff abc1234..def5678

# Analyze changes on a branch
octocode diff feature-branch
```

You get a summary, a risk assessment, and a card for each logical group of changes.

### AI Code Explanation

```bash
# Explain a file
octocode explain src/auth/mod.rs

# Explain a specific symbol
octocode explain src/auth/mod.rs:authenticate_user

# Explain by search query
octocode explain "how authentication works"
```

You learn what the code is for, why it is built that way, and how it fits into the system, not what each line does.

### Codebase Statistics

```bash
# Show index statistics
octocode stats

# JSON output for tooling
octocode stats --format json
```

Shows indexed files, blocks by type, GraphRAG stats, index staleness, and contextual enrichment status.

### Smart Commit Messages

```bash
# Basic usage - analyze staged changes and generate commit message
git add .
octocode commit

# Add all changes and commit in one step
octocode commit --all

# Provide extra context to help AI generate better commit message
octocode commit --message "Refactoring the authentication system to support OAuth2"

# Auto-commit without confirmation
octocode commit --all --yes
```

You get a message in conventional commit format: a type, an optional scope and a subject. If the change has two or more distinct parts, each one gets a bullet point.

**Example output for multi-file changes:**
```
feat(auth): implement OAuth2 authentication

- Add OAuth2 provider configuration
- Implement token validation middleware
- Update user model with OAuth2 fields
- Add comprehensive test coverage
```

### AI-Powered Code Review

```bash
# Review staged changes for best practices and issues
git add .
octocode review

# Stage all changes (git add .) and review them
octocode review --all

# Focus on specific areas
octocode review --focus security
octocode review --focus performance
octocode review --focus maintainability

# Filter by severity level
octocode review --severity critical    # Only critical issues
octocode review --severity high        # Critical and high issues
octocode review --severity low         # All issues

# Output in JSON for integration with other tools
octocode review --json
```

**Example review output:**
```
📊 Code Review Summary
═══════════════════════════════════════════════
📁 Files reviewed: 3
🔍 Total issues found: 5
📈 Overall Score: 75/100

🚨 Issues Found
═══════════════════════════════════════════════
🔥 Hardcoded API Key [CRITICAL]
   Category: Security
   Location: src/api.rs (Line 42)
   Description: API key hardcoded in source code
```

### AI-Powered Release Management

`octocode release` works out the next version from your commits, updates the project files and the changelog, then commits and tags. AI writes only the changelog headline.

```bash
# Preview what would be done (always recommended first)
octocode release --dry-run

# Create a release
octocode release

# Force a specific version (skips the calculation)
octocode release --force-version "<version>"

# Skip confirmation prompt for automation
octocode release --yes

# Use custom changelog file
octocode release --changelog "HISTORY.md"
```

**How it works:**

1. **Project Detection**: Automatically detects project type (Rust, Node.js, PHP, Go, Python, Chrome extension, or a plain `VERSION` file)
2. **Version Analysis**: Extracts current version from project files or git tags
3. **Commit Analysis**: Analyzes commits since last release using conventional commit format
4. **Version Calculation**: Picks the version bump from the commit types. If the repository has no tag yet, keeps the current version
5. **Changelog Generation**: Groups the changes by category and adds an AI-written headline
6. **File Updates**: Updates project files (Cargo.toml, package.json, composer.json, pyproject.toml, manifest.json, VERSION) and lock files
7. **Git Operations**: Creates release commit and annotated tag

**Conventional Commits Support:**
- `feat:` → Minor version bump (0.1.0 → 0.2.0)
- `fix:` → Patch version bump (0.1.0 → 0.1.1)
- `BREAKING CHANGE` or `!` → Major version bump (1.1.0 → 2.0.0), or minor while the major version is 0 (0.1.0 → 0.2.0)
- `chore:`, `docs:`, `style:`, etc. → Patch version bump

**Example workflow:**
```bash
# 1. Make your changes and commit them
git add .
octocode commit

# 2. Preview the release
octocode release --dry-run

# 3. Create the release
octocode release

# 4. Push to remote
git push origin main --tags
```

## MCP Server Integration

### Setting Up MCP Server

1. **Start the server:**
   ```bash
   octocode mcp --path /path/to/your/project
   ```

2. **Configure in Claude Desktop** (add to config):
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

3. **Use with other MCP-compatible AI assistants** by giving them the same command and arguments

### LSP Integration

Attach a language server, and your assistant can jump to definitions, find references and read type information through the Language Server Protocol (LSP). The MCP server can run in two modes:

#### MCP Server Modes

**Stdin Mode (default)** - Standard MCP protocol over stdin/stdout:
```bash
octocode mcp --path /path/to/your/project
```

**HTTP Mode** - HTTP server for web-based integrations:
```bash
octocode mcp --bind 0.0.0.0:12345 --path /path/to/your/project
```

#### Starting MCP Server with LSP

```bash
# Stdin mode with LSP integration
octocode mcp --path /path/to/your/project --with-lsp "rust-analyzer"

# HTTP mode with LSP integration
octocode mcp --bind 0.0.0.0:12345 --path /path/to/your/project --with-lsp "rust-analyzer"

# For other language servers
octocode mcp --path /path/to/your/project --with-lsp "pylsp"
octocode mcp --path /path/to/your/project --with-lsp "typescript-language-server --stdio"
```

#### Available LSP Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| **lsp_goto_definition** | Navigate to symbol definition | `file_path`, `line`, `symbol` |
| **lsp_hover** | Get symbol information and documentation | `file_path`, `line`, `symbol` |
| **lsp_find_references** | Find all references to a symbol | `file_path`, `line`, `symbol`, `include_declaration` |
| **lsp_document_symbols** | List all symbols in a document | `file_path` |
| **lsp_workspace_symbols** | Search symbols across workspace | `query` |
| **lsp_completion** | Get code completion suggestions | `file_path`, `line`, `symbol` |

#### LSP Tool Usage Examples

**Simple Symbol Navigation:**
```json
{
  "file_path": "src/main.rs",
  "line": 15,
  "symbol": "println"
}
```

**Find References:**
```json
{
  "file_path": "src/auth.rs",
  "line": 42,
  "symbol": "authenticate_user",
  "include_declaration": true
}
```

**Code Completion:**
```json
{
  "file_path": "src/api.rs",
  "line": 25,
  "symbol": "std::vec"
}
```

#### LSP Features

- **Simplified Interface**: Give a line number and a symbol name; Octocode finds the character position
- **Symbol Matching**: Tries whole words first, then case-insensitive and partial matches, and handles namespaces
- **Plain Text Output**: Returns short text instead of raw LSP JSON
- **Multi-Language Support**: Works with any LSP server (rust-analyzer, pylsp, typescript-language-server, etc.)

#### Supported Language Servers

- **Rust**: `rust-analyzer`
- **Python**: `pylsp`, `pyright-langserver --stdio`
- **TypeScript/JavaScript**: `typescript-language-server --stdio`
- **Go**: `gopls`
- **C/C++**: `clangd`
- **Java**: `jdtls`
- **And any other LSP-compliant language server**

### Available MCP Tools

| Tool | Description | Parameters |
|------|-------------|------------|
| **semantic_search** | Semantic code search across the codebase (supports multi-query) | `query` (string or array), `mode` (string: all/code/docs/text/commits), `detail_level` (string), `language` (string), `max_results` (integer), `threshold` (number) |
| **view_signatures** | View file signatures and code structure | `files` (array of file paths or glob patterns) |
| **graphrag** | Live graph of files and symbols: search, get-node, get-relationships, find-path, overview | `operation` (string), `query` (string), `node_id` (string), `source_id` (string), `target_id` (string), `max_depth` (integer), `format` (string) |
| **structural_search** | AST-based structural code search using ast-grep patterns | `pattern`/`symbol`/`references` (exactly one), `language` (string, required), `paths` (array or string), `inside` (string), `has` (string), `constraints` (object), `context` (integer), `max_results` (integer), `offset` (integer), `rewrite` (string), `update_all` (boolean) |

#### semantic_search Tool Details

**Single Query:**
```json
{
  "query": "authentication functions",
  "mode": "code",
  "detail_level": "partial",
  "max_results": 5
}
```

**Multi-Query Search:**
```json
{
  "query": ["authentication", "middleware"],
  "mode": "all",
  "detail_level": "full",
  "max_results": 10
}
```

**Parameters:**
- `query`: String or array of strings (max 5 queries via MCP)
- `mode`: Search scope - "all" (default), "code", "docs", "text", or "commits"
- `detail_level`: Content detail - "signatures", "partial" (default), or "full"
- `max_results`: Maximum results to return (1-20, default: 3)

**Multi-Query Benefits:**
- **Comprehensive Results**: Find code related to multiple concepts
- **Smart Deduplication**: Same code blocks shown once even if matching multiple queries
- **Relevance Boosting**: Results matching multiple queries move up before the reranker sorts them
- **Parallel Processing**: The queries run at the same time

### Key Features

- **File Watching**: With `index.mcp_index = true` (off by default), the server re-indexes files when they change. It waits for a burst of changes to end and skips ignored files
- **Debug Mode**: `--debug` writes debug-level logs; read them with `octocode logs`
- **Process Management**: Only one indexing run at a time

## Advanced Search Techniques

### Search Modes

```bash
# Search specific content types
octocode search "database schema" --mode code      # Only code
octocode search "API documentation" --mode docs    # Only docs
octocode search "configuration" --mode text        # Only text files
octocode search "error handling" --mode all        # All content types (excludes commits)
octocode search "mcp migration" --mode commits     # Git commit history
```

### Commit Search

Search git commit history by meaning. Run `octocode index` on the default branch first: that is when its commits are indexed. A run on another branch indexes only the changed files.

```bash
# Find commits related to a topic
octocode search "authentication refactor" --mode commits

# With detail levels
octocode search "auth" --mode commits -d signatures  # Compact: hash, date, subject
octocode search "auth" --mode commits -d partial     # Default: + files, AI description if commits.use_llm is on
octocode search "auth" --mode commits -d full        # Complete: full hash, full message body

# With threshold filtering (used only when the reranker is off)
octocode search "mcp server" --mode commits --threshold 0.7
```

### Multi-Query Search (NEW!)

Search for several terms at once and get one merged list. Up to 10 queries on the CLI (5 through the MCP `semantic_search` tool).

```bash
# Basic multi-query search
octocode search "authentication" "middleware"
octocode search "jwt" "token" "validation"

# Multi-query with specific modes
octocode search "error" "handling" --mode code
octocode search "api" "documentation" --mode docs

# Multi-query with other options
octocode search "database" "connection" --threshold 0.7 --expand
octocode search "auth" "security" --format json
```

**How Multi-Query Works:**
- **Parallel Processing**: Each query runs simultaneously for speed
- **Smart Deduplication**: Same code blocks from different queries shown once
- **Relevance Boosting**: Results matching multiple queries move up before the reranker sorts them
- **Same Output Format**: Results look identical to single-query search

**Best Practices:**
- Use related terms: `"jwt" "token"` instead of unrelated terms
- Combine concepts: `"authentication" "middleware"` for auth middleware code
- Use specific terms: `"database" "connection"` instead of vague terms
- More queries don't necessarily improve results; 2–3 specific terms usually beat a long list

### Structural Code Search

Search code by AST structure using ast-grep patterns. Unlike text search, structural search understands syntax — `$FUNC.unwrap()` matches `foo.unwrap()` and `bar.baz.unwrap()` but not the word "unwrap" in comments.

#### CLI Usage

```bash
# Find all .unwrap() calls in Rust
octocode grep '$FUNC.unwrap()' --lang rust

# Find new expressions in JavaScript
octocode grep 'new $CLASS($$$ARGS)' --lang javascript

# Find println calls in Java with context
octocode grep 'System.out.println($ARG)' --lang java -C 2

# Search specific paths
octocode grep 'return nil' --lang go --paths 'src/**/*.go'

# JSON output for tooling
octocode grep 'puts $ARG' --lang ruby --json
```

#### MCP Tool Usage

The `structural_search` MCP tool provides the same capability to AI assistants:

```json
{
  "pattern": "$VAR.unwrap()",
  "language": "rust",
  "paths": ["src/"],
  "context": 2,
  "max_results": 20
}
```

#### Pattern Syntax (ast-grep)

| Pattern | Meaning | Example |
|---------|---------|---------|
| `$VAR` | Matches any single AST node | `$FUNC.unwrap()` matches `foo.unwrap()` |
| `$$VAR` | Matches any single node, including unnamed ones such as operators | |
| `$$$ARGS` | Matches zero or more nodes, such as function arguments | `new $CLASS($$$ARGS)` |
| Literal code | Matches exact structure | `return 0`, `x = 1` |

#### Structural Rewrite (Refactoring)

Rewrite matched code using a template with metavariable substitution. Captured variables (`$VAR`, `$$$ARGS`) from the search pattern are substituted into the rewrite template.

**CLI:**
```bash
# Preview rewrites (dry run — shows diff)
octocode grep '$FUNC.unwrap()' --lang rust --rewrite '$FUNC.expect("reason")'

# Apply rewrites in-place
octocode grep '$FUNC.unwrap()' --lang rust --rewrite '$FUNC.expect("reason")' --update-all

# Rewrite across specific paths
octocode grep 'console.log($ARG)' --lang javascript --rewrite 'logger.info($ARG)' --paths 'src/**/*.js' --update-all
```

**MCP:**
```json
{
  "pattern": "$VAR.unwrap()",
  "language": "rust",
  "rewrite": "$VAR.expect(\"added context\")",
  "update_all": true
}
```

#### Supported Languages

Rust, JavaScript, TypeScript, Python, Go, Java, C/C++, PHP, Ruby, Swift, Lua, Bash, CSS, JSON, Elixir

### Similarity Thresholds

The threshold takes effect only when the reranker is off (`enabled = false` in `[search.reranker]`). With the reranker on, which is the default, the reranker decides which results you see.

```bash
# High precision search
octocode search "error handling" --threshold 0.8

# Broad results
octocode search "API calls" --threshold 0.3

# Default threshold comes from config.search.similarity_threshold (0.65)
octocode search "authentication"
```

### Symbol Context Expansion

```bash
# Also show code for the symbols found in the results
octocode search "user authentication" --expand

# Standard search (no expansion)
octocode search "user authentication"
```

### Output Formats

```bash
# JSON output for programmatic use
octocode search "API endpoints" --format json
octocode view "src/**/*.rs" --format json

# Markdown for documentation
octocode search "middleware" --format md
octocode view "src/**/*.rs" --format md
```

## Knowledge Graph Operations

The MCP `graphrag` tool always builds a lightweight Tree-sitter graph from current source. It requires no index, embeddings, or LLM and supports file IDs plus symbol IDs such as `src/auth/service.rs::AuthService::authenticate`. Its baseline edges are `contains`, `imports`, `calls`, `extends`, and `implements`.

The commands below read the file graph saved with your index instead. Enable and build it first:

```bash
octocode config --graphrag-enabled true
octocode index
```

### Basic GraphRAG Commands

```bash
# Search the relationship graph
octocode graphrag search --query "database models"

# Get detailed information about a file
octocode graphrag get-node --node-id "src/auth/mod.rs"

# Find relationships for a specific file
octocode graphrag get-relationships --node-id "src/auth/mod.rs"

# Find connections between two modules
octocode graphrag find-path --source-id "src/auth/mod.rs" --target-id "src/database/mod.rs"

# Get graph overview
octocode graphrag overview
```

### Advanced GraphRAG Usage

```bash
# Export graph structure to markdown
octocode graphrag overview --format md > project-structure.md

# Search with JSON output for processing
octocode graphrag search --query "authentication" --format json

# Get node information in JSON format
octocode graphrag get-node --node-id "src/main.rs" --format json
```

### Import Resolution Features

The graph links each import statement to the file it points to:

**Supported Languages:**
- **Rust**: `use`, `mod` statements with crate resolution
- **JavaScript/TypeScript**: `import`, `require` with node_modules and relative paths
- **Python**: `import`, `from` statements with package resolution
- **Go**: `import` statements with module path resolution
- **PHP**: `require`, `include`, `use` statements
- **C/C++**: `#include` directives
- **Ruby**: `require`, `load` statements
- **Elixir**: `alias`, `import`, `require`, and `use` module dependencies
- **Bash**: `source`, `.` commands

**Features:**
- **Cached resolution**: Import paths cached for performance
- **Cross-language support**: Handles mixed-language projects
- **Path mapping**: Resolves relative and absolute imports
- **File grouping**: Processes files by language for efficient resolution

## Custom Model Configuration

### Using Different Models for Different Tasks

```bash
# Use Claude for better code understanding
octocode config --model "anthropic:claude-sonnet-5-6"

# Use OpenRouter for access to multiple providers
octocode config --model "openrouter:google/gemini-3.7-flash"
```

### Per-Task Model Configuration

```toml
[graphrag.llm]
description_model = "openrouter:openai/gpt-4o"
relationship_model = "openrouter:anthropic/claude-sonnet-5.6"

[llm]
model = "openrouter:openai/gpt-4o-mini"  # Default for other tasks
```

## File Signature Analysis

### Viewing Code Structure

```bash
# View code signatures of every file under the current directory
octocode view "**/*"

# View specific files with glob patterns
octocode view "src/**/*.rs"
octocode view "**/*.py"
octocode view "src/auth/*.ts"

# Output formats: cli (default), json, md, text
octocode view "**/*" --format json             # JSON format
octocode view "**/*" --format md               # Markdown format
octocode view "src/**/*.rs" --format md        # Specific files in markdown
```

### Use Cases for Signature Analysis

- **Code Review**: Understand structure before detailed review
- **Documentation**: Generate API documentation
- **Refactoring**: Identify patterns and dependencies
- **Onboarding**: Help new developers understand codebase structure

## Real-time Monitoring

### Watch Mode

```bash
# Watch for changes and auto-index
octocode watch

# Watch with custom debounce time (1-30 seconds, default: 2)
octocode watch --debounce 5

# Watch with custom additional delay (0-5000ms, default: 1000ms)
octocode watch --additional-delay 2000

# Combine both timing options
octocode watch --debounce 3 --additional-delay 1500

# Watch in quiet mode (less output)
octocode watch --quiet

# Watch without git requirements
octocode watch --no-git
```

### Enhanced File Filtering

Watch mode skips files that match the patterns in these files in the project root:
- `.gitignore` - Standard Git ignore patterns
- `.noindex` - Custom ignore patterns for indexing

**Supported ignore patterns:**
- Exact matches: `file.txt`
- Directory patterns: `directory/`
- Wildcard patterns: `*.log`, `temp*`
- File extensions: `*.tmp`

**Always ignored:** `.git/`

Nothing else is skipped by default. If changes in `target/`, `node_modules/` or similar directories trigger re-indexing, add them to `.gitignore` or `.noindex`.

### Performance Optimizations

Watch mode limits how often it re-indexes:
- **Debouncing**: Waits for a burst of changes to end, then indexes once
- **Filtering**: Drops events for ignored files early
- **Process management**: Runs one indexing operation at a time

### Integration with Development Workflow

```bash
# Start watching in background (2 and 1000 are the defaults)
octocode watch --quiet --debounce 2 --additional-delay 1000 &

# For development with frequent changes (faster response)
octocode watch --debounce 1 --additional-delay 500

# For large projects (conservative settings)
octocode watch --debounce 5 --additional-delay 2000

# Continue development...
# Files are automatically indexed as you work

# Stop watching
pkill -f "octocode watch"
```

## Batch Operations and Automation

### Scripting Examples

```bash
#!/bin/bash
# Complete reindex script
octocode clear
octocode index
octocode mcp --bind "127.0.0.1:8080" &
echo "Octocode ready for development"
```

```bash
#!/bin/bash
# Daily maintenance script (the graph overview needs GraphRAG enabled)
octocode clear
octocode index
octocode graphrag overview --format md > docs/project-structure.md
octocode view "src/**/*.rs" --format md > docs/api-reference.md
```

### CI/CD Integration

```yaml
# GitHub Actions example
- name: Generate Code Documentation
  run: |
    # Builds Octocode from its own repository; in other projects, install it instead
    cargo build --release
    ./target/release/octocode config --graphrag-enabled true
    ./target/release/octocode index
    ./target/release/octocode view "src/**/*.rs" --format md > docs/api.md
    ./target/release/octocode graphrag overview --format md > docs/structure.md
```

## Debugging and Troubleshooting

### Debug Commands

```bash
# List all indexed files
octocode index --list-files

# Check configuration
octocode config --show

# Clear all data and start fresh
octocode clear

# Reindex and print each file
octocode index --verbose
```

### MCP Server Debugging

```bash
# Start MCP server with debug logging
octocode mcp --debug

# The same for another project directory
octocode mcp --debug --path /path/to/project

# Read the logs (run this in the project directory)
octocode logs
```

The logs go to a file, never to the terminal. With `index.mcp_index = true` they also cover the file watcher, debouncing and indexing runs.

### Common Issues and Solutions

1. **Slow indexing**: Use a smaller embedding model
2. **Poor search results**: Search for several related terms at once, narrow the search with `--mode`, or try a different embedding model
3. **Git integration not working**: Ensure you're in a git repository and have staged changes

## Performance Optimization

### Automatic Optimizations

You don't need to tune these yourself:

- **Vector indexes**: Created once a table reaches 1,000 rows, with parameters calculated from the row count
- **Search parameters**: LanceDB uses its own defaults
- **Batch processing**: Embeddings are generated in batches (`embeddings_batch_size`)

### For Large Codebases

```toml
[index]
chunk_size = 1000        # Text and documentation files only
embeddings_batch_size = 32  # Adjust based on API limits
flush_frequency = 2      # Save to disk after this many batches

[search]                 # Both used only when the reranker is off
max_results = 20         # Limit results for faster response
similarity_threshold = 0.65  # Higher threshold for more relevant results

```

### General Optimization Tips

```bash
# Rebuild the index from scratch (embeds every file again)
octocode clear
octocode index

# Use local embedding models to reduce API calls (requires features)
octocode config --code-embedding-model "fastembed:sentence-transformers/all-MiniLM-L6-v2"

# Limit search results (used only when the reranker is off)
octocode config --max-results 20

# See which embedding models you can use
octocode models list
```
