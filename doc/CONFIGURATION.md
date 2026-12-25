# Configuration

Octocode stores configuration in `~/.local/share/octocode/config.toml` (on Windows, `%APPDATA%\octocode\config.toml`). View current settings with:

```bash
octocode config --show
```

## Quick Setup Examples

### Local Embedding Models (No API Keys Required)

```bash
octocode config \
  --code-embedding-model "huggingface:BAAI/bge-base-en-v1.5" \
  --text-embedding-model "huggingface:BAAI/bge-base-en-v1.5"

# Use FastEmbed (recommended for speed)
octocode config \
  --code-embedding-model "fastembed:BAAI/bge-small-en-v1.5" \
  --text-embedding-model "fastembed:multilingual-e5-small"

# Mix providers as needed
octocode config \
  --code-embedding-model "huggingface:BAAI/bge-base-en-v1.5" \
  --text-embedding-model "fastembed:multilingual-e5-small"
```

### Cloud Embedding Models (API Keys Required)

```bash
# Use cloud providers for highest quality
octocode config \
  --code-embedding-model "voyage:voyage-code-3" \
  --text-embedding-model "voyage:voyage-3.5-lite"

# Jina AI models (specialized for code)
octocode config \
  --code-embedding-model "jina:jina-embeddings-v2-base-code" \
  --text-embedding-model "jina:jina-embeddings-v4"

# Google models
octocode config \
  --code-embedding-model "google:gemini-embedding-001" \
  --text-embedding-model "google:gemini-embedding-001"

# OpenAI models (high quality)
octocode config \
  --code-embedding-model "openai:text-embedding-3-small" \
  --text-embedding-model "openai:text-embedding-3-small"
```

## Configuration File Structure

```toml
version = 4

[llm]
model = "openrouter:openai/gpt-4o-mini"
timeout = 120
max_tokens = 4000

[embedding]
# Local models (default) — no API key required
code_model = "fastembed:jinaai/jina-embeddings-v2-base-code"
text_model = "fastembed:nomic-ai/nomic-embed-text-v1.5"
# Cloud alternatives (higher quality, require API keys):
#   code_model = "voyage:voyage-code-3"
#   text_model = "voyage:voyage-3.5-lite"

[graphrag]
enabled = false
use_llm = false

[graphrag.llm]
description_model = "openrouter:openai/gpt-4o-mini"
relationship_model = "openrouter:openai/gpt-4o-mini"
ai_batch_size = 8
max_batch_tokens = 16384
batch_timeout_seconds = 60
fallback_to_individual = true
max_sample_tokens = 1500
confidence_threshold = 0.6
architectural_weight = 0.9

[search]
max_results = 20
similarity_threshold = 0.65
output_format = "markdown"
max_files = 10
context_lines = 3
search_block_max_characters = 400
graph_expansion = false

[search.reranker]
enabled = true
model = "fastembed:jina-reranker-v2-base-multilingual"
top_k_candidates = 50
final_top_k = 10

[search.hybrid]
enabled = true
default_vector_weight = 0.6
default_keyword_weight = 0.4
rrf_k = 60.0
auto_weight = false

[search.reasoning]
enabled = false
model = "deepseek:deepseek-v4-flash"
max_candidates = 25
final_top_k = 10
context_level = "full"
reasoning_weight = 2.0
reasoning_effort = "low"

[index]
chunk_size = 2000
chunk_overlap = 100
embeddings_batch_size = 16
embeddings_max_tokens_per_batch = 100000
flush_frequency = 2
require_git = true
mcp_index = false                            # Run background indexing + watcher inside the MCP server
quantization = true                          # RaBitQ quantization for ~32x vector compression
contextual_descriptions = false              # Contextual Retrieval: enrich chunks with AI context
contextual_model = "openrouter:openai/gpt-4o-mini"  # Model for contextual descriptions
contextual_batch_size = 10                   # Chunks per batch for contextual enrichment

[index.file_associations]
# inc = "php"                                # Treat this project's .inc files as PHP

[commits]
use_llm = false
```

## Embedding Providers

### Supported Providers

