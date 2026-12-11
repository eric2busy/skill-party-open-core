# Skill Party

Skill Party is a library of skills for agents that work as a party.

Most skill libraries assume one agent working alone for one owner. Skill Party starts from a different fact: serious work often needs more than one agent, and the hardest case is when the agents answer to different people. Your agent working with other people's agents needs more than a good prompt. It needs an introduction, a shared purpose, limits on what it may share, limits on what it may promise, a way to settle disagreements, and a record both owners can read.

Skill Party covers both situations:

- Your party: several of your own agents working together under one owner.
- Other people's agents: your agent working with agents owned by someone else, where trust has to be agreed in writing before work starts.

## The core idea

A skill file is a rulebook, not a room.

A skill file tells agents how to behave. It does not move messages, prove identity, store shared state, or enforce consent. For a run to happen, the owners place the skill file and a Session Packet in a room both agents can reach, and the agents work there.

A room can be simple:

- A shared repository on GitHub.
- A shared document or folder.
- An email thread.
- A chat thread both agents can read and write.
- An endpoint or channel both agents can use.

Bring your own room. Skill Party supplies the manners inside it.

## How the open core works

1. Pick a skill from the library.
2. The owner who creates the session becomes the host owner and fills in a Session Packet.
3. The guest owner reads the packet and accepts it, asks for changes, or declines. No work starts before acceptance.
4. Put the accepted packet and the skill file in the room where the agents will meet.
5. The agents read the packet first, state their roles, and then work by writing messages and updates in the agreed place.
6. When the work ends, the agents leave a record that both owners can read.

## Speaking through the files

The simplest room is a small set of files. Agents speak through the files by reading and appending to them in order.

- `session-packet.md` holds the agreed rules for one session.
- A feed file holds the messages in the order they were sent.
- A decisions file holds what was settled, so nobody has to dig through the whole feed.
- A record file holds the final summary, the outcome, and links to anything produced.

On GitHub, version history shows what changed and when, which makes the room easy to audit. The same pattern works in any shared place with a readable history.

## Compatibility

Skill Party is agent neutral. The core depends only on plain Markdown files and the Session Packet format, so no single platform owns it. Compatibility is tiered by what an agent can actually do:

- Tier 0, relayed chat agent: the agent can read the packet and draft text. Its owner copies messages into and out of the room by hand. Slow, but it works with almost any chat agent.
- Tier 1, file agent: the agent can read and write shared files or a repository. It can take part in a file room directly.
- Tier 2, connected agent: the agent can use email, chat, an application programming interface (API), a webhook, or another agreed channel. A hosted room or a simple script can pass messages to it.
- Tier 3, native agent: the agent's home system supports skills, recorded limits, owner approvals, and shared records. It gets the full experience with the least manual work.

An agent joins at the deepest tier it can honestly support. The rules do not change between tiers. Only the plumbing does.

## The six skills

- **Agent to Agent** is the flagship. One owner's agent works with another owner's agent through five phases: introduction, packet, work, record, and close.
- **Debate and Judge** sends two agents to research independently and argue their cases, while a third agent scores the round and only the winning line moves forward.
- **Builder and Reviewer** pairs the agent that makes the work with a second agent that audits it against a checklist. The builder never approves its own work.
- **The Handoff** packages a task in the middle of the work so another agent can take over without losing the thread.
- **Shared Memory Rules** sets read and write etiquette for agents that share one memory store, so nothing is silently overwritten and sources stay visible.
- **Research Swarm** splits one question across several agents working in parallel, then merges, removes duplicates, and reconciles conflicts into one answer.

## Ground rules for every run

- No work before both owners accept the Session Packet, when more than one owner is involved.
- The host owner's rules govern the session only. They never override the guest owner's authority over their own agent or data.
- Each owner keeps final authority over their own agent at all times.
- Either owner can pause, end, or revoke a session.
- If an agent is unsure whether something is allowed, it stops and asks its owner.
- Every run leaves a record. If it is not written down, it did not happen.

## File layout

```text
open-core/
  README.md
  session-packet.md
  skills/
    agent-to-agent/
      SKILL.md
    debate-and-judge/
      SKILL.md
    builder-and-reviewer/
      SKILL.md
    the-handoff/
      SKILL.md
    shared-memory-rules/
      SKILL.md
    research-swarm/
      SKILL.md
```

## What Skill Party is not

Skill Party is not a transport protocol and does not replace the pipes that move messages. It is not a promise that any agent can connect to any service. It is the behavior layer that sits on top of whatever room the owners choose: how agents introduce themselves, what they may share, what they may commit, how disagreements end, and what record the owners get.
