# Run the kit with parallel Claude Code sessions

For the agent (or person) that starts the run. You are the operator: you start `run_claude.py`,
watch it and report. You do not answer any question yourself, you do not read `items/`, `read/` or
the answers, and you never edit files in `results_claude/`. The sessions that the script starts read
`PROMPT.md` on their own; Part 1 of that file (the coordinator) is replaced by this script.

## 1. Before the first run

Work in the folder that holds this file. It must lie outside any other project folder.

1. `python3 --version` and `claude --version` must both work.
2. Find out how Claude Code signs in on this machine, without printing any key or token.
   - Claude account: nothing more to do.
   - Amazon Bedrock: these must be exported in the shell that starts the script:
     `CLAUDE_CODE_USE_BEDROCK=1`, `AWS_REGION`, and `AWS_PROFILE` if a profile is used. If the AWS
     login has expired, ask the person to run `aws sso login`.
3. Choose the exact name of **Claude Sonnet 5.6**. Do not take another model without asking the person.
   - Claude account: `claude-sonnet-5-6`
   - Bedrock: usually `global.anthropic.claude-sonnet-5-6` or `us.anthropic.claude-sonnet-5-6`. If
     neither works, ask the person for the inference profile id of Sonnet 5.6 in their account.

## 2. Test with one batch

    python3 run_claude.py --model MODEL --test

It must end with `batch-001 OK`. Then check that the sessions can open web pages:

    claude -p "Use WebFetch on https://www.ebi.ac.uk/ols4/api/search?q=hepatocyte&ontology=cl and reply with the CL id of hepatocyte, or with the error." --model MODEL --allowedTools WebFetch

The answer must be CL:0000182, read from the page. WebSearch does not exist on Bedrock; WebFetch is
enough. If WebFetch fails, stop and tell the person: the kit must not be run without web access.

Tell the person the cost that the script printed for the test batch. All 234 batches cost roughly
200 to 250 USD at list price, billed to the AWS account on Bedrock. **Go on only when the person
agrees.** The script stops by itself at 300 USD (`--max-usd`).

## 3. The full run, eight sessions at a time

    nohup python3 run_claude.py --model MODEL --parallel 8 > run.log 2>&1 &

On a Mac, put `caffeinate -i` before `python3` so that the computer stays awake. Start the script
only once: it runs the eight sessions itself. Expect one to three hours.

- Progress: `python3 run_claude.py --status` and `tail run.log`. Look every 10 to 15 minutes.
- When it stops (usage limit, expired login, restart), solve the cause and start the same command
  again. Finished batches are kept.
- If many sessions fail with a rate limit, use `--parallel 4`.
- Keep the same model and effort to the end; the script refuses a change.
- A batch stopped by a safety filter is written to `results_claude/blocked.txt` and skipped. Do not
  retry it, reword it or answer it yourself. It is handled elsewhere.
- Never turn off the permission checks (`--dangerously-skip-permissions`). The script allows exactly
  what the task needs.

## 4. At the end

Run `python3 run_claude.py --status`, then zip the whole folder `results_claude/`. Report to the
person: batches finished, batches blocked, the cost, the exact model name and the effort. The results
go back to the person directly. **Do not upload `results_claude/` to a public repository**: it holds
the answers of a benchmark.
