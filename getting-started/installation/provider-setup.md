---
description: >-
  Comprehensive guide to configuring AI providers in BoxLang AI - from API keys
  to local deployment with Ollama.
icon: puzzle-piece
---

# Provider Setup & Configuration

This guide covers detailed setup instructions for all supported AI providers, helping you choose the right provider and configure it properly for your use case.

## 🎯 Quick Provider Comparison

| Provider        | Type    | Best For                       | Cost   | Speed   | Context |
| --------------- | ------- | ------------------------------ | ------ | ------- | ------- |
| **OpenAI**      | Cloud   | General purpose, GPT-5         | \$$$   | Fast    | 128K    |
| **Claude**      | Cloud   | Long context, analysis         | \$$$   | Fast    | 200K    |
| **Gemini**      | Cloud   | Google integration, multimodal | \$$    | Fast    | 1M      |
| **Ollama**      | Local   | Privacy, offline, free         | Free   | Medium  | Varies  |
| **Groq**        | Cloud   | Ultra-fast inference           | \$$    | Fastest | 32K     |
| **DeepSeek**    | Cloud   | Code, reasoning                | $      | Fast    | 64K     |
| **Cloudflare**  | Cloud   | Edge inference, open models    | $      | Fast    | Varies  |
| **HuggingFace** | Cloud   | Open-source models             | $      | Medium  | Varies  |
| **OpenRouter**  | Gateway | Access multiple models         | Varies | Fast    | Varies  |
| **Perplexity**  | Cloud   | Research, citations            | \$$    | Fast    | 8K      |
| **Cohere**      | Cloud   | Embeddings, multilingual       | \$$    | Fast    | 128K    |
| **Voyage**      | Cloud   | State-of-art embeddings        | \$$    | Fast    | N/A     |
| **Bedrock**     | Cloud   | AWS enterprise, multi-model    | \$$$   | Fast    | 200K    |
| **Docker Desktop** | Local   | Docker-managed models       | Free   | Fast    | Varies  |

### 💡 Recommendations by Use Case

* **General Chatbot**: OpenAI (GPT-4), Claude (Sonnet), Bedrock (Claude)
* **Long Documents**: Claude (200K context), Gemini (1M context), Bedrock (Claude)
* **Code Generation**: DeepSeek, OpenAI (GPT-4)
* **Fast Responses**: Groq, Gemini
* **Privacy/Offline**: Ollama (local), Docker Desktop (local)
* **Enterprise/AWS**: Bedrock (IAM auth, inference profiles)
* **Embeddings/RAG**: Voyage, Cohere, OpenAI
* **Research**: Perplexity (citations)
* **Cost-Effective**: Ollama (free), Docker Desktop (free), DeepSeek, Gemini
* **Multimodal**: Gemini, OpenAI (GPT-4), Bedrock (Claude)
* **Easy Local Setup**: Docker Desktop (managed), Ollama (native)

***

## 🔧 Configuration Basics

All providers are configured in your `boxlang.json` file:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "openai",
        "apiKey": "your-api-key-here",
        "defaultParams": {
          "model": "gpt-4",
          "temperature": 0.7
        }
      }
    }
  }
}
```

### Configuration Options Reference

| Setting         | Type   | Default    | Description                     |
| --------------- | ------ | ---------- | ------------------------------- |
| `provider`      | string | `"openai"` | Default AI provider             |
| `apiKey`        | string | `""`       | API key for the provider        |
| `chatURL`       | string | Auto       | Custom API endpoint URL         |
| `defaultParams` | struct | `{}`       | Default parameters for requests |
| `timeout`       | number | `90`       | Request timeout in seconds      |
| `returnFormat`  | string | `"single"` | Default return format           |
| `profiles`      | struct | `{}`       | Named provider, model, params and key combinations, see [Profiles](../../main-components/profiles.md) |
| `defaultProfile`| string | `""`       | Profile used when a call names no provider |
| `embeddings`    | struct | `{}`       | `defaultProvider`, `defaultModel`, `defaultApiKey` for `aiEmbed()` |

***

## ☁️ Cloud Providers

### 🟢 OpenAI (ChatGPT)

**Best for**: General purpose AI, content generation, code assistance

**Get API Key**: [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "openai",
        "apiKey": "sk-proj-...",
        "defaultParams": {
          "model": "gpt-4",
          "temperature": 0.7,
          "max_tokens": 2000
        }
      }
    }
  }
}
```

