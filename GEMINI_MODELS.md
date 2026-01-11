# Gemini Model Overview for ADK (January 2026 Update)

ADK supports the latest Gemini models with diverse capabilities, ranging from high-efficiency lightning-fast models to massive context-aware reasoning engines.

## Model Capabilities

| Model | Description | Input Types | Best For |
|-------|-------------|-------------|----------|
| **gemini-3-pro-preview** | Flagship model with advanced reasoning and 1M+ context window | Audio, Image, Video, Text | Complex reasoning, large codebase analysis, long-form content generation |
| **gemini-3-flash-preview** | Balanced frontier intelligence with superior search grounding | Audio, Image, Video, Text | High-performance agentic workflows, real-time multimodal apps |
| **gemini-3-pro-image** | Optimized for native image generation and contextual editing | Image, Text | Visual asset creation, image-to-image editing, design agents |
| **gemini-2.5-pro** | High-fidelity reasoning with adaptive thinking capabilities | Audio, Image, Video, Text | Structured data extraction, deep code debugging |
| **gemini-flash-lite-latest**| Most efficient model for high-volume basic tasks | Audio, Image, Video, Text | Simple categorization, data cleaning, low-latency chatbots |
| **gemini-2.5-flash** | Cost-effective high performance with 1M context | Audio, Image, Video, Text | Standard production tasks, RAG applications |
| **gemini-2.5-flash-lite**| Efficient model for high-volume basic tasks | Audio, Image, Video, Text | Simple categorization, data cleaning, low-latency chatbots |

## Pricing (Pay-as-you-go)

| Model | Input Price (per 1M tokens) | Output Price (per 1M tokens) | Context Window |
|-------|-----------------------------|------------------------------|----------------|
| **gemini-3-pro-preview** | $2.00 (<128K) / $4.00 (>128K) | $12.00 (<128K) / $24.00 (>128K)| 1M (Up to 2M) |
| **gemini-3-flash-preview**| $0.15 | $0.60 | 1M |
| **gemini-2.5-flash**| $0.15 | $0.60 | 1M |
| **gemini-2.5-flash-lite**| $0.10 | $0.40 | 1M |
| **gemini-flash-lite-latest**| $0.10 | $0.40 | 1M |

*Note: Pricing for Gemini 3 Pro varies based on context length. Images are typically priced at a flat token rate (~560 tokens per image).*

## Key Features for 2026

- **Massive Context**: Gemini 3 Pro supports up to 2 million tokens in enterprise configurations, allowing you to process entire codebases or hundreds of documents in one go.
- **Multimodal Native**: All models in the 3.0 and 2.5 series are multimodal from the ground up, supporting native audio, image, and video processing.
- **Agentic Optimization**: Models like `gemini-3-flash` are specifically tuned for low-latency tool-calling and autonomous agent workflows.
- **Deep Think Mode**: An enhanced reasoning mode available for Gemini 3 models for extremely complex logical tasks.

## Token Information

- **Size**: 1 token ≈ 4 characters or 0.75 words.
- **Context Handling**: Pricing is tiered; utilizing very large context windows (>128K) often incurs a higher token rate.
- **Multimodal Tokens**: Images, Video (per frame), and Audio (per second) are converted into token equivalents for billing.

## Model Selection Guidelines

1. **For Agentic Workflows**: Use `gemini-3-flash` for the best balance of speed and tool-calling accuracy.
2. **For Massive Data Analysis**: Use `gemini-3-pro` to leverage the 1M+ context window.
3. **For Cost-Sensitive Scale**: Use `gemini-2.5-flash-lite` or `gemini-flash-lite-latest`.
4. **For Design Tasks**: Integrate `gemini-3-pro-image` (Nano Banana) for native image manipulation.

## Additional Resources

- [Official Gemini API Pricing](https://ai.google.dev/pricing)
- [Gemini Model Documentation](https://ai.google.dev/gemini-api/docs/models)
- [ADK GitHub Repository](https://github.com/google/adk)
