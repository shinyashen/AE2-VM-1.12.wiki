[中文](Diagnostics-Report) | English

# Filing a diagnostic report

When an order misbehaves (wrong result / stuck CPU / wrong amounts), the walkthrough below turns "cannot reproduce" into evidence the author can analyze offline. It takes about two minutes.

## Step 1: set up the recording

1. Log in to the server and type:

```
/ae2vm trace record next
```

2. The reply confirms the recorder is waiting ("your next order will be recorded").

[Screenshot slot 1: the record next reply]

## Step 2: reproduce

3. Immediately **re-place the order manually** with the same parameters (same item, same amount). Only the **next** order after the setup is recorded; anything else is ignored. If the problem depends on network state, restore that state first.

[Screenshot slot 2: the order and the broken result (confirm screen / stuck CPU)]

## Step 3: find the trace

4. Type:

```
/ae2vm trace list
```

5. The freshest trace sits at the top (status: green = complete, yellow = stalled, red = error). Hover a line for details.

[Screenshot slot 3: the trace list output]

## Step 4: hand over the evidence (either way)

**A (recommended, fastest) — upload a short link:**

6. Click the [Upload] button next to the entry (or type `/ae2vm trace upload <id>`);
7. A mclo.gs short link appears in chat — paste it into the issue.

[Screenshot slot 4: the upload short link]

**B — download the file:**

6. With the mod installed on the client, click [Download] (or `/ae2vm trace download <id>`);
7. The file lands in `.minecraft/aevm/traces/` — attach it to the issue.

Traces are pseudonymized automatically before upload/download: item and player names are replaced by tokens; your modpack's real names are not included.

## Step 5 (optional, advanced): replay locally

With the mod installed you can also replay the trace on your own machine and check the verdict — command and exit codes in [CPU simulation](Diagnostics-Simulation-en). Skipping this does not affect the report at all.

## What to put in the issue

- Reproduction steps (including when you ran `record next`);
- The mclo.gs short link or the trace file;
- (optional) a mclo.gs link of the server's `latest.log` (the VM's `[AE2-VM DIAG-*]` lines help too).
