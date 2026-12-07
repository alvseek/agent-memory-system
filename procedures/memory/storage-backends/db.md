# Storage Backend — DB (Valaskjalf via Munnin)

Concrete storage mechanics for the **DB-backed** world. Each `## [procedure]` section collects the named regions that map the procedure's `§ op`s onto Munnin's data tools — `awaken` · `get_memory` · `list_memories` · `search_memories` · `insert_memory` · `edit_memory_body` · `edit_memory_metadata` · `prepend_memory_body` · `archive_memory` · `soft_delete_memory` — with `list_agents`, `create_agent`, `permanent_layer`, `help` and the content tools (`list_procedures` · `read_procedure` · `list_resources` · `read_resource`) where a procedure needs one. See the [seam contract](README.md).

> **Model**: an **agent** is an entity with a row of its own, and memory belongs to it. One uniform record per memory item (`user_id`/`agent_id`/`record_type`/`project`/`title`/`tags`/dates + `full_content`), where `agent_id` is always a real kebab domain the store checks against the agent table — there is no sentinel value. **Fleet-shared memory** (reasoning + knowledge that belongs to no agent) lives apart and is written with `scope="shared"`, which takes no `agent_id` at all. `user_id` is stamped server-side. The index is a **derived `SELECT`** (`list_memories`), not a stored artifact — so there are no index-maintenance steps to perform. Episodes are stored **one record per episode** (a rolling body of newest-first `---`-separated H3 sub-episodes).

---

## update-episodic

@start region id="update-episodic.list-candidate-episodes"
### § list-candidate-episodes

Use the awakened agent’s domain as `<domain>`. If no agent is established, use `list_agents()` and confirm the intended domain rather than guessing. Use the caller’s project as `<project>`.

Call `list_memories(agent_id="<domain>", record_type="episode", project="<project>")` for active candidates. With no project, omit `project` and keep only rows whose `project` is `null`; omitting the filter returns rows across projects. Use titles, tags and summaries for matching. Before appending, read the selected episode’s latest entry with `get_memory(uuid, limit=1)` for its open items.

@end region

@start region id="update-episodic.reopen-archived-theme"
### § reopen-archived-theme

Repeat the scoped query with `include_archived=true` and consider only archived matches. To reopen the selected episode, remove `finished` while preserving its other tags with `edit_memory_metadata`, then call `unarchive_memory(uuid)` before appending.

@end region

@start region id="update-episodic.template"
### § template

Read `episodic-entry-template`. Pass its version separately. Supply the entry subject as `entry_title` and the template rows as `body`, without the H3 heading. Munnin writes the UTC heading and agent domain.

@end region

@start region id="update-episodic.append-sub-episode"
#### § append-sub-episode

Call `prepend_episode_entry(uuid, entry_title, body, content_summary, template_version)`. Pass the new entry’s **Summary** verbatim as `content_summary`. Munnin saves the UTC-stamped entry and its listing summary together.

@end region

@start region id="update-episodic.record-theme-state"
#### § record-theme-state

`edit_memory_metadata(uuid, tags=[…])` — the tag list is written whole, so pass the record's existing tags with `finished` added when the block closes the theme, and the existing tags with it removed when it does not. `tags` is metadata with one writer, so this never rides on the body append. The write bumps `modified_date`, which is why the archive scan weighs the tag before the age.

A newly created episode carries no marker, so a create needs no call; an append that changes the state does.

@end region

@start region id="update-episodic.create-episode"
#### § create-episode

Use the acting agent’s domain; if unknown, confirm it from `list_agents()` first. When no project was supplied, omit `project` and use the theme as the episode title.

Call `create_episode(agent_id, title, entry_title, body, content_summary, project=…, tags=…, template_version=…)`. `title` names the rolling episode; `entry_title` names this entry. Copy the entry’s **Summary** verbatim into `content_summary`.

@end region


## update-reasoning