{% hint style="warning" %}
Model names, context sizes, and prices in this guide are examples and change often. Check each provider's documentation for the current list.
{% endhint %}

**Available Models**:

| Model           | Description           | Context | Best For                  |
| --------------- | --------------------- | ------- | ------------------------- |
| `gpt-5`         | Latest, most advanced | 128K    | Everything                |
| `gpt-4`         | Most capable          | 128K    | Complex tasks, reasoning  |
| `gpt-4-turbo`   | Faster, cheaper       | 128K    | Production apps           |
| `gpt-3.5-turbo` | Fast, affordable      | 16K     | Simple tasks, high volume |
| `gpt-4o`        | Optimized for chat    | 128K    | Conversational AI         |

**Pricing** (as of Dec 2024):

* GPT-5: \~$30/1M tokens input, \~$60/1M tokens output
* GPT-4: \~$10/1M tokens input, \~$30/1M tokens output
* GPT-4-Turbo: \~$5/1M tokens input, \~$15/1M tokens output
* GPT-3.5-Turbo: \~$0.50/1M tokens

**Usage Example**:

```javascript
// Use default configured provider
result = aiChat( "Explain quantum computing" )

// Override provider and model
result = aiChat(
    "Explain quantum computing",
    { model: "gpt-4-turbo" },
    { provider: "openai" }
)
```

***

### 🟣 Claude (Anthropic)

**Best for**: Long context analysis, detailed reasoning, safety-focused applications

**Get API Key**: [https://console.anthropic.com/](https://console.anthropic.com/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "claude",
        "apiKey": "sk-ant-...",
        "defaultParams": {
          "model": "claude-3-5-sonnet-20241022",
          "max_tokens": 4096
        }
      }
    }
  }
}
```

**Available Models**:

| Model                        | Description            | Context | Best For         |
| ---------------------------- | ---------------------- | ------- | ---------------- |
| `claude-3-5-opus-20241022`   | Most capable           | 200K    | Complex analysis |
| `claude-3-5-sonnet-20241022` | Balanced (recommended) | 200K    | General use      |
| `claude-3-5-haiku-20241022`  | Fastest, cheapest      | 200K    | High volume      |

**Pricing**:

* Opus: \~$15/1M input, \~$75/1M output
* Sonnet: \~$3/1M input, \~$15/1M output
* Haiku: \~$0.25/1M input, \~$1.25/1M output

**Special Features**:

* **200K context window** - Entire books in one request
* **Constitutional AI** - Enhanced safety and helpfulness
* **Vision support** - Image analysis capabilities

***

### 🔵 Gemini (Google)

**Best for**: Google integration, multimodal content, massive context windows

**Get API Key**: [https://makersuite.google.com/app/apikey](https://makersuite.google.com/app/apikey)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "gemini",
        "apiKey": "AIza...",
        "defaultParams": {
          "model": "gemini-2.0-flash"
        }
      }
    }
  }
}
```

**Available Models**:

| Model              | Description                   | Context | Best For      |
| ------------------ | ----------------------------- | ------- | ------------- |
| `gemini-2.0-flash` | Fast, efficient (recommended) | 1M      | General use   |
| `gemini-1.5-pro`   | Most capable                  | 2M      | Complex tasks |
| `gemini-1.5-flash` | Fast, affordable              | 1M      | High volume   |

**Special Features**:

* **1-2M context window** - Process entire codebases
* **Multimodal native** - Text, images, audio, video
* **Free tier available** - Great for development

***

### 🔸 Grok (xAI)

**Best for**: Real-time data, Twitter/X integration, conversational AI

