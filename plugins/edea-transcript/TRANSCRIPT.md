# EDEA Transcript — shared reference

The facts both skills in this plugin lean on. Read this before either.

This file has no frontmatter and no description, so it never fires on its own. It's reference,
not a skill.

## What EDEA Transcript is

EDEA Transcript is our own meeting transcriber. It records online calls and room meetings in
the browser, and takes phone recordings by upload. For each meeting it gives a transcript
where every line has a speaker and a time. A person names any voice it couldn't name, on the
web app's review screen. The web app files nothing; filing happens in Claude, with
`transcript-file`.

## Getting connected

Two connectors, each signed in to once per person:

- **The EDEA Transcript connector** — how the skills read meetings and save names and
  filings. It ships with this plugin, so installing the plugin adds it wherever plugins run.
  The first use opens a sign-in: the staff Google account, then **Allow**. The address is
  public on purpose; only a staff account can sign in, and only Claude can connect. In
  claude.ai in a browser or on the phone, where plugins don't run, each person adds it once
  as a custom connector, as the app's docs page "Connect your Claude to EDEA Transcript"
  shows.
- **Atlassian's connector** — how the skills read and write the Brain. It ships with
  `edea-confluence`, and both skills here build on that plugin's rules. If `edea-confluence`
  isn't installed, stop and ask the user to install it (`/plugin install edea-confluence@edea`).

If the EDEA Transcript connector's tools aren't available, say so and stop: in Claude Code,
ask the person to run `/mcp` and sign in to `edea-transcript`; in claude.ai, point them to the
app's page "Connect your Claude to EDEA Transcript". Never rebuild a meeting from
memory or from a pasted fragment.

## The connector's tools

| Tool | What it gives or does |
| --- | --- |
| `list_meetings` | The team's meetings, newest first: id, title, date, length, status, who recorded it, how many voices are unnamed, and its link in the web app |
| `get_meeting` | One meeting: its voices (each as a key such as `call:speaker_1`) with their names and where each name came from, whose voice profile an unnamed voice sounds like, the summary's state, the pages it was filed to, and its link in the web app |
| `get_transcript` | Every line, in order: number, start time, voice key, speaker and text, plus the summary. A long meeting comes in parts — see "Read all of it" |
| `list_team` | The team members a voice can be named after, with their emails |
| `name_voice` | Saves a name a person gave a voice, for the whole meeting |
| `move_line` | Gives one line to another voice on the same track |
| `edit_summary` / `revise_summary` | Replaces the app's summary with given text / has the app rewrite it with requested changes |
| `rename_meeting` | Changes a meeting's title |
| `record_filing` | Saves the links of the pages just created and marks the meeting filed |

A meeting's status is one of `processing`, `ready`, `filed` or `failed`. Only a `ready` or
`filed` meeting has a transcript to read. Every tool that changes something changes it for the
whole team, in the person's name: show what will change and wait for a yes first.

## Publishing a long transcript page

A full transcript page is 95–380 KB, often too big to pass through Atlassian's connector in one
call.

- **With a shell (Claude Code)**, use `scripts/filing.mjs` at the root of this plugin, through
  the Confluence REST API with the person's own API token — the same three variables as
  `edea-confluence`'s `scripts/brain.mjs`. Write `get_transcript`'s lines, every part, to a
  `transcript.json` as `{"lines": [{"start": <start_seconds>, "voice": "<voice>", "text":
  "<text>"}, …]}`, and its `speakers` to a `names.json` as `{"<voice>": "<speaker>", …}`.
- **Without a shell (claude.ai, the desktop or phone app)**, create the transcript page through
  Atlassian's connector in consecutive parts by time, as `transcript-file` says.

| Command | What it does |
| --- | --- |
| `build-notes` | Turns the notes draft, written in a small line markup, into a right-to-left page body |
| `build-transcript` | Builds the transcript page from `transcript.json` and a voice → name file; with a cuts file, it replaces the parts the person chose to cut with a marker |
| `create-page` | Creates one page; refuses when the space already has a page with that title |
| `patch-page` | Makes exact text replacements, each matching once; without `--apply` it only writes the new body to a file; `--apply` refuses if the page changed since then |

The usage and the markup are in the script's header. The scripts don't replace the yes: the
build commands only write local files, and `create-page` and `patch-page` run only after the
person said yes to exactly what they write.

## Finding a meeting

- **From a link** to the meeting in the web app — the meeting id is in the link.
- **Without a link** — "my last meeting", "yesterday's call" — call `list_meetings`, show the
  candidates (title, date, duration, status) and ask which one is meant. Confirm before doing
  anything with it.
- **Not `ready` yet** — say what state it's in and stop. A `failed` meeting is retried from
  the web app, not from here.

## Read all of it

Read the whole transcript, from the first line to the last, before drafting anything.
`get_transcript` returns up to 400 lines at a time: **call it again with `from_line` set to the
`next_from_line` it gave, until `next_from_line` is null.** A part can still overflow the tool
result and be saved to a file instead: read that file in sequential chunks until all of it has
been read. Work written from a partial read silently drops whatever was in
the unread part, and that is exactly where a changed decision tends to sit.

If the meeting also carries a summary, read it too, but treat the transcript as the ground
truth. A point in the summary that the transcript doesn't support is left out. A point in the
transcript that the summary missed is kept.

If some part can't be read, say which part (by time) and carry on honestly.

## Names

Names here are reliable by design. Each name has a source: the recorder's own microphone,
a team member's voice profile, or a person. The system never guesses one. So:

- **The transcript page carries every line's speaker.** That's what it is for.
- **A voice that is still unnamed** blocks filing until it's handled. The connector calls it
  `Voice 1`, `Voice 2` and so on, as the app's meeting page does. Offer two ways: the
  meeting's page in the web app, through its link from `get_meeting`, where the person can
  listen to each voice; or a name the person types now, saved with `name_voice` — with the
  email from `list_team` for a team member, without one for a guest. If nobody knows the
  voice, it stays `Unnamed voice 1`, `Unnamed voice 2` and so on on the transcript page. Never
  take a name from what was said in the meeting, even when someone is addressed by name.
- **The notes page body still names nobody**, by the house rule for Meeting notes. Names
  appear once, in the participants row of the Meeting details table.
- **Action-item owners come from the person filing**, never from who spoke.

## The words can be wrong

The transcript is machine speech-to-text. Numbers, names of things and short English terms
inside Hebrew speech are where it slips most. When a single line carries weight — a figure,
a date, a product or vendor name that would change a Brain page — quote it with its time,
and ask the person to confirm it before it goes anywhere. Offer the meeting's link so they
can listen to that moment.

## Quoting the meeting

Wherever a skill points at the meeting as evidence — in chat or in a proposal — it gives the
time and the quoted words: `[00:42:10] "…"`. In chat the speaker may be named, since names
here are reliable. On a Brain page, quotes and names stay out; the page points at the meeting
notes instead.
