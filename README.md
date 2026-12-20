# Molt: Claude Code orchestration skills

**A Claude Code workflow kit that sheds its shell as the way we work with Claude changes.**

Molt bundles the skills I use to work with Claude Code, and it changes as the way I work changes.

**Today: orchestration.** One Claude Code session acts as an orchestrator. It splits work into
tasks, runs each in its own parallel session, tracks them on a live plan board, and keeps its own
memory in a private wiki so it can run for weeks. It can also hand browser, sign-in and local-file
steps from cloud sessions to your computer.

Molt is listed in the [Claude plugin directory](https://claude.com/plugins).

*Formerly Cloud Local Bridge.*

[Website](https://shijianxi.github.io/molt/) · [FAQ](#faq)

![A cloud session hands a sign-in to a local session, which does it and sends the result back](https://shijianxi.github.io/molt/assets/demo.gif)

## What is a Claude Code orchestrator?

A Claude Code orchestrator is one session that plans the work and hands each task to its own
session, instead of doing everything in one long chat. You talk only to the orchestrator. It
starts the sessions, passes their questions to you, checks each pull request and tracks progress.
Molt gives Claude Code the skills to work this way. The orchestrator runs in a Claude Code on the web session, and its tasks run in cloud sessions or on your computer.

## What it does

- **Runs tasks in parallel.** One session per task, and you only talk to one.
- **Tracks big tasks on a live plan board.** See every task, its order and what blocks it.
- **Long-running orchestrators keep a private wiki.** One per domain, read only by that session,
  so you can compact or clear it and it picks up where it left off.
- **The wiki stays small and gets better.** Old items move to an archive instead of piling up,
  and the orchestrator reviews its own friction to tidy up and learn its own rules.
- **Tasks that need your computer.** Browser use, OAuth sign-ins, local files, desktop apps and
  local MCP servers. The cloud session hands the step to your computer and gets the result back.
- **Picks the right local session.** It asks which open session should do the work, or starts a
  new one for you.
- **Replies find their way back.** No session ids to copy around.

## Use it

Just ask in a cloud session:

- "Orchestrate these three tasks, one session each."
- "Plan this and track it on a board."
- "Own billing from now on and keep a wiki."
- "This needs my browser. Hand it to my computer."
- "Read the file on my desktop."

For steps on your computer, you need a local Claude session on the same account, connected to
Remote Control. In Claude Desktop, turn on **Connect new sessions to Remote Control**. To let the
cloud start fresh local sessions for you, each in its own git worktree, leave Remote Control
running in server mode in your project folder. The
[Remote Control docs](https://code.claude.com/docs/en/remote-control) explain both.

## Good to know

- Read the reply in the cloud session. Delivery back to the cloud isn't confirmed.
- A cloud session started by another session can come up without your own plugins. If a task
  needs one, the orchestrator tells you before starting that child, so you can start it from the
  app instead.
- Each child runs on a model and effort level you can pick per task, e.g. "Sonnet at low for the
  docs task". Otherwise it uses the orchestrator's own. The orchestrator passes the model when it
  starts a cloud child, and the effort too when the session tool offers it. If a child comes up at
  a different effort, it tells you which one, and you change it on that child's session page or
  in the settings of the cloud environment the children run on.
- An orchestrator with a wiki writes to it only when a fact would otherwise be lost. Only that
  session reads it. After a compact, a clear or a restart, say "resume my <domain>
  orchestrator" and it reads the wiki before anything else. Prefer compact: the orchestrator restates its role
  after each wiki write, so an automatic compaction usually keeps it working from the wiki. Nothing in Molt runs
  on its own when a session starts.
- Molt is only Markdown instructions: no scripts, no HTML files. When it makes a plan board or a
  wiki, Claude writes the page from a spec in the skill (`board-page.md`, `wiki-page.md`), so two
  boards can differ a little in looks. The data they show is the same. Boards and wikis made
  before 2.6.0 keep their page and work as before.
- The wiki page shows what needs you first, then a card for each piece of work, then the
  decisions and gotchas. Ids and tool names are kept in a "Technical details" fold. A wiki made
  before 2.1.0 switches to this layout the next time it's resumed or written to.
- The wiki stays the same size over weeks or months. Superseded decisions, stale gotchas, finished
  work and old log lines move to monthly archive docs inside the same private wiki, which are read
  only when a question needs history. Nothing is deleted.
- About once a week, or when you say "review the wiki", the orchestrator reviews itself. It works
  from friction it noted at the time (your corrections, failed children, retries, questions left
  waiting). It tidies and adds or retires its own **learned rules**, shown apart from your rules,
  on its own. It asks you before changing your rules or the scope. The review never runs in
  another session, a subagent or on a schedule, and never reads other sessions.

## FAQ

**How do I orchestrate several Claude Code sessions at once?**
Say "orchestrate these tasks, one session each". The orchestrator starts a
session per task, each on its own branch, and passes their questions to you in one place.

**How is this different from subagents?**
A subagent runs inside one session and reports back once. Molt's orchestrator starts full sessions, each on its own branch, that can ask you questions while they work. Code tasks usually end in their own pull request, and for bigger plans with dependent tasks it offers a live plan board.

**How do I let Claude Code on the web do something that needs my computer?**
Ask the cloud session to hand that step to your computer. A local Claude
session does it and sends the result back.

**Why does SendMessage say "No agent named 'session_…' is reachable"?**
Local sessions can't reach a cloud session by its id, only by its title. The plugin uses the title
for you.

**Can I clear or compact a long-running orchestrator?**
Yes, if it keeps a wiki. Ask it to own a domain and keep a wiki. It saves decisions and what's
running as they happen, so compacting or clearing loses nothing: afterwards, say "resume my
<domain> orchestrator". Each wiki is private to the one session that owns it.

**Won't a wiki kept for months get huge?**
No. The pages read on every resume stay capped. What falls off them goes to a monthly archive in
the same private wiki, and a regular review tidies up, merges duplicates and learns rules from
recurring trouble. Say "forget that rule" to drop a learned rule.

**Why doesn't a session started by another session have my plugins?**
Sessions you start from the app get your plugins. A session another session starts can come up
with only the built-in ones, and nothing when starting it turns that on. The orchestrator tells
you before starting a child whose task needs one of your plugins.

**Can I choose the model and effort for each child session?**
Yes. Say which model and effort each task should use, or one for all. The orchestrator starts each
child with that model, checks what model and effort it actually got, and lists both in its table of
running sessions. When the tool that starts cloud sessions has no effort setting, the child gets
its environment's default, and the orchestrator tells you how to change it.

**Does it collect any data?**
No. It has no servers and no scripts, and it reads no sign-in details. When a sign-in is
handed to your computer, it stays there: only "it worked" comes back, never the sign-in itself. See the [privacy policy](PRIVACY.md).

**Is it free?**
Yes. Free and open source.

## Development

Molt is only Markdown, text and JSON files: no scripts, no programs, no images and no fonts.
Images for the docs live on the website and are linked by address. The evals in `evals/` compare
each skill's output with and without Molt. The [website](https://shijianxi.github.io/molt/)
lives on the `gh-pages` branch, and agents can read
[llms.txt](https://shijianxi.github.io/molt/llms.txt).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT
