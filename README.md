# TFCC AI Settings & Prompt Manager - Pure HTML/JavaScript

A standalone, browser-based AI configuration and prompt interface for TFCC's AIKit system. Built to work with the same providers and settings as TFCC's AIKit infrastructure.

## Features

- **AIKit-Compatible Provider Support**: OpenAI (GPT), Anthropic (Claude), Google (Gemini), Ollama (local)
- **Model Discovery**: Automatically fetch and display available models from providers
- **Fallback Models**: Uses AIKit's default model list when discovery fails
- **Generation Settings**: Configure temperature and max tokens
- **Secure Local Storage**: API keys stored in browser localStorage
- **Two-Box Interface**: Separate prompt and response textareas
- **No Dependencies**: Pure HTML, CSS, and JavaScript
- **Cross-Platform**: Works on any modern browser

## Quick Start

1. Download `tfcc-ai-settings.html`
2. Open it in any modern web browser
3. Select your AI provider
4. Enter your API key (if required)
5. Click "Fetch Models" to discover available models
6. Select a model and configure generation settings
7. Click "Save Settings"
8. Switch to Prompt & Response tab and start using AI

## Supported Providers

### Cloud Providers (Require API Key)

| Provider | Base URL | AIKit Label |
|----------|----------|-------------|
| OpenAI | https://api.openai.com/v1 | OpenAI (GPT) |
| Anthropic | https://api.anthropic.com/v1 | Anthropic (Claude) |
| Google Gemini | https://generativelanguage.googleapis.com/v1beta | Google (Gemini) |

### Local Providers (No API Key)

| Provider | Base URL | AIKit Label |
|----------|----------|-------------|
| Ollama | http://localhost:11434 | Ollama (local) |

## Configuration

### OpenAI (GPT)

1. Get an API key from https://platform.openai.com/api-keys
2. Select "OpenAI (GPT)" from the provider dropdown
3. Paste your API key
4. Click "Fetch Models" to see available models
5. Configure temperature (0.0-2.0) and max tokens
6. Select a model and save

**Default Models**: gpt-4.1-mini, gpt-4o, gpt-4o-mini

### Anthropic (Claude)

1. Get an API key from https://console.anthropic.com/
2. Select "Anthropic (Claude)" from the provider dropdown
3. Paste your API key
4. Click "Fetch Models" to see available models
5. Configure temperature and max tokens
6. Select a model and save

**Default Models**: claude-sonnet-5-5, claude-haiku-5-5, claude-opus-5-5

### Google (Gemini)

1. Get an API key from https://makersuite.google.com/app/apikey
2. Select "Google (Gemini)" from the provider dropdown
3. Paste your API key
4. Click "Fetch Models" to see available models
5. Configure temperature and max tokens
6. Select a model and save

**Default Models**: gemini-2.5-flash, gemini-2.5-pro

### Ollama (Local)

1. Install Ollama from https://ollama.ai/
2. Pull a model: `ollama pull llama3.1`
3. Start Ollama server: `ollama serve`
4. Select "Ollama (local)" from the provider dropdown
5. The base URL should be pre-filled to `http://localhost:11434`
6. Click "Fetch Models" to see your installed models
7. Configure temperature and max tokens
8. Select a model and save

**Default Models**: llama3.1, qwen2.5

## Usage

### Settings Tab

The Settings tab is where you configure your AI provider:

1. **Provider Selection**: Choose from OpenAI, Anthropic, Gemini, or Ollama
2. **API Key**: Enter your API key (not required for Ollama)
3. **Custom Base URL**: Override the default URL (required for Ollama)
4. **Model Selection**: Choose a model from the dropdown or fetch available models
5. **Temperature**: Control randomness (0.0 = focused, 2.0 = creative)
6. **Max Tokens**: Set maximum response length
7. **Save Settings**: Persist configuration to browser localStorage
8. **Clear All**: Remove all saved settings

### Prompt & Response Tab

The Prompt & Response tab lets you interact with AI:

1. Type your prompt in the "Your Prompt" textarea
2. Click "Send to AI" to submit
3. The AI response will appear in the "AI Response" textarea
4. Use "Clear" to clear your prompt
5. Use "Copy Response" to copy the AI's response to clipboard
6. Each prompt/response is independent (no conversation history)

## Generation Settings

### Temperature

- **0.0-0.3**: Very focused, deterministic outputs
- **0.4-0.7**: Balanced creativity and focus (default: 0.4)
- **0.8-1.0**: More creative, varied outputs
- **1.1-2.0**: Highly creative, less predictable

### Max Tokens

- Controls the maximum length of the AI response
- Default: 4096 tokens
- Range: 1 to 32000 tokens
- Higher values allow longer responses but may be slower

## AIKit Compatibility

This HTML interface is designed to be compatible with TFCC's AIKit system:

- **Provider IDs**: Uses the same provider IDs as AIKit (openai, anthropic, gemini, ollama)
- **Default Models**: Uses AIKit's FALLBACK_MODELS list
- **Base URLs**: Matches AIKit's default configuration
- **Generation Settings**: Follows AIKit's config structure

## Security

- **API Keys**: Stored only in browser localStorage. Never transmitted except to the selected AI provider.
- **No Data Collection**: This tool does not collect, store, or transmit any data beyond what's necessary for AI API calls.
- **Local Providers**: When using Ollama, all requests stay on your machine.
- **HTTPS Required**: Cloud providers require HTTPS for security. Ollama can use HTTP on localhost.

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Full support

## Limitations

- **CORS**: Some providers may have CORS restrictions. If you encounter CORS errors, you may need to use a browser extension to disable CORS for testing.
- **Rate Limits**: Subject to your provider's rate limits and pricing.
- **Browser Storage**: Settings are stored per browser. Clearing browser data will remove your configuration.
- **No Tool Calling**: This interface supports basic text completion only (not AIKit's tool calling system).

## Troubleshooting

### "Failed to fetch models"

- Check that your API key is correct
- Verify the base URL is correct (especially for Ollama)
- Ensure your local provider server is running
- The tool will fall back to default models if fetching fails

### CORS Errors

- Some providers block browser-based requests for security
- For Ollama, ensure CORS is enabled on the server
- For testing, you may need to use a CORS-disabling browser extension

### "HTTP 401 Unauthorized"

- Your API key is invalid or expired
- Check your API key in the provider's dashboard

### "HTTP 429 Too Many Requests"

- You've hit the provider's rate limit
- Wait a moment and try again
- Check your provider's rate limit settings

## Integration with TFCC

While this is a standalone HTML tool, it uses the same configuration structure as TFCC's AIKit:

- Settings can be manually transferred between this tool and TFCC
- Provider IDs and model names match AIKit's expectations
- Base URLs are compatible with AIKit's provider system

To use these settings in TFCC:

1. Configure your provider in this HTML tool
2. Note the provider ID, model, and API key
3. Configure the same in TFCC's AIKit settings

## File Structure

```
tfcc-ai-settings.html - Single self-contained file with HTML, CSS, and JavaScript
README.md - This documentation file
```

## Customization

The code is straightforward to modify:

- **Add new providers**: Add to the `PROVIDERS` object in the JavaScript
- **Change styling**: Modify the CSS variables in the `:root` selector
- **Add features**: Extend the JavaScript with additional functionality
- **Change UI**: Modify the HTML structure

## License

This is a standalone tool designed for TFCC. Feel free to use and modify as needed.

## Support

For issues with:
- **This tool**: Check the browser console for error messages
- **API keys**: Contact your AI provider's support
- **Ollama**: Check Ollama documentation at https://ollama.ai/
- **TFCC AIKit**: Refer to TFCC documentation
