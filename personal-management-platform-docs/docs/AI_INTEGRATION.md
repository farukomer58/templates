# AI, MCP, and Retrieval Integration (Future Design)

This document records constraints for future AI integration. It is not a requirement to implement AI features in the initial release.

## 1. Design principle

AI is an additional client of the platform, not a separate source of truth. It should use the same application use cases and business rules as the human UI.

```text
User <--> AI client/agent <--> MCP or API adapter
                                  |
                                  v
                         Application use cases
                                  |
                                  v
                           Domain + database
```

## 2. Integration stages

1. **Stable application API:** typed, documented, versioned endpoints.
2. **Read-only agent access:** search and retrieve projects, tasks, and notes within granted scope.
3. **Narrow write tools:** create/update tasks and notes; all operations validated by backend use cases.
4. **Audit and approval:** actor attribution, scopes, confirmation for high-impact actions.
5. **MCP server:** expose curated tools/resources through a supported MCP transport.
6. **RAG:** add semantic retrieval only after permission and lifecycle requirements are met.

Do not begin with a vector database or autonomous agent framework.

## 3. Tool design

Good tools represent clear user intentions:
- `search_items(query, types, project_id, limit)`
- `get_project(project_id)`
- `get_task(task_id)`
- `create_task(title, description, project_id, priority, due_date)`
- `update_task(task_id, allowed_fields)`
- `create_note(title, content_markdown, project_id)`
- `start_timer(task_id, description)`
- `stop_timer(idempotency_key)`

Avoid:
- `run_sql(query)`
- `execute_command(command)`
- `write_anything(payload)`
- unrestricted generic database CRUD.

Every tool must define:
- input schema and validation;
- output schema;
- permission scope;
- side effects;
- idempotency/retry behavior;
- audit behavior;
- confirmation requirements;
- error behavior.

## 4. Identity and permissions

Use a distinct agent principal. Do not impersonate the user invisibly.

Example scopes:
- `platform:read`
- `projects:read`
- `tasks:read`
- `tasks:write`
- `notes:read`
- `notes:write`
- `time:write`

Prefer least privilege. A read-only agent should not be able to mutate data. Access should be revocable. Each operation must verify the agent's scopes and the user's access to the target resource.

## 5. Human approval

Require confirmation for:
- permanent deletion;
- bulk updates;
- archiving many records;
- changing project-wide settings;
- actions that send data to external services;
- any action whose impact is unclear or difficult to reverse.

Creating a draft task or note within granted scope may be allowed without confirmation if the user has explicitly enabled it.

## 6. Audit and provenance

For each agent write, record:
- actor type and actor ID;
- operation/tool name;
- target entity and ID;
- timestamp;
- outcome;
- request/correlation ID;
- idempotency key where applicable.

Avoid storing hidden chain-of-thought or unnecessary prompt content. Store concise action metadata and user-visible rationale where useful.

Agent-created content should have provenance metadata, without polluting the human-authored body text.

## 7. RAG principles

RAG is not simply “put all notes in a vector database.”

Before indexing:
- define eligible content and opt-in behavior;
- define owner/project permissions;
- define how edits and deletes propagate;
- define archive behavior;
- define source references and citation format;
- define retention and external model-processing policy.

Retrieval flow:
1. Identify the requesting user/agent and scopes.
2. Determine permitted projects/content.
3. Retrieve candidate records.
4. Enforce permissions before returning any content.
5. Return snippets with stable source IDs and links.
6. Record retrieval metadata where appropriate.
7. Allow source deletion and re-indexing.

Start with PostgreSQL full-text search. Add embeddings/vector search only if evaluation shows that lexical search is insufficient.

## 8. Evaluation

Use a small, version-controlled synthetic evaluation set:
- factual questions answerable from notes;
- questions with no answer in the corpus;
- similar titles and ambiguous references;
- stale/edited content;
- content from a project the agent cannot access;
- prompt-injection text inside a note;
- deleted and archived content.

Measure retrieval relevance, source correctness, permission leakage (must be zero), freshness, and refusal when evidence is absent.