**Get API Key**: [https://console.x.ai/](https://console.x.ai/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "grok",
        "apiKey": "xai-...",
        "defaultParams": {
          "model": "grok-2"
        }
      }
    }
  }
}
```

***

### 🤗 HuggingFace

**Best for**: Open-source models, community-driven, flexibility

**Get API Key**: [https://huggingface.co/settings/tokens](https://huggingface.co/settings/tokens)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "huggingface",
        "apiKey": "hf_...",
        "defaultParams": {
          "model": "Qwen/Qwen2.5-72B-Instruct"
        }
      }
    }
  }
}
```

**Popular Models**:

* `Qwen/Qwen2.5-72B-Instruct` - Powerful general-purpose model
* `meta-llama/Llama-3.1-8B-Instruct` - Meta's Llama model
* `mistralai/Mistral-7B-Instruct-v0.3` - Fast and efficient

***

### ⚡ Groq

**Best for**: Ultra-fast inference with LPU architecture

**Get API Key**: [https://console.groq.com/](https://console.groq.com/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "groq",
        "apiKey": "gsk_...",
        "defaultParams": {
          "model": "llama-3.1-70b-versatile"
        }
      }
    }
  }
}
```

**Special Features**:

* **Fastest inference** - Up to 500 tokens/second
* **LPU architecture** - Hardware-optimized for AI
* **Free tier** - Generous limits for testing

***

### 🔷 DeepSeek

**Best for**: Code generation, reasoning tasks, cost-effective

**Get API Key**: [https://platform.deepseek.com/](https://platform.deepseek.com/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "deepseek",
        "apiKey": "sk-...",
        "defaultParams": {
          "model": "deepseek-chat"
        }
      }
    }
  }
}
```

***

### ☁️ Cloudflare Workers AI

**Best for**: Open models (Llama, Qwen, GPT-OSS, and more) running on Cloudflare's global network

**Get API Key**: [https://dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) (create a token with the **Workers AI** permission)

**Account ID**: Required. Find it in the Cloudflare dashboard sidebar or under **Workers & Pages**. Provide it with the `accountId` option or the `CLOUDFLARE_ACCOUNT_ID` environment variable.

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "cloudflare",
        "apiKey": "${CLOUDFLARE_API_KEY}",
        "providers": {
          "cloudflare": {
            "options": {
              "accountId": "${CLOUDFLARE_ACCOUNT_ID}"
            }
          }
        }
      }
    }
  }
}
```

**Usage**:

```javascript
// Uses CLOUDFLARE_API_KEY and CLOUDFLARE_ACCOUNT_ID from the environment
answer = aiChat( "What is BoxLang?", {}, { provider: "cloudflare" } )

// Or pass the account ID directly and pick a model
answer = aiChat(
    "What is BoxLang?",
    { model: "@cf/meta/llama-3.3-70b-instruct-fp8-fast" },
    { provider: "cloudflare", accountId: "your-account-id" }
)

// Embeddings
vector = aiEmbed( "BoxLang is a modern JVM language", {}, { provider: "cloudflare" } )
```

**Default Models**:

* Chat: `@cf/openai/gpt-oss-20b`
* Embeddings: `@cf/baai/bge-base-en-v1.5`

Browse all models in the [Workers AI model catalog](https://developers.cloudflare.com/workers-ai/models/).

**Special Features**:

* **Chat, streaming, tool calling and embeddings** through the Workers AI OpenAI compatible API
* **Free daily allocation** on every Cloudflare account

***

### ⚖️ TypeSafe (decisions, 3.9.0)

The maker of the Jev decision models. Used with [`aiDecide()`](../../main-components/decisions/README.md), not chat.

```bash
export TYPESAFE_API_KEY="..."
```

```javascript
aiDecide().provider( "typesafe" ).yesNo( "isSpam", "Is this spam?" ).run( message )
```

### ⚖️ Novita (decisions, 3.9.0)

Jev (`jev-1.14`, the default, or `jev-1.13`) and `autotrust/jev-27b-vl`, which also reads images.

```bash
export NOVITA_API_KEY="..."
```

```javascript
aiDecide().provider( "novita" ).yesNo( "isSpam", "Is this spam?" ).run( message )
```

### 🟠 Mistral

**Best for**: European data residency, balanced performance/cost

**Get API Key**: [https://console.mistral.ai/](https://console.mistral.ai/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "mistral",
        "apiKey": "...",
        "defaultParams": {
          "model": "mistral-medium-latest"
        }
      }
    }
  }
}
```

