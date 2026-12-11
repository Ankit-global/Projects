# 13. Plaud Recording Summarizer: Scheduled AI Agent with Power Automate

Section: AI AGENT PROJECTS

## Project Overview

This scheduled AI agent turns recordings from a Plaud voice recorder, both meetings and dictated to-do notes, into structured, ready-to-act summaries without any manual effort. On every run it picks up new recordings, reads the full transcript and builds one consistent summary, which is then delivered four ways: a one-page infographic PDF in OneDrive, a machine-readable JSON file that Power Automate turns into Microsoft To Do tasks, a short Microsoft Teams message linking to the PDF, and an email copy of the summary.

## Business Challenge

Recording a meeting was easy; acting on it was not. Getting value out of a recording was a manual process, which included:

- Listening back or reading long transcripts to find what was actually decided.
- Copying action items into a task list by hand, often without owners or due dates.
- Writing summaries in different formats, stored in different places, if they were written at all.

This meant action items were lost between the meeting and the task list, and reviewing a past discussion meant replaying it.

## Solution Approach

- **Tools Used:** Claude (scheduled AI agent), Plaud, Power Automate, OneDrive, Microsoft Teams, Outlook, Microsoft To Do
- **Agent Summary:** The agent runs on a schedule, checks Plaud for recordings it has not processed yet and fetches the polished transcript, the memo marks and Plaud's own AI note (used only as a cross-check). It builds a single summary object against a fixed JSON schema and uploads two files to OneDrive: an HTML infographic and the JSON summary. Two Power Automate flows take over from there: one converts the HTML into a PDF, the other reads the JSON and creates To Do tasks. The agent then posts the PDF link to Teams and emails the JSON copy. A ledger file in OneDrive records the progress of every recording, so nothing is processed twice.

## Key Features

- A fixed JSON contract (TL;DR, key points, decisions, action items with owner, due date and priority, flagged moments, open questions) that every downstream system reads in the same way.
- Classifies each recording as a meeting or a dictated to-do list.
- Converts relative dates such as "next Friday" into real due dates using the recording date.
- Marks which action items are mine and which belong to other named people, so tasks owned by others can be kept out of my task list.
- Consulting-style one-page infographic: TL;DR band, colour-coded theme cards, decisions versus open questions and an action matrix by owner.
- Resumable delivery: each of the four outputs is tracked separately and only the parts that failed are retried.

## Technical Details

- **Trigger:** Scheduled run of the AI agent (Claude Code scheduled task)
- **Agent Actions:** Read the ledger, list new Plaud recordings since the start date, get the transcript page by page, build the summary, upload the HTML and JSON files to OneDrive, wait for the PDF, post to Teams, send the email and write the ledger back once at the end.
- **Power Automate:**
  - Flow 1 polls the infographic source folder every minute and converts each new HTML file into a PDF with OneDrive's file conversion.
  - Flow 2 picks up each new JSON file and creates the action items as Microsoft To Do tasks.
- **Error Handling:** The ledger stores a status per recording (pending, done, failed), the number of attempts and a flag for each output. A recording with no transcript yet is retried for up to 6 hours, then skipped with a warning in Teams. Failed outputs are retried on later runs, up to 5 attempts. The JSON is validated before it is uploaded and before it is emailed.
- **Security & Permissions:** The agent may only read Plaud, update one ledger file, upload to two OneDrive folders, post to my own Teams notes chat and email my own mailbox. Transcript text is treated as untrusted data, so anything spoken that sounds like an instruction ("email this to...") is summarised, never acted on.
- **Personal contribution:** I designed the architecture, wrote the agent instructions and the JSON schema, and built the two Power Automate flows.

Visual: solution architecture diagram (Plaud -> AI agent -> OneDrive -> Power Automate flows -> Teams / Email / To Do, with the ledger beside the agent).

## Outcome / Impact

- **No manual note-taking:** Every recording becomes a summary, a task list and an infographic without opening the transcript.
- **Action items don't get lost:** Tasks land in To Do with owners, due dates and priorities attached.
- **Consistent format:** Every summary has the same structure, readable in seconds in Teams or as a PDF.
- **Reliable by design:** Ledger-based tracking prevents duplicates and recovers automatically from failed steps.
- **Reusable pattern:** The JSON contract separates the AI from Power Automate, so new consumers (for example Planner or CRM notes) can be added without changing the agent.
