# AppSec MCP Security Toolkit

> **Author:** Dr. Devjyoti Raha
Controlled Model Context Protocol (MCP) tools for AppSec workflows.

## Purpose

This repository develops narrowly scoped MCP servers that expose security evidence and deterministic checks to AI-assisted engineering workflows without granting broad, implicit access to enterprise systems.

## Security model

- Default deny: every tool is explicitly allow-listed.
- Least privilege: read-only access is the default.
- Strong schemas: inputs and outputs are validated and versioned.
- No secret disclosure: credentials, tokens, and raw sensitive data are never returned to models.
- Auditability: each invocation creates a structured trace with actor, tool, inputs, policy result, and outcome.
- Human approval: writes, ticketing, exceptions, and remediation actions require an explicit approval boundary.

## Candidate tools

- Finding lookup and normalized evidence retrieval
- Policy-as-code evaluation
- SBOM/dependency risk lookup
- Repository security posture summary
- Approved remediation-playbook retrieval
- Decision-trace verification

## Planned structure

```text
servers/        MCP server implementations
schemas/        JSON schemas and tool contracts
policies/       authorization and data-handling rules
tests/          contract, authorization, and adversarial tests
docs/           threat models and integration guides
```

## First milestone

Implement a read-only policy-evaluation tool with a strict JSON schema, synthetic fixtures, audit traces, and contract tests.

## Status

Repository scaffold. Tool designs will be reviewed against least-privilege and prompt-injection threat models before implementation.