| Provider | Format | API Key Required | Local/Cloud | Quality | Speed |
|----------|--------|------------------|-------------|---------|-------|
| **HuggingFace** | `huggingface:model-name` | ❌ No | 🖥️ Local | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **FastEmbed** | `fastembed:model-name` | ❌ No | 🖥️ Local | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| **Jina AI** | `jina:model-name` | ✅ Yes | ☁️ Cloud | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Voyage AI** | `voyage:model-name` | ✅ Yes | ☁️ Cloud | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Google** | `google:model-name` | ✅ Yes | ☁️ Cloud | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **OpenAI** | `openai:model-name` | ✅ Yes | ☁️ Cloud | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **OctoHub** | `octohub:model-name` | Optional | ☁️ Cloud | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **OpenRouter** | `openrouter:model-name` | ✅ Yes | ☁️ Cloud | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| **ONNX** | `onnx:model-name` | ❌ No | 🖥️ Local | ⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Local** | `local:model-name` | ❌ No | 🖥️ Local | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

The stars are rough guidance, not benchmark results. `local:` calls any OpenAI-compatible embedding endpoint: set its full URL in `LOCAL_EMBED_API_URL` (default: `http://localhost:11434/v1/embeddings`) and, if it needs one, a key in `LOCAL_EMBED_API_KEY`.

### Model Recommendations

#### For Code Understanding (code_model)

**Best Quality:**
```bash
huggingface:BAAI/bge-base-en-v1.5                     # 768 dim, BERT, excellent quality
jina:jina-embeddings-v2-base-code                     # 768 dim, specialized for code
voyage:voyage-code-3                                  # 1024 dim, specialized for code
openai:text-embedding-3-small                         # 1536 dim, versatile for code
```

**Fast Local:**
```bash
fastembed:BAAI/bge-small-en-v1.5                       # 384 dim, fast and efficient
```

#### For Text Understanding (text_model)

**Best Quality:**
```bash
huggingface:BAAI/bge-base-en-v1.5                     # 768 dim, BERT, excellent quality
jina:jina-embeddings-v4                               # 2048 dim
voyage:voyage-3.5-lite                               # 1024 dim, excellent for text
openai:text-embedding-3-large                         # 3072 dim, highest quality
openai:text-embedding-3-small                         # 1536 dim, cost-effective
```

**Fast Local:**
```bash
fastembed:multilingual-e5-small                       # 384 dim, supports multiple languages
```

**Note**: The HuggingFace provider supports BERT, RoBERTa/XLM-RoBERTa, JinaBERT, MPNet, Qwen2 and Qwen3 models that ship safetensors weights. It detects the dimension itself.

## Environment Variables

```bash
# OpenRouter for AI features
export OPENROUTER_API_KEY="your-openrouter-api-key"

# Generic OpenAI-compatible LLM endpoint. Use the full Chat Completions URL.
export LOCAL_API_URL="http://127.0.0.1:8000/v1/chat/completions"
# Optional: set only when the endpoint requires bearer authentication.
export LOCAL_API_KEY="your-api-key"

# Cloud embedding providers (if using)
export JINA_API_KEY="your-jina-key"
export VOYAGE_API_KEY="your-voyage-key"
export GOOGLE_API_KEY="your-google-key"
export OPENAI_API_KEY="your-openai-key"
export OCTOHUB_API_KEY="your-octohub-key"

# Together AI (LLM models only)
export TOGETHER_API_KEY="your-together-key"
```

**Note**: Octocode reads API keys from environment variables only, including those in a `.env` file, and never stores them in the configuration file. To use another configuration file, set `OCTOCODE_CONFIG_PATH`.

## Configuration Sections

### LLM Configuration

```toml
[llm]
# Model in provider:model format
model = "openrouter:openai/gpt-4o-mini"
timeout = 120
max_tokens = 4000
```

**Fields:**
- `model`: LLM model in `provider:model` format (e.g., "openai:gpt-4o-mini", "anthropic:claude-haiku-5-5")
- `timeout`: Request timeout in seconds (default: 120)
- `max_tokens`: Maximum tokens in response (default: 4000)

