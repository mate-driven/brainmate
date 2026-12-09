# Note flows

> Package A · Draft for cross-review (5/12) · Entity: [Note](note.md)

## Flow 1 · Choose what syncs

![Folder and file picker](wireframes/note-1-picker.svg)

**What triggers it**

- The first time the app opens, after connecting the vault.
- Later, the "Choose what syncs" button in the note list.

**Steps**

0. **Connect the vault** (first time only). The person picks their vault folder on disk. The app walks it and builds the local index. Every note starts as `local`.
1. **Picker.** The person sees the tree of folders and notes. Each item shows its current scope and whether it is **own** (the note's property) or **inherited** (from the folder). At the top, a search box looks up names and properties (for example `type: idea`).
2. **Select.** They tick whole folders and single notes, mixed.
3. **Choose the step.**
   - `local`: this machine only.
   - `devices`: shown disabled, marked "coming soon", because it isn't in v1.
   - `group`: opens package B's "Share" flow (group, end date, intent), then comes back to this flow's summary. Offline, it shows disabled with the message "You need a connection to share".
4. **Summary before confirming.** For example:
   > You're about to change the scope of **12 notes** (2 folders and 3 single notes) to **group: mate-driven**.
   > BrainMate will add an identifier to 9 notes that don't have one yet.
   > 2 notes in those folders have their own scope and won't change. **[Apply to those too]**

   If the person taps "Apply to those too", those notes lose their own scope and inherit the folder's. The summary updates.
5. **Confirm.** The app writes the folders' `.brainmate.yml`, the single notes' properties and any missing `id`. If the step is `group`, the Bridge is created (package B).

**How it ends**

Back to the note list, with the new scope in view. `NoteIdentified` and `ScopeChanged` are emitted for the notes that left the machine.

**Edge cases**

- **Cancel halfway:** nothing is written until confirming. Closing the dialog at any step leaves everything as it was.
- **Offline, sharing:** not allowed. The `group` step shows disabled with the message "You need a connection to share".
- **Offline, unsharing:** not allowed. If the selection includes notes in `group` and another step is chosen, the app blocks confirmation with the message "You need a connection to stop sharing. Connect to a network as soon as you can". The person knows they have to act, instead of the note staying shared while it silently waits.
- **Error writing a file** (Obsidian has it open, missing permissions): changes apply note by note. At the end, the app shows which ones failed and offers to retry. It never fails silently.
- **Copy detected while walking the vault** (two files with the same `id`): resolved with the entry's rule (the most recent gets a new `id`; if there's no tie-break, the person is asked).
- **Empty vault:** a message that explains what a vault is and lets the person pick another folder.

![Note list with scope](wireframes/note-2-list.svg)

## Flow 2 · Capture from the phone while offline

> **Not in v1.** According to ADR-0002, mobile comes later and stays light. This flow is designed now so the data model accounts for it from the start.

![Quick capture and pending queue](wireframes/note-3-phone.svg)

**What triggers it**

- The app's quick capture button on the phone.
- "Share" from another app on the phone (for example, a link from the browser) to BrainMate.

**Steps**

1. **Capture.** The person picks "Link" or "Idea", pastes or types the content and taps "Save". On the phone things are only added: the body of an existing note is never edited.
2. **It enters the queue.** The app creates the note with `origin: capture` and an `id` generated on the phone, and stores it in the local queue. The person sees it in the **Pending** list, with the status "Waiting for connection".
3. **On reconnecting,** the app sends the queue to the server with no action from the person. The status becomes "Sent, waiting for your PC".
4. **The PC receives it** when it is open and online, also with no action. It writes it as a file at the root of the vault, with scope `local`, and confirms delivery.
5. **The server deletes it** once it gets the confirmation. On the phone, the status becomes "Delivered" and the local copy is removed.

**How it ends**

The note is in the vault, like any other private note. `NoteCaptured` and `CaptureDelivered` are emitted.

**Edge cases**

- **Cancel before sending:** while it is "Waiting for connection", the person can delete it from the queue. It hasn't left the phone yet.
- **Connection drops mid-send:** the phone retries on reconnecting. Since the `id` was generated on the phone, the server recognizes the retry and doesn't duplicate it.
- **The PC's confirmation is lost:** the server sends it again. The PC sees it already has a note with that `id` and doesn't write it twice.
- **The PC isn't opened for a week:** the server deletes it. The phone, which keeps its copy, shows "This capture didn't reach your PC" with an option to resend it. `CaptureExpired` is emitted and, if resent, `CaptureResent`.
- **Empty capture or invalid link:** the "Save" button stays disabled until there is content.
- **Two PCs with the same synced vault:** the server delivers the capture to the first PC that asks for it; if both ask at the same time, it picks either one. Only that PC writes it to the vault, and the other gets it through the vault's own sync (Obsidian Sync, Git, etc.). Both end up with the same note, with no duplicates.