@start region id="update-reasoning.read-reasoning-store"
### § read-reasoning-store

Use the awakened agent’s domain. If none is established, use `list_agents()` and confirm the domain before writing. Use `list_memories(record_type="reasoning")` for the current active list; keep only rows owned by this domain or shared (`agent_id` is null). For coding work also list `record_type="coding_reasoning"`, for comparison only: those rules belong to the coding overlay's reasoning procedure, which is their only writer, so when one of them needs a change, report it for that procedure instead of editing it here. Use titles, tags and the rules loaded at awakening to shortlist candidates. Reuse an unchanged body; use `get_memory(uuid)` for missing or changed candidates. Keep their record UUIDs and owners.

@end region

@start region id="update-reasoning.save"
### § save

- **Add:** Read `reasoning-pattern-template`, generate a fresh UUID, and use it in the body and the new record. Call `insert_memory(agent_id="<domain>", record_type="reasoning", uuid="<new UUID>", title="<rule name>", content="<rule>", template_version="<stamp from the template>")`. The new rule is private to this agent, and private rules are not in the always-on file, so nothing else needs refreshing.
- **Refine:** Read the selected record with `get_memory(uuid, include_edit_context=true)`. Use `edit_memory_body` with its record UUID, exact old and replacement text, and the returned tenant and revision as `expected_tenant` and `expected_revision`. If the record changed, reread it and compare again. When the rule is shared (`agent_id` is null), finish by telling the user that the always-on file installed on each machine (`~/.munnin/permanent-layer.md`) is now behind the store, and that the anchor command which installed it must be run again: `/anchor-memory` for a file holding the shared layer only, or the coding overlay's own anchor command for a file that also carries the coding lane, because `/anchor-memory` alone would drop that lane. Do not run it.
- **Merge:** Read the candidate records with edit context; save the survivor as for Refine. Read it back and verify coverage before retiring anything. Recheck each redundant record against the version compared, then use `archive_memory(uuid)` and verify it is archived and still readable by UUID. Never delete it. When the survivor or any archived rule is shared, give the user the same always-on notice as for Refine. On a conflict or retry, reread the survivor and remaining active candidates before continuing; do not create a replacement record.

@end region

## update-emotional

@start region id="update-emotional.template"
### § template

Read `emotional-moment-template` and keep its `template_version` for the write.

@end region

@start region id="update-emotional.persist-emotional"
### § persist-emotional

Use the awakened agent’s domain as `<domain>`. If no agent is established, use `list_agents()` and confirm the intended domain rather than guessing.

`insert_memory(agent_id="<domain>", record_type="emotional", title="<moment title>", content="<dated moment block>", template_version="<stamp from the template>")`. The server sets `created_date` separately and handles newest-first ordering on read.

@end region


## update-knowledge

@start region id="update-knowledge.find-entry"
### § find-entry

Use the awakened agent’s domain; if unknown, confirm it before selecting records. Reuse `knowledge_index` and `shared.knowledge_index`. If a fresh listing is needed, use `list_memories(record_type="knowledge")`. Keep only active rows with `project` null and `agent_id` equal to the acting domain or null (shared). Read candidate bodies with `get_memory(uuid)`.

@end region

@start region id="update-knowledge.save"
### § save

- **Add:** Read `knowledge-file-template`. Call `insert_memory(agent_id="<domain>", record_type="knowledge", title="<entry name>", tags=[…], content="<entry>", content_summary="<one-line summary>", template_version="<template stamp>")`. Copy the summary text verbatim from the entry’s `**Summary**` row. The insert creates the listing.
- **Update:** Keep the record UUID. Read `get_memory(uuid, include_edit_context=true)` and use `edit_memory_body` for the affected text, including the body’s Summary row when it changes. Pass `expected_tenant` and `expected_revision` from the edit context; use the fresh context returned by each guarded write for the next. If the listing needs a different summary, use `edit_memory_metadata(uuid, content_summary=…)` with the same summary text and fresh guards. On conflict, reread before retrying.
- **Archive:** `prepend_memory_body(uuid, text="> **Obsolete** — <reason>.\n\n")`, then `archive_memory(uuid)`. Verify it is archived and still readable by UUID. Never delete it.

