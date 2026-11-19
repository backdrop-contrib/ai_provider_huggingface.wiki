## AI Provider Hugging Face

Connect Backdrop’s AI features to models hosted by Hugging Face. Use the shared Inference Router or a Dedicated Inference Endpoint that you manage. Use it for chat, text generation, and search embeddings. Some chat models can also analyze images or call tools.

## Set up

1. Install and enable the provider module. Backdrop CMS 1.x, PHP 8.2 or later, and the AI module, plus the Key module.
2. Create a Hugging Face access token and save it as an authentication key in Backdrop. Manage keys at `admin/config/system/keys`. [API credentials](https://huggingface.co/settings/tokens)
3. Open **AI settings** at `admin/config/ai/settings`, enable the provider, select your authentication key, and save.
4. Leave **Base URL / Inference Endpoint** at the router default or enter the URL of your dedicated deployment, including `/v1`.

## Try it

Try a short chat prompt with a model from the router. For semantic search, choose a model from the embeddings list. Use **Default models** at `admin/config/ai/settings/defaults` when the feature uses site-wide choices.

## Supported operations

| Operation | Supported | Notes |
|---|---|---|
| Chat | Yes | Streaming supported. JSON mode and JSON schema responses supported. |
| Completions | Yes | Sent as a single chat message; uses the chat endpoint. |
| Tool calling | Yes | Models the router catalog marks `supports_tools` on a live provider. |
| Thinking | Manual | The catalog has no reasoning flag; assign models on the Model capabilities page. |
| Embeddings | Yes | Router: the `hf-inference` feature-extraction pipeline. Dedicated endpoints: `/v1/embeddings`. |
| Vision | Yes | Models the router catalog lists with image input. |
| Image generation | No | |
| Moderation | No | |
| Speech-to-text | No | |

Nothing is hardcoded. Chat models and their tool/vision flags come from the
router catalog (`/v1/models`, which is public). Embedding models are the
most-downloaded `feature-extraction` models that `hf-inference` serves, from the
Hub API. Custom models are offered for chat and embeddings. Adjust any of this
on the Model capabilities page.

## Settings

The provider settings at `admin/config/ai/settings` add:

- **Base URL / Inference Endpoint** — defaults to the serverless router
  `https://router.huggingface.co/v1`. Set it to a Dedicated Endpoint URL
  (`https://xxxx.endpoints.huggingface.cloud/v1`) to use your own deployment.
- **Custom / Additional Models** — one model ID per line (or `alias=model_id`),
  added to the models discovered from the catalog.

## Troubleshooting

- If a model is missing, check that Hugging Face currently serves it. Add IDs or aliases under **Custom / Additional Models** as needed.
- If a custom model is missing from a vision, tools, or thinking selector, review its assignment in **Model capabilities**.
- If a dedicated deployment responds but rejects embedding requests, check that the deployment serves `/v1/embeddings`. The shared router uses the separate feature-extraction route.

When reporting a problem, include the module version, operation, model ID, and error message. Remove credentials from logs before sharing. [Issue queue](https://github.com/backdrop-contrib/ai_provider_huggingface/issues)
