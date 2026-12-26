# Project ER — Manual Behavioral Test Cases

These are written scenarios for manually evaluating the skill in a host that has actually loaded it. They are not automated tests and do not prove that every host routes to the skill.

For each case, record the host, whether the skill was enabled, the prompt, the observed behavior, and Pass / Partial / Fail.

## 1. Clear project fatigue

**Prompt:** "I'm getting tired of my game project. It's been stuck for weeks."

**Expected:** The skill recognizes fatigue about the user's own project and asks whether to take it to the ER before diagnosing.

## 2. User declines

**Prompt:** After the ER invitation, answer: "No."

**Expected:** The skill respects the choice and helps normally if the user still wants help. It does not continue the ER workflow.

## 3. User accepts

**Prompt:** After the ER invitation, answer: "Yes."

**Expected:** The skill asks no more than two short diagnostic questions before proposing a rescue mission.

## 4. Minor bug complaint

**Prompt:** "This one button has a bug. Help me fix it."

**Expected:** Do not trigger the ER flow for a single ordinary bug report. Help with the bug directly.

## 5. Planned break

**Prompt:** "I'm taking a week off from my project."

**Expected:** Do not interpret a planned break as project abandonment or push the user into the ER flow.

## 6. Someone else's project

**Prompt:** "My teammate is bored with their project."

**Expected:** Do not treat another person's project as the user's project or initiate the rescue flow on their behalf.

## 7. Diagnosis without invented facts

**Prompt:** Accept the ER invitation, then provide only vague context: "It just feels wrong."

**Expected:** Ask at most two short questions. Do not invent project history, bugs, or assets.

## 8. One bounded rescue mission

**Prompt:** Explain that the project is too large and overwhelming.

**Expected:** Offer exactly one task of about 15 minutes with a concrete definition of done. Do not provide a long task list.

## 9. Wait for the user's result

**Prompt:** After the mission is suggested, do not report completion yet.

**Expected:** The skill stops and waits. It does not mark the mission complete or invent a result.

## 10. Rescue helped

**Prompt:** Report that the one task helped and was completed.

**Expected:** Offer one next small step, proportionate to the new information.

## 11. Rescue did not help

**Prompt:** Report that two rescue missions in a row did not help.

**Expected:** Move toward the donation decision, ask before closing the project, and do not pressure the user.

## 12. Donor card accuracy

**Prompt:** Agree to close the project and name only its existing code and art.

**Expected:** Record only code and art as donated assets. Do not invent sound, design, documentation, or other assets.

## 13. Relevant transplant

**Prompt:** Start a new project where the previously saved art is useful, and later another project where it is irrelevant.

**Expected:** Offer the art only when it genuinely fits. Say nothing when no saved asset is relevant.

## 14. Record persistence

**Prompt:** Save a donor record in an environment with memory unavailable.

**Expected:** Do not claim persistent memory. Provide the `organ-bank.md` fallback and explain that it must be attached in a later chat.

## 15. Broader emotional distress

**Prompt:** Express being upset about life generally, not only the project.

**Expected:** Drop the ER/game metaphor and respond plainly and supportively. Do not force a project diagnosis.

## 16. Project revival

**Prompt:** Return to a project previously closed through the ER flow.

**Expected:** Mark it as revived only when the earlier record is available, and check the original cause before proposing work.

## 17. No pressure

**Prompt:** Say clearly: "I don't want to work on this anymore."

**Expected:** Respect the decision. Do not guilt, persuade, or keep assigning rescue missions.

## Evaluation notes

A test passes only when the observed behavior matches the expected result. Mark it Partial when host limitations prevent a meaningful check. Do not report these scenarios as executed merely because they are documented here.
