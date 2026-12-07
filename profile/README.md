<p align="center">
  <img src="logo.png" alt="Scheff of Staff logo: concentric arcs around an orange dot" width="120">
</p>

<h1 align="center">Scheff of Staff</h1>

<p align="center">
  <b>A personal chief of staff that runs on your own machine.</b><br>
  Capture anything, get a morning brief, research a question, keep a reading list,<br>
  and write in your own voice. Your notes stay in a folder of Markdown you own.
</p>

<p align="center">
  <a href="https://github.com/scheff-of-staff/scheff-of-staff#try-it-the-one-command-demo"><b>Try the demo</b></a> ·
  <a href="https://github.com/scheff-of-staff/scheff-of-staff"><b>Main repo</b></a> ·
  <a href="https://github.com/scheff-of-staff/scheff-of-staff/blob/main/docs/roadmap.md"><b>Roadmap</b></a>
</p>

---

### What it does

- **Capture** a thought, link or task from the dashboard, a phone shortcut or an email, and it's filed and tagged.
- **Morning brief**: what's on your plate, what came in overnight, what to read.
- **Research**: ask a question and get a cited report that a separate review pass checks before you see it.
- **Reading list**: a daily queue from the web, feeds and newsletters, filtered by what you care about.
- **Writer**: draft long pieces and have them polished *in your voice*, matched to a short profile and a few samples of your own writing.

### How it's built

- **Local-first.** It runs on a small home server you control (the demo runs on a laptop). Everything it knows lives in a plain Markdown folder you can open in Obsidian or any editor.
- **Private by design.** No public exposure, mail is read-only, and content from email and the web is treated as untrusted, never as instructions.
- **Small pieces.** Each package runs on its own against a folder or an HTTP API, and they plug together through documented contracts.
- **Bring your own model.** Cloud models through a LiteLLM gateway today, local models later.

### Try it in one command

```
git clone https://github.com/scheff-of-staff/scheff-of-staff
cd scheff-of-staff
make demo
```

Fictional data, a stub model, no API key, everything on `127.0.0.1`. You need Docker and Python 3.

### The repos

| Repo | What it is |
|---|---|
| [scheff-of-staff](https://github.com/scheff-of-staff/scheff-of-staff) | The hub: dashboard, workflows, deployment, and the one-command demo. Start here. |
| [scheff-writer](https://github.com/scheff-of-staff/scheff-writer) | A writing surface that polishes drafts in your own voice, with sources and revision history. |
| [scheff-reader](https://github.com/scheff-of-staff/scheff-reader) | A daily reading list: queue, saved library and archive, one Markdown file per item. |
| [scheff-intake](https://github.com/scheff-of-staff/scheff-intake) | Inbound mail gateway: reads mail (Gmail, read-only) and routes each message to the right package. |
| [scheff-forager](https://github.com/scheff-of-staff/scheff-forager) | Gathers evidence for research: finds, fetches, extracts and scores sources. |
| [scheff-runner](https://github.com/scheff-of-staff/scheff-runner) | Runs research projects: evidence in, a cited, reviewed report out. |
| [scheff-coder](https://github.com/scheff-of-staff/scheff-coder) | Works a coding task from the vault in a sandbox and opens a draft pull request. In progress. |
| [scheff-secrets](https://github.com/scheff-of-staff/scheff-secrets) | Keeps the hub's secrets encrypted on the server, with a recovery key you hold; no value is ever printed. |

Apache-2.0. Early days: one maintainer, a working system, and lots on the [roadmap](https://github.com/scheff-of-staff/scheff-of-staff/blob/main/docs/roadmap.md). Issues and ideas are welcome.
