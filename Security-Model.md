# Security Model

## Purpose

This page describes the evolving security model for OSAI.

## Contents

- [Capability Model](#capability-model)
- [Agent Permissions](#agent-permissions)
- [Build and Test Sandboxes](#build-and-test-sandboxes)
- [Administration](#administration)
- [Updates and Rollback](#updates-and-rollback)

## Capability Model

OSAI should use capabilities for resources such as cores, memory arenas, NIC queues, model mappings, Git workspaces, build sandboxes, and deployment hooks.

## Agent Permissions

App agents should be read-only by default. Git write access, build/test access, network access, and deployment access must be explicit.

AI agent code modification is a privileged action. Default mode is review-before-apply. Commit, push, restart, deploy, and rollback permissions are separate capabilities.

## Build and Test Sandboxes

Build and test jobs should run in isolated cells or sandboxes. They should not inherit broad access to production data, credentials, or unrelated repositories.

## Administration

Administration should be SSH-only. Password login should be disabled by default. Serial access is for early bring-up and recovery.

## Updates and Rollback

Signed updates, patch review, audit logs, and rollback are required for safe code-changing agents.

## Secret Rule

Never commit credentials, tokens, private keys, SSH keys, passwords, or benchmark data containing secrets.

Secrets must also be blocked from generated patches, agent logs, benchmark JSON, and outbound network traffic unless explicitly permitted by policy.

## Capability Revocation

Capabilities must be revocable. Revocation should drain affected work, stop the AI Cell if needed, release core leases, and preserve audit logs.

## Audit Logs

Audit logs should record:

- human request identity where available;
- agent identity;
- files read and written;
- commands run;
- tests and outputs;
- Git commit and remote operations;
- deployment and rollback events;
- capability grants and revocations.

## Related Pages

- [[App Agents|App-Agents]]
- [[Risk Register|Risk-Register]]
- [[Open Decisions|Open-Decisions]]