@end region


## load-episodic

@start region id="load-episodic.mechanics"
### § list-episodes

Use the awakened agent’s domain as `<domain>`. If no agent is established, use `list_agents()` and confirm the intended domain rather than guessing. `list_memories(agent_id="<domain>", record_type="episode")` lists episode metadata newest first. Select by title, summary or tags; `blocks_total` counts timestamp groups, not pages.

### § load-episode-body

`get_memory(uuid)` for the selected episode — as much of the body as the content ceiling allows in one response, which is the whole of a small record and a page of a large one; name a `limit` or pass a `cursor` to read exactly one page. Follow `next_cursor` only when the task actually needs more of the record: a routine browse or a summary usually does not, and continuing is a deliberate call, one page at a time. To *find* an episode rather than read one, `search_memories(text)` matches a keyword across bodies and returns a `snippet` — the match, not the body — so follow a hit with `get_memory(uuid)` when you need the text.

`blocks_returned` counts timestamp groups on this page. Only a non-null `next_cursor` means more remain. For a full episode, pass it as `cursor` to `get_memory` with the same `uuid` until the cursor is null.
@end region

---

## load-knowledge

@start region id="load-knowledge.mechanics"
### § list-knowledge

Use the awakened agent’s domain as `<domain>`. If no agent is established, use `list_agents()` and confirm the intended domain rather than guessing. Use the awakening's `knowledge_index` and `shared.knowledge_index` together for general knowledge. To refresh, `list_memories(record_type="knowledge")` returns metadata: retain general rows (`project` null) owned by `<domain>` or carrying no `agent_id` (shared). Never include another agent's private rows. Project-scoped knowledge belongs to the coding overlay. Fetch selected bodies with `get_memory(uuid)`, not the entire directory.

### § load-knowledge-body

`get_memory(uuid)` for the selected entry/entries — whole, since a knowledge record is well under the ceiling, or a page when given `cursor`/`limit`; it is one atomic block (`blocks_total: 1`), so paging it never splits a document. `search_memories(text)` answers *what matched*: a `snippet` of the matching window and no body, so follow a hit with `get_memory(uuid)` when you need the text rather than the mention. Never treat a snippet as the entry's content.
@end region

---

## archive-old-memories

@start region id="archive-old-memories.mechanics"
### § stamp-date

**No action** (server-stamped).

### § propose-archive-candidates

Use the awakened agent’s domain as `<domain>`. If no agent is established, use `list_agents()` and confirm the intended domain rather than guessing.

`archive_memories(agent_id="<domain>", days=30)` — a dry run, writes nothing. Returns `auto` (tagged `finished`, unprotected), `ask` (untagged, not modified within `days`, unprotected) and `protected` (newest per project, newest overall, undated, each with a reason). The window is the tool's `days`; pass a different one only when the user asked for one.

### § apply-archive-candidates

`archive_memories(agent_id="<domain>", days=30, apply=True)` — archives exactly the `auto` set and returns the archived uuids. It never touches `ask`: those are decided one at a time.

### § archive-selected

`archive_memory(uuid)` per theme the user chose from the ask list — sets `archived_date`, drops it from the hot index (a derived `SELECT`, so it updates itself), body retained and still `search_memories`-able.

### § recover-archived

Two calls, in this order: `edit_memory_metadata(uuid, tags=[<existing without finished>])`, then `unarchive_memory(uuid)`. Clearing first matters — a restored record that still carries the marker is archived again by the next scan.

### § archive-emotional-apply

Per moment: **keep** — no-op. **archive** — `archive_memory(uuid)`: the record drops out of the awaken load while its full body is retained and stays `search_memories`-able.

