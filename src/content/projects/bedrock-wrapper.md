---
id: bedrock-wrapper
name: bedrock-wrapper
slug: bedrock-wrapper
tagline: >-
  Bedrock Wrapper is an npm package that simplifies the integration of existing
  OpenAI-compatible API objects with AWS Bedrock's serverless inference LLMs.…
taglineFull: "Bedrock Wrapper is an npm package that simplifies the integration of existing OpenAI-compatible API objects with AWS Bedrock's serverless inference LLMs. Follow the steps below to integrate into your own application, or alternativly use the \U0001F500 Bedrock Proxy Endpoint project to spin up your own custom OpenAI server endpoint for even easier inference (using the standard baseUrl, and apiKey params)."
description:
  short: >-
    npm package that adapts OpenAI-compatible API objects to AWS Bedrock
    serverless inference LLMs.
  long: >-
    Bedrock Wrapper is an npm package that simplifies the integration of
    existing OpenAI-compatible API objects with AWS Bedrock's serverless
    inference LLMs. It takes an `awsCreds` object and an OpenAI chat completions
    object, with messages in OpenAI's role/content format, and returns either a
    streamed or an unstreamed response. Requests use the Invoke API by default
    and can switch to Bedrock's Converse API with `useConverseAPI: true`; models
    that only support Converse use it automatically. The supported model list
    covers Claude, Nova, GPT, Mistral, Qwen, DeepSeek, Gemma, Kimi, Grok and
    others, and can be read programmatically with
    `listBedrockWrapperSupportedModels`. It also handles thinking models with
    optional reasoning output, base64 or URL image input on models with image
    support, stop sequences, and model-specific parameter restrictions. The
    companion Bedrock Proxy Endpoint project spins up a custom OpenAI server
    endpoint using the standard `baseUrl` and `apiKey` params.
banner:
  src: >-
    https://raw.githubusercontent.com/jparkerweb/bedrock-wrapper/refs/heads/main/docs/bedrock-wrapper.jpg
  alt: bedrock-wrapper banner
  source: repo
topics:
  - aws
  - bedrock
  - inference
  - llm
  - openai-api
  - proxy
  - serverless
  - wrapper
  - equill-library
category: library
theme: infra
primaryLanguage: JavaScript
languages:
  - name: JavaScript
    percent: 100
stars: 8
links:
  repo: 'https://github.com/jparkerweb/bedrock-wrapper'
  homepage: 'https://www.npmjs.com/package/bedrock-wrapper'
featured: false
sortOrder: 992
status: active
lastCommit: '2026-12-02T18:58:59Z'
_source:
  repo: 'https://github.com/jparkerweb/bedrock-wrapper'
  sha: HEAD
  fetchedAt: '2026-12-21T21:15:46.602Z'
---
Bedrock Wrapper is an npm package that simplifies the integration of existing OpenAI-compatible API objects with AWS Bedrock's serverless inference LLMs. It takes an `awsCreds` object and an OpenAI chat completions object, with messages in OpenAI's role/content format, and returns either a streamed or an unstreamed response. Requests use the Invoke API by default and can switch to Bedrock's Converse API with `useConverseAPI: true`; models that only support Converse use it automatically. The supported model list covers Claude, Nova, GPT, Mistral, Qwen, DeepSeek, Gemma, Kimi, Grok and others, and can be read programmatically with `listBedrockWrapperSupportedModels`. It also handles thinking models with optional reasoning output, base64 or URL image input on models with image support, stop sequences, and model-specific parameter restrictions. The companion Bedrock Proxy Endpoint project spins up a custom OpenAI server endpoint using the standard `baseUrl` and `apiKey` params.

## Install

- install package: `npm install bedrock-wrapper`

---
