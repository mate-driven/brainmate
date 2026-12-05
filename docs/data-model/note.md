# Note

> Data model entry · Package A · Draft for cross-review (5/12)

## What it is

A note is a user's markdown file, for example from their Obsidian vault, that BrainMate reads and adds metadata to without owning it. Its **scope** says how far it travels, and nothing travels unless the person chooses it.

## Fields

| Field | Type | File (vault) | Device (app) | Server |
| --- | --- | --- | --- | --- |
| `id` | UUID | Frontmatter (`brainmate-id`), written when the note leaves the machine | Local backup index | Only if shared with a group |
| `author` | Person id (package D) | — | Implicit: whoever uses the app | Only if shared |
| `path` | text | The file's location | Local index | **Never** |
| `title` | text | File name | Local index | Only if shared |
| `type` | `note` \| `task` \| `project` \| `idea` | Frontmatter | — | Only if shared |
| `body` | markdown | File content | — | A copy only if shared, or in transit if it is a capture |
| `version` | SHA-256 hash | — | Computed here | Only if shared |
| `scope` | `local` \| `devices` \| `group` | Frontmatter or the folder's `.brainmate.yml` | Effective scope, already resolved | No: the server sees the Bridge, not the step |
| `source` | `obsidian` \| `drive` | — | Yes | — |
| `origin` | `vault` \| `capture` | — | Yes | Yes, while a capture is in transit |
| `modifiedAt` | date | File system date | Local index | Only if shared |
| `capturedAt` | date | — | Yes (phone) | While in transit |
| `deliveryState` | see States | — | Yes (phone) | While in transit |

The last three fields only exist on notes with `origin: capture`.

## Rules

### Identity

- Every note has a stable `id` (UUID). BrainMate writes it to the frontmatter **only when the note leaves the machine**, that is, when its scope becomes `devices` or `group`. Private notes are left untouched.
- The `id` is visible, but not meant to be edited. Obsidian can't lock a property, so BrainMate detects changes instead of preventing them.
- **Copies:** if two files share an `id`, the one with the most recent creation date is treated as the copy and gets a new `id`. If the dates can't break the tie (for example, after syncing or cloning the vault), the user is asked.
- **Lost id:** a local backup index (path + version → `id`) recovers a deleted `id` without asking the user.
- How the `id` is obtained depends on the source. In Obsidian, the frontmatter. In Drive, later on, the file's own id. The domain only knows the `id`; each adapter decides how to get it.

### Version

- The version is the SHA-256 hash of the note's **body**, without the frontmatter and with line endings normalized to LF.
- Same text, same version. Changing properties (the `id`, the scope) doesn't create a new version.
- The hash of a private note never leaves the device.

### Scope

- Three steps: `local` (this machine only, the default), `devices` (my devices) and `group`.
- A folder's rule lives in a `.brainmate.yml` file inside that folder, so it travels with the vault. The note's own property, in the frontmatter, overrides the folder.
- Precedence: note property > closest folder > parent folder > `local`.
- The note only stores the step. Which group, until when, with what intent and with what exit mode live in the Bridge (package B).
- `devices` is defined in the model but **not implemented in v1**. In the first version, the phone only shows what is shared and what was captured on the phone itself. Later, the idea is for that content to travel end-to-end encrypted.

### Moving a note

- If a note moves to another folder and its scope would change because of it, the app **asks**, both when entering and when leaving a shared folder. The change only applies once the person confirms.
- If the app was closed during the move, the question shows up when it opens.

### Capturing from the phone

> **Not in v1.** Mobile comes later (ADR-0002). Capture is defined now so the model accounts for it from the start.

- What is captured on the phone (a link or an idea) is a Note from the start, with `origin: capture`. Its `id` is generated on the phone, so a retried send doesn't duplicate it.
- It only passes through the server in transit; it is never stored there:
  1. It is created on the phone and enters the offline queue.
  2. On reconnecting, it reaches the server.
  3. The PC downloads it when available, with no action from the user, and writes it as a file at the **root of the vault**, with scope `local`.
  4. The PC confirms delivery, and only then does the server delete it. If the confirmation is lost, the server sends it again, and the PC doesn't duplicate it because it already has that `id`.
- If it isn't delivered within **one week**, the server deletes it. The phone keeps its own copy until it knows it was delivered, so when it expires the phone says so and offers to resend it.
- A capture always goes to the vault first. It can't be captured straight into a group.

## Relationships

- **Person** (package D): every note has an `author`. A person has many notes.
- **Bridge** (package B): a bridge references one or more notes by `id`, and a note can be in several bridges. A note with scope `group` is in at least one active bridge.
- **Read signature** (package C): a signature points to a note by `id` and to a specific `version`. A note can have many signatures.
- **Archipelago** (package D): a note isn't directly related to an archipelago. It reaches one through a Bridge.
- **Event** (single log, #11): a note's events reference it by `id`.

## States

### Scope

```
local ⇄ devices ⇄ group
```

What changes it:

- The person changes the note's property.
- The person changes the folder's rule (`.brainmate.yml`).
- The note moves to another folder and the person confirms the change.

Moving from `local` to another step assigns the `id` if the note doesn't have one yet.

### Pending scope change (when a note moves)

```
[detected] → [pending confirmation] → [confirmed] → the new scope applies
                                    → [rejected]  → the previous scope stays
```

### Capture delivery

```
[queued] → [in-transit] → [in-vault]
 phone       server          PC (the server deletes it)
                │
                └─ 1 week undelivered → [expired] (the phone warns and offers to resend)
```

## Events it emits

Events are only emitted for notes that left the machine and for captures. A private note leaves no trace in the log.

| Event | When |
| --- | --- |
| `NoteIdentified` | It got an `id` because it left the machine |
| `ScopeChanged` | The step changed (from which to which, and whether by property, folder or move) |
| `ScopeChangeProposed` | A move that would change the scope was detected |
| `ScopeChangeConfirmed` / `ScopeChangeRejected` | The person answered the question |
| `VersionChanged` | The body hash of a shared note changed |
| `DuplicateIdResolved` | A copy was detected and got a new `id` |
| `IdRecovered` | A deleted `id` was recovered from the backup index |
| `NoteCaptured` | A capture was created on the phone |
| `CaptureDelivered` | The PC wrote the capture to the vault and confirmed |
| `CaptureExpired` | A week passed without delivery |
| `CaptureResent` | The person resent an expired capture |

## Open questions

1. **Backup index:** is path + version enough to recover an `id`, or does it need more (for example, the title)? What if the note was moved *and* edited while the app was closed?
2. **Moving notes:** asking also when **leaving** a shared folder keeps the note shared until the person answers. The alternative is to stop sharing right away and notify with an undo option. Asking both ways is the current choice, but it is worth reviewing with package B.
3. **Captures at the root:** is the vault root always the best destination, or should it become configurable later?
4. **Captures in transit:** while on the server, the content sits there unencrypted. Should it be end-to-end encrypted later, like `devices`?
5. **Signature and version (with package C):** when the `version` changes, does a signature still hold or become outdated? The Note provides the hash; the decision belongs to C.
6. **Initial curation state (with package C):** does a capture that reaches the vault start as "saved"?
7. **Frontmatter and Bridge (with package B):** the vision document proposed `share: with / until` in the frontmatter. This entry proposes storing only the step there and leaving the rest in the Bridge. To be confirmed with B.
8. **Events (with Thiago, #11):** do the names and the "only notes that left the machine" rule fit the log's design?