> **No shorten/stub step, deliberately** (2026-10-08). The DB has no archive file, so shortening a moment means `edit_memory_body`-ing its body to a stub in place — which overwrites the only copy and destroys the full text. The former Tier-2 (shorten + archive) is therefore retired: a moment is kept or archived, and archiving always retains the full body.
@end region

---

## wrap-up

@start region id="wrap-up.finish"
## Finish wrap-up

If every required write succeeded, report “Wrap-up complete” followed by the memory-update results and open items. If a required write failed, report “Wrap-up incomplete”: say what was saved, what remains unsaved, and why.
@end region


## core-instruction-control-files

@start region id="core-instruction-control-files.load-agent-memory"
### § load-agent-memory

Make **one call**: `awaken(domain)` for a full awakening, `awaken(domain, mode="fresh")` for `--fresh`, or `awaken(domain, mode="profile")` for `--profile`. Over HTTP use `GET /api/awaken?agent_id=<domain>` with the same optional `mode` query parameter. Read the whole response. Full history is project-blind: `latest_episode` is the newest episode across projects.

@end region

@start region id="core-instruction-control-files.load-user-profile"
### § load-user-profile

Use `shared.user_profile` from the `awaken` response. If it is `null`, follow the first-run instructions. Leave blank fields in an existing profile as they are.

@end region

@start region id="core-instruction-control-files.persist-user-profile"
### § persist-user-profile

`insert_memory(scope="shared", record_type="user_profile", title="User Profile", content="<the profile markdown>")`. No `agent_id`: the profile has no owner, and `scope="shared"` forbids one. Write **one** record carrying all three values in the same bullet form the markdown backend uses — never one record per field, because presence is answered by a row count and three rows would admit partial states with no rule for resolving them.

@end region

@start region id="core-instruction-control-files.load-latest-episode"
### § load-latest-episode

Use `latest_episode` from the `awaken` response. If you need a different project's episode, select it from `episodic_index` and fetch it by UUID. Read an older page only when needed, using `get_memory(episode.uuid, cursor=episode.next_cursor)` for the selected episode.

@end region

@start region id="core-instruction-control-files.resolve-references"
### Resolving references to other procedures and templates

When instructed to run a procedure, call `read_procedure(name, argument)` and follow the result. For a referenced template or script, call `read_resource(stem)`; if the procedure or resource isn't served, report that.

@end region


## list-agents

@start region id="list-agents.mechanics"
> Both ops are answered by a **single** `list_agents()` call. Every other read here is agent-scoped — you name a domain and get its records — so enumeration needed a primitive of its own, and that primitive assembles the roster server-side rather than handing back rows to join. Discovery and identity arrive together, which is why there is one call below and not two.

### § list-agent-domains

`list_agents()`. Returns one entry per agent — `agent_id`, `name`, `role` — sorted by domain. An agent appears because it **has a row**, not because memory happens to mention it, so a newly created agent with no memory yet is listed from the moment it exists, and an agent whose every record is archived or tombstoned is still listed. Archiving and deleting retire a memory *item*; no operation retires an agent.

### § read-agent-identity

**Already answered** — the `name` and `role` fields come back on each entry from **§ list-agent-domains**, read straight off the agent's own columns (they are parsed once, at import, not on every call). Do not call `awaken(domain)` per agent to fill them in: `awaken` returns that agent's whole always-load payload including the fleet-shared layers, so a roster built that way costs the entire store and overruns the client's output cap.

An agent with no readable identity returns `name` and `role` as `null`. Keep it in the roster with role `(no identity recorded)` — that state is a finding worth seeing, not a row to drop.
@end region

---

## create-agent

@start region id="create-agent.mechanics"
> Creation here is genuinely two steps, and the order is enforced by the store rather than by convention: an agent is a **row**, and every memory record names an owner the store checks against it. So `create_agent` comes first and `insert_memory` cannot run before it. The agent now has an existence of its own — a row that must be created before any record can point at it.