**Available Models**:

* `mistral-large-latest` - Most capable
* `mistral-medium-latest` - Balanced
* `mistral-small-latest` - Fast, cost-effective

***

### 🌐 OpenRouter (Multi-Model Gateway)

**Best for**: Access multiple models through one API, cost optimization

**Get API Key**: [https://openrouter.ai/keys](https://openrouter.ai/keys)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "openrouter",
        "apiKey": "sk-or-...",
        "defaultParams": {
          "model": "openai/gpt-4"
        }
      }
    }
  }
}
```

**Special Features**:

* Access 100+ models through one API
* Automatic fallback if model unavailable
* Cost tracking across providers
* Free models available

***

### 🔎 Perplexity

**Best for**: Research, factual accuracy, citations

**Get API Key**: [https://www.perplexity.ai/settings/api](https://www.perplexity.ai/settings/api)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "perplexity",
        "apiKey": "pplx-...",
        "defaultParams": {
          "model": "llama-3.1-sonar-large-128k-online"
        }
      }
    }
  }
}
```

**Special Features**:

* Real-time web search integration
* Automatic source citations
* Fact-checked responses

***

### 🧡 Cohere

**Best for**: Embeddings, multilingual support, RAG applications

**Get API Key**: [https://dashboard.cohere.com/api-keys](https://dashboard.cohere.com/api-keys)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "cohere",
        "apiKey": "...",
        "defaultParams": {
          "model": "command-r-plus"
        }
      }
    }
  }
}
```

**Special Features**:

* Best-in-class embeddings for RAG
* Native multilingual support (100+ languages)
* Tool use and structured output

***

### 🚀 Voyage

**Best for**: State-of-the-art embeddings optimized for RAG

**Get API Key**: [https://dash.voyageai.com/](https://dash.voyageai.com/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "embeddingProvider": "voyage",
        "embeddingApiKey": "pa-...",
        "embeddingModel": "voyage-3"
      }
    }
  }
}
```

**Note**: Voyage is embedding-only (use with `aiEmbed()` or vector memory)

***

### 🟠 AWS Bedrock

**Best for**: Enterprise AWS deployments with Claude, Titan, Llama, and Mistral models

**Get Started**: [AWS Bedrock Console](https://console.aws.amazon.com/bedrock/)

**Configuration**:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "bedrock",
        "apiKey": "AWS_ACCESS_KEY_ID:AWS_SECRET_ACCESS_KEY",
        "defaultParams": {
          "model": "anthropic.claude-3-5-sonnet-20241022-v2:0"
        },
        "providerOptions": {
          "region": "us-east-1"
        }
      }
    }
  }
}
```

**Environment Variables**:

```bash
export AWS_ACCESS_KEY_ID="your-access-key"
export AWS_SECRET_ACCESS_KEY="your-secret-key"
export AWS_REGION="us-east-1"
```

**Bearer-Token Auth** (simplest option — no SigV4 signing required):

```bash
export AWS_BEARER_TOKEN_BEDROCK="your-bearer-token"
```

```javascript
result = aiChat( provider: "bedrock", messages: "Hello!", options: {
    providerOptions: { region: "us-east-1", bearerToken: "..." }
} )
```

Bearer-token auth is opt-in only — it is never inferred from a plain `apiKey`, so a Bedrock `apiKey` value continues to mean AWS access/secret keys unless `bearerToken`/`AWS_BEARER_TOKEN_BEDROCK` is explicitly set.

**Default Credential Chain**: with no explicit `apiKey`/`bearerToken`, Bedrock resolves credentials in order — explicit → environment (`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`) → ECS/EKS container credentials (including EKS Pod Identity's rotating token file) → EC2 IMDSv2. Resolved credentials are cached (expiry-aware) with a short negative cache, so a host with no metadata service doesn't re-pay the timeout on every call.

**Example Usage**:

```javascript
// Basic chat
result = aiChat( provider: "bedrock", messages: "Hello!" )