**Supported Providers:**
- `openrouter:` - Access multiple providers through OpenRouter
- `openai:` - Direct OpenAI API
- `anthropic:` - Anthropic Claude models
- `google-studio:` - Google Gemini models (key in `GOOGLE_STUDIO_API_KEY`)
- `deepseek:` - DeepSeek models
- `local:` - Any OpenAI-compatible Chat Completions endpoint configured with `LOCAL_API_URL`

There are more, such as `ollama:`, `groq:` and `together:`. If you enter an unknown provider, the error message lists all of them.

**API Keys:** Set via environment variables (`OPENAI_API_KEY`,
`ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY`, `LOCAL_API_KEY`, etc.).

For `local:`, `LOCAL_API_URL` must point to the full
`/v1/chat/completions` endpoint. `LOCAL_API_KEY` is optional; when set, it is
sent as a bearer token. See the [API Keys guide](API_KEYS.md#openai-compatible-endpoints)
for unauthenticated and authenticated examples.

**OctoHub `auto`:** every LLM request carries an `X-Model-Purpose` header so a
model slot set to `octohub:auto` (in `[llm]`, `index.contextual_model`,
`graphrag.llm.*` or `search.reasoning.model`) can be routed per task. Values:
`octocode-commit`, `octocode-review`, `octocode-release`, `octocode-diff`,
`octocode-explain`, `octocode-search`, `octocode-index-contextual`,
`octocode-index-graphrag`, `octocode-index-commits`. OctoHub matches them
hierarchically by dash: `octocode-index-graphrag` falls back to
`octocode-index`, then `octocode`, then its default. Other providers ignore the header.

### [embedding]
Models that turn your code and text into vectors for semantic search.

- `code_model`: Model for code embedding
- `text_model`: Model for text/documentation embedding

### [index.file_associations]

Map a project's ambiguous or nonstandard final file extensions to an existing
Octocode language. Keys are case-insensitive and may include a leading dot;
explicit associations override built-in detection.

```toml
[index.file_associations]
inc = "php"
```

Associations affect semantic indexing, signatures, GraphRAG, structural search,
and MCP language detection. Unknown language names and invalid extensions fail
configuration loading instead of silently skipping source files.

The default configuration path is global. To keep associations project-specific,
set `OCTOCODE_CONFIG_PATH` to that project's complete configuration file when
launching Octocode.

### [graphrag]

Settings for the file graph that is saved with the index. The MCP `graphrag` tool
works without it: that tool builds its own graph of files and symbols from current
source, with no index, embeddings, or LLM.

- `enabled`: Save a file-level graph with the index and add it to the live MCP graph; also enables the `octocode graphrag` CLI, which reads the saved graph
- `use_llm`: Add AI-discovered relationships and file descriptions to the saved graph; ignored when `enabled = false`

The live MCP graph creates file and symbol nodes directly from current source and emits deterministic `contains`, `imports`, `calls`, `extends`, and `implements` relationships. It is cached in memory and rebuilt after repository metadata changes. Symbol nodes are never embedded, persisted, or sent to an LLM.

### [graphrag.llm]

LLM settings for the saved graph, used when `use_llm = true`.

- `description_model`: Model for generating file descriptions
- `relationship_model`: Model for extracting relationships
- `ai_batch_size`: Number of files to analyze per AI call for cost optimization (default: 8)
- `max_batch_tokens`: Maximum tokens per batch request to avoid model limits (default: 16384)
- `batch_timeout_seconds`: Timeout for batch AI requests in seconds (default: 60)
- `fallback_to_individual`: If a batch fails, analyze its files one by one (default: true)
- `max_sample_tokens`: Maximum content sample size sent to AI (default: 1500)
- `confidence_threshold`: Confidence threshold for AI relationships (default: 0.6)
- `architectural_weight`: Weight for AI-discovered relationships (default: 0.9)
- `relationship_system_prompt`: System prompt for relationship discovery
- `description_system_prompt`: System prompt for file descriptions

**Performance Note**: Increasing `ai_batch_size` reduces API costs by processing multiple files per request, but may increase latency. Adjust `max_batch_tokens` to stay within model context limits.

### [search]
Search behavior configuration.

- `max_results`: Maximum search results to return when the reranker is off (default: 20). With the reranker on, `final_top_k` in `[search.reranker]` sets the limit
- `similarity_threshold`: Minimum similarity score for results when the reranker is off (default: 0.65). With the reranker on, it is ignored
- `output_format`: Default output format (`markdown`, `json`, `text`, `cli`)
- `max_files`: Maximum number of files in results (default: 10)
- `context_lines`: Context lines around each match (default: 3)
- `search_block_max_characters`: Maximum characters per block in results; 0 shows full content (default: 400)
- `graph_expansion`: Expand code results with GraphRAG-related files before reranking (requires `[graphrag] enabled`, default: false)

### [search.reranker]

Reranks retrieved candidates before they are returned.

- `enabled`: Enable reranking (default: true)
- `model`: Reranker in `provider:model` format (`voyage:`, `cohere:`, `jina:`, `fastembed:`)
- `top_k_candidates`: Candidates fetched from vector search before reranking (default: 50)
- `final_top_k`: Results returned after reranking (default: 10)

### [search.hybrid]

Combines vector similarity with BM25 keyword matching over the `content` column. The two rankings are merged with weighted Reciprocal Rank Fusion (RRF).

- `enabled`: Enable hybrid search (default: true)
- `default_vector_weight`: Vector-similarity weight in RRF fusion (default: 0.6)
- `default_keyword_weight`: Keyword (BM25) weight in RRF fusion (default: 0.4)
- `rrf_k`: RRF dampening constant; lower values let the top ranks dominate (default: 60.0)
- `auto_weight`: Adjust the weights per query: more keyword weight for identifiers, more vector weight for plain-language queries. Uses fixed rules, no LLM (default: false)

### [search.reasoning]

An LLM reads the top code results and re-orders them by how well they answer the query, an approach known from PageIndex. Its ranking is merged with the hybrid ranking through RRF. It costs one LLM call per search. Off by default; applies only to the code results of semantic search.

- `enabled`: Enable the reasoning step (default: false)
- `model`: Reasoning model in `provider:model` format (default: "deepseek:deepseek-v4-flash")
- `max_candidates`: Candidates the LLM reads (default: 25)
- `final_top_k`: Results kept after reasoning (default: 10)
- `context_level`: How much of each candidate the LLM sees: `full` (up to 4000 bytes), `snippets` (600), or `signatures` (200) (default: "full")
- `reasoning_weight`: Weight of the reasoning rank vs the hybrid rank in RRF fusion (default: 2.0)
- `reasoning_effort`: Thinking budget: `low`, `medium`, `high`, `xhigh`, `max` (default: "low")

### [index]
Indexing behavior settings.

- `chunk_size`: Target size in characters for chunks of text and documentation files. Code is split by functions, classes and similar blocks instead (default: 2000)
- `chunk_overlap`: Overlap between chunks in characters (default: 100)
- `embeddings_batch_size`: Batch size for embedding generation (default: 16)
- `embeddings_max_tokens_per_batch`: Maximum tokens per embedding batch (default: 100000)
- `flush_frequency`: Save to disk after this many batches during indexing (default: 2)
- `require_git`: Require git repository for indexing (default: true)
- `mcp_index`: Run background indexing and a file watcher inside the MCP server; when false the server serves the existing index read-only (default: false)
- `quantization`: Compress vector indexes about 32x with RaBitQ. When false, IVF_HNSW_SQ compresses them about 4x (default: true)
- `contextual_descriptions`: Have an LLM describe each code chunk before it is embedded, so that plain-language queries match code better (Anthropic's Contextual Retrieval technique). Adds LLM calls to indexing (default: false)
- `contextual_model`: LLM model used for generating contextual descriptions (default: "openrouter:openai/gpt-4o-mini")
- `contextual_batch_size`: Number of chunks processed per batch during contextual enrichment (default: 10)

### [commits]

- `use_llm`: Generate rich AI descriptions of commit diffs during commit indexing (default: false)
- `co_authored_by`: List of co-authors appended as `Co-authored-by:` trailers to every commit message octocode creates (`octocode commit` and the `octocode release` commit), e.g. `["Alice <alice@example.com>"]` (default: `[]`). Add more per run with repeatable `--co-author "Name <email>"`; CLI entries are appended to the configured ones, duplicates dropped

## Command Line Configuration

```bash
# View current configuration
octocode config --show

# Set embedding models
octocode config --code-embedding-model "fastembed:sentence-transformers/all-MiniLM-L6-v2"
octocode config --text-embedding-model "fastembed:multilingual-e5-small"

# Set LLM model (provider:model format)
octocode config --model "anthropic:claude-sonnet-5-6"

# Save the GraphRAG file graph with the index, or stop saving it
octocode config --graphrag-enabled true
octocode config --graphrag-enabled false

# Set search limits (used only when the reranker is off; it is on by default)
octocode config --max-results 100
octocode config --similarity-threshold 0.3
```

## MCP Server Configuration

### Basic MCP Setup

```bash
# Start MCP server with default settings
octocode mcp --path /path/to/project

# Start with a custom HTTP bind address
# (there is no --port flag; --bind selects HTTP mode)
octocode mcp --path /path/to/project --bind "127.0.0.1:3001"

# Start with debug logging
octocode mcp --path /path/to/project --debug
```

### LSP Integration

```bash
# Enable LSP integration with Rust
octocode mcp --path /path/to/rust/project --with-lsp "rust-analyzer"

# Enable LSP integration with Python
octocode mcp --path /path/to/python/project --with-lsp "pylsp"

# Enable LSP integration with TypeScript
octocode mcp --path /path/to/ts/project --with-lsp "typescript-language-server --stdio"

# Custom LSP server with arguments
octocode mcp --path /path/to/project --with-lsp "custom-lsp --config config.json"
```

### MCP Configuration File

The project path, transport, debug logging, LSP, `--no-git`, `--multi` and `--auto` are command-line arguments. Models, search and indexing settings come from `config.toml`:

```toml
# Octocode configuration (config-templates/default.toml)
version = 4

[llm]
model = "openrouter:openai/gpt-4o-mini"
timeout = 120
max_tokens = 4000

[index]
chunk_size = 2000
chunk_overlap = 100
embeddings_batch_size = 16
require_git = true

[search]
max_results = 20
similarity_threshold = 0.65
output_format = "markdown"

[embedding]
code_model = "fastembed:jinaai/jina-embeddings-v2-base-code"
text_model = "fastembed:nomic-ai/nomic-embed-text-v1.5"

[graphrag]
enabled = false
use_llm = false
```

**Note**: MCP transport settings (bind address, debug mode, LSP integration) are controlled via command-line flags, not configuration file options.

### Claude Desktop Integration

Add to your Claude Desktop configuration file:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "octocode": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project"]
    },
    "octocode-with-lsp": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/your/project", "--with-lsp", "rust-analyzer"]
    }
  }
}
```

### Multiple Projects Setup

```json
{
  "mcpServers": {
    "octocode-rust": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/rust/project", "--with-lsp", "rust-analyzer"]
    },
    "octocode-python": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/python/project", "--with-lsp", "pylsp"]
    },
    "octocode-typescript": {
      "command": "octocode",
      "args": ["mcp", "--path", "/path/to/ts/project", "--with-lsp", "typescript-language-server --stdio"]
    }
  }
}
```

## Performance Tuning

`max_results` and `similarity_threshold` take effect only when the reranker is off. `chunk_size` affects text and documentation files, not code.

### For Speed
```toml
[embedding]
code_model = "fastembed:sentence-transformers/all-MiniLM-L6-v2"
text_model = "fastembed:multilingual-e5-small"

[index]
chunk_size = 1000
embeddings_batch_size = 64

[search]
max_results = 20
```

### For Quality
```toml
[embedding]
code_model = "huggingface:jinaai/jina-embeddings-v2-base-code"
text_model = "huggingface:sentence-transformers/all-mpnet-base-v2"

[index]
chunk_size = 2000

[search]
max_results = 50
similarity_threshold = 0.1
```

### For Large Codebases
```toml
[index]
chunk_size = 1500
embeddings_batch_size = 32

[search]
max_results = 30
similarity_threshold = 0.2

```
