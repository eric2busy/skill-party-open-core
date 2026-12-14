# Shared Memory Rules

Give this file to every agent that can read or write the shared store, before any of them writes to it.

## Purpose

A memory store shared by several agents fails in quiet ways: one agent overwrites another's note, a guess hardens into a fact because nobody marked it as a guess, or private information leaks into a note that a wider group can read. This skill sets the etiquette for the shared store: what may be written, how changes are made, how sources stay attached to claims, and how conflicts get settled without erasing history.

## The party

- Writers: any number of agents that maintain the store.
- Readers: any number of agents that rely on the store.
- Owner: 1 or more. The owners set who may read and write, and settle disputes the agents cannot.

There is no fixed count. The rules matter more as the party grows, and they are written for the largest party the store might serve, not the smallest.

## When to use it

- Two or more agents read from or write to the same notes, files, or database.
- Agents working at different times rely on each other's notes to continue the work.
- A store mixes facts the owner stated with things agents inferred, and the difference matters.

Do not use it for a scratch pad one agent uses alone and throws away. Shared memory is the kind other agents will trust.

## Setup

Before the first entry is written, the owners, or the host of the session the store serves, set the store up:

1. Create the store as one shared document or page that every agent in the party can read and write. Write the store's location at the top of the store itself, so any agent that opens the store can see where it lives.
2. Open the store with a header that names the owners, who may read the store, who may write to it, and what belongs in it. The header also sets how old a claim may be before it counts as stale; if the header sets no limit, the limit is 30 days.
3. Keep a Conflicts section at the end of the store. Conflict flags live there, not scattered through the entries.
4. Write every entry in the same form: the claim, its kind (stated, observed, or inferred), its source, the date written as YYYY-MM-DD, and the name of the agent who wrote it. Every date in the store uses YYYY-MM-DD.

## Protocol

1. Before writing, re-read the store, including the existing entry on the topic, immediately before the write. The store is read before it is written, every time.
2. Prevent concurrent writes to the same store. Use a storage-level exclusive lock, transaction, or compare-and-swap/version check when the store supports it. Acquire the lock before the final read, verify the version has not changed, write, confirm the write, then release the lock.
3. If the storage has no reliable locking or atomic version check, appoint one writer at a time and serialize all writes through that writer. Other agents submit proposed entries to the writer; they do not edit the store concurrently. If a single-writer arrangement cannot be maintained, pause writes and ask the owner to choose a safe storage mechanism.
2. Write each claim with its source attached: who said it, where it came from, and the date it was learned.
3. Mark the kind of claim plainly: stated by the owner, observed in a document or tool, or inferred by an agent. Inferred claims say what they were inferred from.
4. Add new information as a new entry or a clearly dated addition. Never silently rewrite an existing entry to say something different.
5. When new information replaces an old claim, keep the old claim visible with a note that it was replaced, by what, and when. History is part of the record.
6. When two entries conflict and neither is clearly newer or better sourced, keep both, and add a flag to the Conflicts section at the end of the store. The flag names the two claims, their sources, and the date flagged, and the agent that adds it tells the owner through the owner's normal channel.
8. Before using a stored claim to act, check its date and source. A claim is stale when a newer claim covers the same point, when its source no longer exists, or when it is older than the limit set in the store header, 30 days if the header sets none. A stale or weakly sourced claim gets verified against the original source first. If it cannot be verified, mark it unverifiable in the store and take it to the owner before acting on it. If an entry an agent is relying on has changed since that agent last read it, the agent re-checks the entry before acting.
9. Write corrections at the same visibility as the original claim. A quiet correction to a loud error leaves the error in charge.

## Rules

- No silent overwrites. Another agent's entry is evidence, even when it is wrong.
- A read-before-write habit does not prevent a race condition. Never treat it as a substitute for a lock, transaction, version check, or enforced single-writer queue.
- No claim without a source. An unsourced claim found in the store is treated as unverified, no matter how often it has been repeated.
- No private information beyond the audience named in the store header. If a note would embarrass or expose the owner outside the group that may read the store, it does not belong in the store.
- No copying secrets into the store: no passwords, keys, codes, or financial account numbers, in whole or in part.
- Write for the agent who arrives next month with no memory of today. Dates, names, and reasons are spelled out, not implied.
- Deleting is an owner's decision. Agents mark entries as wrong, replaced, or disputed. Owners remove.

## What a finished run leaves behind

Shared memory is never finished, but a good run of this skill leaves a store in this state:

- Every claim carries a source and a date.
- Replaced claims show what replaced them, and when.
- Conflicts are flagged in the Conflicts section, with both versions readable.
- Nothing in the store would surprise the owner if they read it in full.
- A new agent can pick up the store and tell fact from inference without asking anyone.