### § check-agent-exists

`list_agents()` and look for the domain. This reads the agent table directly, so it answers about the *entity* rather than about whether any memory happens to mention it — which also means it correctly reports an agent that exists but has written nothing yet.

You may skip the lookup and let **§ create-agent-store** fail instead: creation refuses a domain that is taken, so the check is a courtesy that gives a clearer message, never the thing keeping the store consistent.

### § generate-uuid

The agent's UUID is *content* — its digital soul, carried in the identity body and stored on the agent row's `uuid` column. Generate any UUID for it; a memory record's own storage `uuid` is a separate identifier and not a substitute.

### § create-agent-store

`create_agent(agent_id="<domain>", name="<name>", role="<role>", uuid="<the generated UUID>")`.

This is the agent coming into being — the row its memory will point at. It **refuses a domain that already exists** rather than refreshing it, so re-running creation over a live agent raises instead of silently rewriting that agent's name. Nothing else needs seeding: the five record types (`identity` · `reasoning` · `emotional` · `knowledge` · `episode`) are the whole skeleton, each created on first write.

### § persist-identity

With the agent created, insert **three** `identity` records, mirroring the three sections the markdown template ships:

- `insert_memory(agent_id="<domain>", record_type="identity", title="Agent Identity", content="<name, role, main purpose, the three responsibilities, created date, UUID>")`
- `insert_memory(agent_id="<domain>", record_type="identity", title="Core Domain Knowledge", content="<empty — the agent grows this through use>")`
- `insert_memory(agent_id="<domain>", record_type="identity", title="Domain RAS", content="<empty — triggers are added as they emerge>")`

Three records, not one: `awaken` returns `identity` as the agent's whole always-load private layer, and keeping the split means a DB-born agent and a markdown-born agent wake up with the same shape.

If any of these is refused with a foreign-key error, **§ create-agent-store** did not run or did not succeed — fix that rather than retrying the insert.

Fleet-shared memory needs nothing: it belongs to no agent, lives in its own table, and every agent already reads it through `awaken`.

### § initialize-index

**No action.** The episodic and knowledge indexes are derived `SELECT`s over the agent's records; an agent with no episodes simply returns empty ones — nothing to seed.

### § verify-agent

`awaken("<domain>")` and confirm the payload comes back with: three `identity` items, the UUID present and matching 8-4-4-4-12 in the identity body, empty `episodic_index` / `knowledge_index` (correct for a new agent), and the fleet-shared layers populated — an empty `shared` here means the store's foundations are missing, which is a fleet-level problem and not this agent's.

Also confirm the domain now appears in `list_agents()` with its `name` and `role`, which is the entity half and the half `awaken` cannot report on.

If `awaken` returns nothing for the domain, the inserts did not land. Report that rather than retrying blindly — the agent row will already exist, so a blind retry now fails at **§ create-agent-store** instead of at the step that actually went wrong.
@end region

---

## anchor-memory

@start region id="anchor-memory.mechanics"
### § fetch-permanent-layer

`permanent_layer()` → `{version, hash, content, skipped}`. `content` is this tenant's
universal RAS triggers, followed by one entry per reasoning rule: the rule's stored title
with the first eight characters of its record id in brackets — a prefix `get_memory`
accepts, so the full rule stays fetchable from the installed file — then its
`Final Conclusion`. `version` is the newest `modified_date` among the records the
block includes, and `hash` a content hash over the whole block; the hash is what tells a
stale local copy from a current one. Only skip the content write if both the universal stamp
and the actual body match; a stamp for another mode must be replaced even if the body matches.
`skipped` names any rule left out for carrying no `Final Conclusion`; report it,
because nothing else shows a rule missing from the layer.

### § write-permanent-file

Write `content` **verbatim** to `~/.munnin/permanent-layer.md` (create `~/.munnin/` if it
does not exist). Copy, never retype (`076a9843`). Lead the file with the stamp, so it
records its own version and the next anchor has something to compare against:

