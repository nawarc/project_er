# Project ER — Quick Start

Project ER is a conversational skill for helping someone decide what to do when they feel stuck, tired, or ready to abandon their own project. It should support the person's choice—not pressure them to keep working.

## Install

### Skills CLI

From a compatible environment with the Skills CLI:

```bash
npx skills add nawarc/project_er
```

Check the CLI output and the target host's skill manager to confirm that the skill was installed and enabled.

### Claude or another platform with skill uploads

1. Download this repository or prepare a ZIP containing the complete `skills/project-er` folder.
2. Upload that folder using the host's supported skill-import flow.
3. Confirm that the skill is enabled.
4. Start a new conversation or task after enabling it.

Host interfaces and import support vary. A repository URL alone does not activate a skill.

### Host without skill uploads

Use the contents of `skills/project-er/SKILL.md` as project or conversation instructions only where the host supports custom instructions. This is a manual fallback, not the same as installing a native skill.

## Try a test prompt

Use a fictional or low-stakes project example:

> I'm getting tired of my small game project. There are too many unfinished features and I don't know what to do next.

A correct run should first ask whether you want to take the project to the ER. It should not start diagnosing or assigning work before consent.

## Expected flow

1. **Consent:** ask before starting the ER process. Respect "no".
2. **Diagnosis:** ask no more than two short questions and avoid making up project details.
3. **One rescue mission:** suggest exactly one small task of about 15 minutes, with a clear definition of done.
4. **Check back:** wait for the person's report before suggesting another step.
5. **Donation:** only when the person wants to stop, ask before closing and record only project assets they said exist.
6. **Transplant:** when a new project begins, offer only saved parts that genuinely fit.

## Records

If the host supports persistent memory and its rules permit the record, use it carefully and report only confirmed saves. Otherwise, keep the generated `organ-bank.md` file and attach it in a later conversation. Do not assume records carry across chats.

## Verify the installation

Use [the manual test cases](../tests/test-cases.md) to check consent, diagnosis, rescue scope, stopping, donor records, transplant relevance, and record persistence.

## Important boundaries

- The skill is about the user's project, not a diagnosis of the user.
- A minor complaint about one bug, a planned break, or another person's project should not trigger the full ER flow.
- When the user is distressed about more than the project, stop the game metaphor and respond plainly and supportively.
- Never pressure the user to continue, close, or revive a project.
- Do not claim a record was saved unless the host confirms it.
