# Citation Checker

Checks every citation in a document. For each reference it:

- confirms the paper exists and that its details (authors, title, year, venue, DOI) are right;
- reads the cited paper if it can get it, or says plainly that it couldn't;
- judges whether the paper supports what the document says it does, or looks like the wrong source;
- rates how relevant the paper is to the document.

It ends with a report: a summary, a list of problems to fix (most serious first), a full table of every citation, and a list of papers it couldn't reach.

## How to use it

### Option 1: any AI assistant

1. Open [`Prompt.md`](Prompt.md).
2. Copy everything below the horizontal line.
3. Paste it into the assistant of your choice, as a system prompt, custom instructions, project instructions or your first message.
4. Give it your document, plus PDFs of any cited papers you already have.

### Option 2: one click into Claude (Claude desktop app)

- **Mac:** double-click **`Ask the Advisor.app`**.
- **Windows:** double-click **`Ask the Advisor.bat`**.

This opens a new Claude session in this folder that follows `Prompt.md`. Claude asks you to confirm the folder, and the first message is typed in for you. Nothing is sent until you press Enter. You need the [Claude desktop app](https://claude.ai/download).

A good way to work: put your draft and any cited PDFs in a `private/` folder here, then tell Claude where they are. `private/` is kept out of git. The launcher's first message tells Claude not to change files, so the report appears in the conversation. If you want it saved, ask Claude to save it in `private/`.

The launchers are general purpose. They work unchanged in any folder that has a prompt file, and you can rename them (for example, to "Check Citations"). On a Mac, if macOS refuses to open the app the first time, right-click it and choose **Open**, or rebuild it with `bash launcher/build.sh`.

## Limits

- It can only read papers it can reach. Paywalled papers usually come back as "abstract only" or "cannot verify". Supply the PDFs yourself for the best results.
- Its verdicts are an AI's reading of the sources. Check every "does not support" and "wrong source" yourself before acting on it.
- Long reference lists are checked in batches. If it stops partway, ask it to continue.
- Results can vary a little between runs.

## Safety notes

- Your drafts are unpublished. Use an AI tool your institution has approved for confidential research material, not a free consumer tool that may keep or train on your text.
- The prompt tells the assistant to look up papers by their reference details only, never by passages from your draft.
- Never paste library logins or other credentials into the conversation.

## What's here

| File | What it is |
|---|---|
| `Prompt.md` | The citation-checking prompt, for any AI assistant. |
| `Ask the Advisor.app` | Mac launcher for the Claude desktop app. It works with any prompt. |
| `Ask the Advisor.bat` | Windows launcher for the Claude desktop app. It works with any prompt. |
| `launcher/open-prompt.sh` | What the Mac launcher runs to find the prompt and open Claude. |
| `launcher/main.applescript` | Source for the Mac launcher. |
| `launcher/build.sh` | Rebuilds the Mac launcher with macOS's built-in tools. |
| `.gitignore` | Keeps `private/` (your drafts and reports) out of git. |

## License

Not yet chosen.