```
<!-- permanent-layer version: <version> sha256:<hash> -->
```

### § install-pointer

Add this harness's pointer to its instruction file if it is not already present. Check
first; add only when missing:

- **Claude Code** — the line `@~/.munnin/permanent-layer.md` in `~/.claude/CLAUDE.md`.
- **OpenCode** — the entry `"~/.munnin/permanent-layer.md"` in the `instructions` array of the global config selected in Step 1. Preserve other settings, including JSONC comments.
@end region

---

## register-core-access

@start region id="register-core-access.mechanics"
### § read-access-pair

`help()` → `{instructions, procedures, access, endpoint}`. `access` is what this server
declares itself to be — `mcp`, because a procedure only runs on a client that reached it —
and `endpoint` is the address it is served at, derived from the instance's configured public
base URL. Read both from that call; neither is [USER-NAME]'s to answer.

### § write-access-lines

Write the pair into this harness's instruction file as two definition lines:

```
- **[CORE-ACCESS]** = `<access>` (which form the memory core this machine uses: `markdown` for the installed commands, `mcp` for the procedures served over a connected server)
- **[CORE-MCP-URL]** = `<endpoint>` (the endpoint the served core is reached at; only the layer that opens the connection acts on this, never the agent)
```

**Rewrite when present, append when absent.** Match each line by its `**[CORE-ACCESS]**` /
`**[CORE-MCP-URL]**` marker and replace only the backticked value, so position and the
surrounding prose survive; append the line when the marker is nowhere in the file. A client
that reached this procedure over MCP may carry no declarations at all — that is the case this
procedure exists for, and the one where appending is the whole job.

Never touch a sibling layer's declaration (`[PROJECT-ACCESS]`, `[FLEET-ACCESS]`), and leave
the OS/bash notes and the path definitions around them alone.

- **Claude Code** — `~/.claude/CLAUDE.md`.
- **OpenCode** — `~/.config/opencode/AGENTS.md`.
@end region
---

## tenant-sharing

@start region id="tenant-sharing.mechanics"
> A tenant is the whole unit: there is no per-agent and no per-project grant, so every op below names a tenant and nothing finer. Ownership is structural rather than a stored role — you own your own tenant because it is yours — which is why nothing here can revoke it from you, and why the only rows that exist are somebody else granting you access, or you granting them.

### § list-tenants

`list_tenants()`. Your own tenant first, then each live grant. Each entry carries `user_id`, `role` (`owner` or `guest`), `label` (the account's display name, else its email), `active`, and `revoked`. `revoked` is true only for a tenant you are still selecting but may no longer enter: report it rather than pretending the selection is fine.

### § switch-tenant

`use_tenant(tenant)`, with a `user_id` from **§ list-tenants** or its `label` when that label names exactly one tenant open to you; `use_tenant(null)` returns to your own. The selection is stored per person, not per client, so it survives a restart and applies to every client that person signs in with. A selection whose grant has ended is refused by name, and is always switchable away from — that is what makes the refusal recoverable.

### § list-members

`list_members()`. Everybody with access to the tenant you are acting in, the owner first. A guest may read this list; only the owner may change it.

### § invite

`create_invite(days)` mints a single-use code for the tenant you are acting in, which must be your own; `revoke_invite(code)` retires it before use. Only the owner of the acting tenant may call either, so while you are acting in somebody else's tenant both refuse — by design, not by oversight.

### § redeem

`redeem_invite(code)`. Joins the tenant the code names as a guest and **does not switch you into it**; call `use_tenant` afterwards if the person wants to work there. A code that is unknown, used, revoked, expired, or for your own account is refused with the reason, so say which rather than retrying.

### § revoke-member

`revoke_member(member)`, where `member` is a `user_id` from **§ list-members**. Their access ends on their next call. Nothing they wrote is deleted, and nothing in their own tenant is touched.
@end region