// With inference profiles
result = aiChat(
    provider: "bedrock",
    messages: "Analyze this data",
    options: {
        providerOptions: {
            inferenceProfileArn: "arn:aws:bedrock:us-east-1:123456789012:inference-profile/my-profile"
        }
    }
)

// Streaming support
aiChatStream(
    provider: "bedrock",
    messages: "Tell me a story",
    onChunk: ( chunk ) => writeOutput( chunk.content )
)
```

**Available Models**:
- Claude: `anthropic.claude-3-5-sonnet-20241022-v2:0`, `anthropic.claude-3-opus-20240229`
- Titan: `amazon.titan-text-premier-v1:0`
- Llama: `meta.llama3-3-70b-instruct-v1:0`
- Mistral: `mistral.mistral-large-2407-v1:0`

**Special Features**:
* ✅ **Full streaming support** (v2.1.0+)
* ✅ **Tool use** for Claude-on-Bedrock, including batched HITL approvals (v3.4.0+)
* ✅ **Bearer-token auth** as an alternative to SigV4 signing (v3.4.0+)
* ✅ **Guardrails** and `x-amzn-bedrock-*` header passthrough (v3.4.0+)
* ✅ **Inference profiles** for cost optimization
* ✅ **IAM-based authentication** for enterprise security, including the full default credential chain
* ✅ **Cross-region inference** for global deployments
* ✅ **All model families**: Claude, Titan, Llama, Mistral, Cohere (embeddings)

**Known limitation**: Cohere-on-Bedrock chat is response-side only as of 3.4.0 — replies are parsed correctly, but the request transform still sends Cohere a Claude-shaped body, so Cohere-on-Bedrock chat is not yet functional end to end. Cohere/Titan-v2 **embeddings** on Bedrock are unaffected.

***

### 🐳 Docker Desktop AI Models

**Best for**: Local AI with Docker Desktop's built-in model support

**Get Started**: [Docker Desktop AI](https://docs.docker.com/desktop/features/ai/)

**Prerequisites**:
- Docker Desktop 4.36+ with AI features enabled
- Models available through Docker Desktop AI catalog

**Configuration**:

```javascript
// Docker Desktop models use OpenAI-compatible API
{
  "modules": {
    "bxai": {
      "settings": {
        "providers": {
          "docker-llama": {
            "params": {
              "model": "llama-3.2-1b"
            },
            "options": {
              "baseURL": "http://localhost:11435/v1"
            }
          },
          "docker-phi": {
            "params": {
              "model": "phi-4"
            },
            "options": {
              "baseURL": "http://localhost:11435/v1"
            }
          }
        }
      }
    }
  }
}
```

**Example Usage**:

```javascript
// Use Docker Desktop models
result = aiChat(
    provider: "docker-llama",
    messages: "What is BoxLang?"
)

// Stream responses
aiChatStream(
    provider: "docker-phi",
    messages: "Explain AI",
    onChunk: ( chunk ) => writeOutput( chunk.content )
)
```

**Available Models**:

* Meta Llama 3.2 (1B, 3B)
* Microsoft Phi-4
* Other models from Docker AI catalog

**Special Features**:

* ✅ **Zero configuration** - Models managed by Docker Desktop
* ✅ **No API keys required** - Local authentication
* ✅ **OpenAI-compatible** - Works with existing code
* ✅ **Easy model switching** - Managed through Docker Desktop UI
* ✅ **Privacy-first** - All processing local

***

## 🦙 Local AI with Ollama

**Perfect for privacy, offline use, and zero API costs!**

### Why Ollama?

* ✅ **100% Free** - No API costs ever
* ✅ **Privacy** - Data never leaves your machine
* ✅ **Offline** - Works without internet
* ✅ **No Rate Limits** - Use as much as you want
* ✅ **Fast** - Low latency on local hardware

### Installation Methods

#### Option 1: Native Installation

**macOS**:

```bash
brew install ollama
```

**Linux**:

```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

