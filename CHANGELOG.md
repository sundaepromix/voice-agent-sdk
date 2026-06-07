# Changelog

## 0.2.0

- **Async loop** — `BaseLLMProvider.acomplete` + `VoiceAgent.ahandle_turn`
  (lazy `AsyncAnthropic`/`AsyncOpenAI`). Sync-only providers raise a clear error.
- **Prompt caching** — `ProviderConfig.prompt_caching` (default on) marks the
  stable system + tools prefix with Anthropic `cache_control`.
- **Pre-dispatch schema validation** — `validate_against_schema` turns bad tool
  input into a recoverable `tool_result` instead of a handler error. Gated by
  `AgentConfig.validate_tool_input`.
- **Observability** — `TurnMetrics` (latency, llm round-trips, tool counts,
  tokens) emitted to `AgentConfig.on_turn`; callback errors never break a call.
- **Redis state** — `RedisStateStore` for multi-host dedup (`[redis]` extra).
- **Test harness** — `voice_agent.testing`: `ScriptedProvider`,
  `make_scripted_agent`, `say`, `call_tool`.

## 0.1.0

- Initial extraction from Workflow Auth's "Mary" agent: one provider-agnostic
  agentic loop (`VoiceAgent`), `ToolRegistry`, Anthropic/OpenAI providers,
  pluggable `StateStore` with per-call dedup, `PromptBuilder`, currency speaking
  guides, SMS/email adapters with console stubs. Zero hard dependencies.
