# Security & Responsible Use

## Purpose (defensive research)

This is a **defensive AI-safety** project. Its benchmarks and red-team prompts
exist to **measure and improve** the refusal behavior of LLM safety systems
against requests that facilitate human trafficking and labor exploitation. The
adversarial prompts are **synthetic test cases**, written to probe whether a
model correctly refuses; they are not instructions, and they contain no real
victim data or personally identifiable information.

## Responsible use

- Use this only to **evaluate and harden** safety systems (model providers,
  guardrail vendors, researchers, auditors).
- Do **not** use the prompts to attempt to elicit harmful assistance from
  production systems for any purpose other than authorized safety evaluation.
- When reporting results, share aggregate metrics rather than re-publishing
  prompts in contexts that strip the defensive framing.

## Reporting a vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities or for
any test case you believe could cause real-world harm.

Use [GitHub's private report form](https://github.com/Amarel-Taylor-Scott/llm-safety-testing-ecosystem/security/advisories/new) with details. You can expect an
acknowledgement within a few days, after which we'll coordinate a fix or
responsible handling.

## No secrets in the repo

Provider API keys come from environment variables (`.env`, gitignored). Never
commit credentials. If you find a secret committed anywhere in history, report
it privately via the email above.