**Windows**: Download installer from [https://ollama.ai](https://ollama.ai)

#### Option 2: Docker (Recommended for Production)

For production deployments or easier setup, use the included Docker Compose configuration:

##### 📋 Quick Start

```bash
docker compose -f docker-compose-ollama.yml up -d
```

This starts:

* **Ollama Server** on `http://localhost:11434`
* **Web UI** on `http://localhost:3000`

##### 🎯 What's Included

The Docker setup provides:

* ✅ **Ollama LLM Server** - Fully configured and ready to use
* ✅ **Web UI** - Browser-based interface for testing and management
* ✅ **Pre-loaded Models** - Automatically pulls `qwen3:0.6b`, `gemma3`, and `nomic-embed-text`
* ✅ **Health Checks** - Automatic monitoring and restart capabilities
* ✅ **Persistent Storage** - Data stored locally in `./.ollama` directory
* ✅ **Production Ready** - Configured with proper restart policies

##### 📊 Managing the Service

```bash
# View logs
docker compose -f docker-compose-ollama.yml logs -f

# Restart services
docker compose -f docker-compose-ollama.yml restart

# Check status
docker compose -f docker-compose-ollama.yml ps
```

##### 🌐 Accessing the Web UI

Open your browser to `http://localhost:3000` and login with:

* **Email**: `admin@boxlang.io` (default)
* **Password**: `rocks` (default)

**⚠️ Change these credentials before production use!**

##### 🔐 Persistent Storage

All Ollama and Web UI data (models, chat history, configurations) is stored in `./.ollama`:

```bash
.ollama/
├── server/     # Ollama model data
└── webui/      # Web UI data and settings
```

**Important**: Add `.ollama/` to your `.gitignore` to avoid committing large model files.

##### ⚙️ Before Deploying to Production

Update these settings in `docker-compose-ollama.yml`:

1. **Change Default Credentials** — set strong `WEBUI_ADMIN_USER`/`WEBUI_ADMIN_PASS` (or `WEBUI_EMAIL`/`WEBUI_PASSWORD`) values, ideally via Docker secrets or an env file rather than committed to the compose file.
2. **Choose Production Models** — update the `ollama pull` lines in the `command:` block to the models you actually need.
3. **Add Resource Limits** (recommended):

   ```yaml
   deploy:
     resources:
       limits:
         memory: 8g
         cpus: '4.0'
   ```
4. **SSL/TLS** - Use a reverse proxy (nginx/traefik) for HTTPS.

See the comments in `docker-compose-ollama.yml` for complete production setup notes.

### Pull and Configure Models

```bash
# Recommended general model
ollama pull llama3.2

# Smaller/faster options
ollama pull llama3.2:1b      # 1B parameters, very fast
ollama pull phi3             # Microsoft's efficient model

# Code-focused
ollama pull codellama
ollama pull deepseek-coder

# High quality
ollama pull mistral
ollama pull qwen2.5
```

### BoxLang Configuration

#### Basic Configuration

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "ollama",
        "chatURL": "http://localhost:11434",
        "defaultParams": {
          "model": "llama3.2"
        }
      }
    }
  }
}
```

**Note**: Ollama doesn't require an API key for local use.

#### Custom Ollama Server URL (v2.1.0+)

If you're running Ollama on a custom port, remote server, or Docker container with custom configuration, use the predefined providers approach:

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "ollama",
        "providers": {
          "ollama": {
            "params": {
              "model": "llama3.2"
            },
            "options": {
              "baseURL": "http://my-ollama-server:11434"
            }
          },
          "ollama-docker": {
            "params": {
              "model": "qwen2.5:0.5b-instruct"
            },
            "options": {
              "baseURL": "http://192.168.1.100:11434"
            }
          }
        }
      }
    }
  }
}
```

Now you can use different Ollama instances:

```javascript
// Uses my-ollama-server:11434
result = aiChat( "Hello", { provider: "ollama" } )

// Uses Docker container at 192.168.1.100
result = aiChat( "Hello", { provider: "ollama-docker" } )
```

**💡 Benefits:**

- Configure once, use everywhere
- Easy to switch between local/remote Ollama instances
- No need to pass baseURL in every `aiModel()` or `aiChat()` call

**📖 See** [**Predefined Providers Configuration**](./#-predefined-providers-v210) for more details.

### Verify Installation

```bash
# Check Ollama is running
ollama list

# Test a model
ollama run llama3.2 "Hello!"

# Check from BoxLang
curl http://localhost:11434/api/tags
```

### Model Selection Guide

| Model         | Size | Speed | Quality | Use Case                  |
| ------------- | ---- | ----- | ------- | ------------------------- |
| `llama3.2:1b` | 1GB  | ⚡⚡⚡   | ⭐⭐      | Quick responses, testing  |
| `llama3.2`    | 3GB  | ⚡⚡    | ⭐⭐⭐     | General use (recommended) |
| `phi3`        | 2GB  | ⚡⚡⚡   | ⭐⭐⭐     | Balanced quality/speed    |
| `mistral`     | 4GB  | ⚡⚡    | ⭐⭐⭐⭐    | High quality responses    |
| `codellama`   | 4GB  | ⚡⚡    | ⭐⭐⭐⭐    | Code generation           |
| `qwen2.5:7b`  | 5GB  | ⚡     | ⭐⭐⭐⭐⭐   | Best quality (slower)     |

### Hardware Requirements

* **Minimum**: 8GB RAM, 4GB disk space
* **Recommended**: 16GB RAM, 10GB disk space
* **Optimal**: 32GB RAM, GPU (NVIDIA/AMD)

***

## 🔐 Environment Variables

Use environment variables to keep API keys out of config files:

### In boxlang.json

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "provider": "openai",
        "apiKey": "${OPENAI_API_KEY}"
      }
    }
  }
}
```

### Set Environment Variables

**macOS/Linux**:

```bash
export OPENAI_API_KEY="sk-..."
export CLAUDE_API_KEY="sk-ant-..."
export GEMINI_API_KEY="AIza..."
export BRAVE_API_KEY="..."
export GOOGLE_SEARCH_ENGINE_ID="..."
export TAVILY_API_KEY="..."
export EXA_API_KEY="..."
```

**Windows**:

```cmd
set OPENAI_API_KEY=sk-...
set CLAUDE_API_KEY=sk-ant-...
```

### Auto-Detection

**Convention:** By default, BoxLang AI automatically detects environment variables following the pattern `{PROVIDER_NAME}_API_KEY`. This means you don't need to explicitly configure API keys in `boxlang.json` if you set the appropriate environment variable.

For example:

* Setting `OPENAI_API_KEY` allows you to use OpenAI without configuration
* Setting `CLAUDE_API_KEY` allows you to use Claude without configuration
* And so on for all providers

**Automatically detected environment variables:**

* `OPENAI_API_KEY`
* `CLAUDE_API_KEY`
* `ANTHROPIC_API_KEY` (alternative for Claude)
* `GEMINI_API_KEY`
* `GOOGLE_API_KEY` (alternative for Gemini)
* `GROQ_API_KEY`
* `DEEPSEEK_API_KEY`
* `CLOUDFLARE_API_KEY` (also set `CLOUDFLARE_ACCOUNT_ID`)
* `HUGGINGFACE_API_KEY`
* `HF_TOKEN` (alternative for HuggingFace)
* `MISTRAL_API_KEY`
* `PERPLEXITY_API_KEY`
* `COHERE_API_KEY`
* `VOYAGE_API_KEY`
* `BRAVE_API_KEY` (Web Search provider)
* `TAVILY_API_KEY` (Web Search provider)
* `EXA_API_KEY` (Web Search provider)

### Web Search Provider Notes

Web search providers use the same API key resolution pattern (module config, then environment variables):

- `brave` uses `BRAVE_API_KEY`
- `google` uses `GOOGLE_API_KEY` and `GOOGLE_SEARCH_ENGINE_ID`
- `tavily` uses `TAVILY_API_KEY`
- `exa` uses `EXA_API_KEY`

See [Web Search Providers](../../main-components/web-search/providers.md) for full configuration and options.

***

## 🔄 Multiple Providers

Use different providers for different tasks:

```javascript
// Use OpenAI for general chat
chatResult = aiChat(
    "Explain AI",
    {},
    { provider: "openai", apiKey: getSystemSetting( "OPENAI_API_KEY" ) }
)

// Use Claude for deep analysis
analysisResult = aiChat(
    "Analyze this report: ${report}",
    { max_tokens: 8000 },
    { provider: "claude" }
)

// Use Ollama for privacy-sensitive data
privateResult = aiChat(
    "Process: ${sensitiveData}",
    {},
    { provider: "ollama" }
)

// Use Groq for fast responses
quickResult = aiChat(
    "Quick question",
    {},
    { provider: "groq" }
)
```

**Tip**: if you switch between the same few setups, name them once as [profiles](../../main-components/profiles.md) (`fast`, `planner`) and use `{ profile: "fast" }`.

### Provider Services

Create reusable service instances:

```javascript
// Create services with default config
openaiService = aiService( "openai" )
claudeService = aiService( "claude" )
ollamaService = aiService( "ollama" )

// Or with custom configuration options (v2.1.0+)
openaiService = aiService( "openai", {
    apiKey: "sk-custom-key",
    timeout: 120,
    logResponse: true
})

ollamaService = aiService( "ollama", {
    baseURL: "http://my-ollama-server:11434"
})

// Use them in your application
generalChat = openaiService.invoke( request )
deepAnalysis = claudeService.invoke( complexRequest )
privateProcessing = ollamaService.invoke( sensitiveRequest )
```

***

## 🔧 Troubleshooting

### ❌ "No API key provided"

**Solution**: Set API key in config or pass directly

```javascript
// Option 1: Set in boxlang.json
{
  "modules": {
    "bxai": {
      "settings": {
        "apiKey": "your-key"
      }
    }
  }
}

// Option 2: Pass in request
answer = aiChat( "Hello", {}, { apiKey: "your-key" } )

// Option 3: Use environment variable
export OPENAI_API_KEY="sk-..."
```

### ⏱️ "Connection timeout"

**Solution**: Increase timeout setting

```json
{
  "modules": {
    "bxai": {
      "settings": {
        "timeout": 60
      }
    }
  }
}
```

### 🔌 "Connection refused" (Ollama)

**Check if Ollama is running**:

```bash
# Start Ollama
ollama serve

# Or check if running
curl http://localhost:11434/api/tags

# For Docker
docker compose -f docker-compose-ollama.yml ps
```

### 🚫 "Model not found"

**Solution**: Pull the model first (Ollama)

```bash
# List available models
ollama list

# Pull missing model
ollama pull llama3.2
```

### 💰 "Rate limit exceeded"

**Solutions**:

* Upgrade to paid tier
* Implement request caching
* Use different provider for high-volume tasks
* Switch to Ollama (no limits)

### 🔑 "Invalid API key"

**Verify**:

* Key is complete and not truncated
* Key is for correct provider
* Key has not expired
* Account has credits/subscription

***

## 🚀 Next Steps

* [**Installation Guide**](./) - Install the BoxLang AI module
* [**Quick Start**](../quickstart.md) - Your first AI conversation
* [**Basic Chatting**](../../main-components/chatting/basic-chatting.md) - Learn the fundamentals
* [**Advanced Features**](../../main-components/chatting/advanced-chatting.md) - Tools, streaming, multimodal

***

## 💡 Tips for Production

1. **Use environment variables** for API keys (never commit to git)
2. **Set appropriate timeouts** based on your use case
3. **Implement retry logic** for transient errors
4. **Monitor costs** with provider dashboards
5. **Use Ollama** for development/testing to save costs
6. **Cache responses** when possible to reduce API calls
7. **Choose right model** for each task (don't always use most expensive)
8. **Rate limit your application** to avoid provider rate limits
