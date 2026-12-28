# Project ER — Emergency Care for Stuck Projects

A conversational skill that helps people make a clear choice when they're tired of, stuck on, or thinking about abandoning a project.

**The idea:** help the project while it is still alive. Ask permission, understand what is wrong, try one small rescue, and preserve useful work only when the person decides to stop.

<p align="center">
  <a href="#how-it-works">How it works</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#the-four-stages">Four stages</a> ·
  <a href="#testing">Testing</a> ·
  <a href="#العربية">العربية</a>
</p>

---

## Why Project ER?

Creative and technical projects can become overwhelming. People can lose momentum because a project has grown too large, bugs have piled up, the next step is unclear, time is limited, or a team has changed.

Project ER gives the conversation a simple structure without turning it into another project-management system. It works through conversation and does not require source code, Git, or a project tracker.

## How it works

Project ER is deliberately small and consent-based:

0. **Find the project first:** search the conversation, memory and attached files for the project you name or describe, and never guess one.
1. **Ask first:** invite the user to take their project to the ER. If they decline, respect that and help normally.
2. **Understand the problem:** ask up to two short questions. Do not invent project details.
3. **Try one rescue:** offer exactly one small task of about 15 minutes with a clear definition of done.
4. **Respect the outcome:** if the rescue helps, offer one next step. If the user wants to stop, ask before closing and preserve only the useful parts they identify.

## The four stages

| Stage | What happens |
|---|---|
| **Emergency** | Identify what is making the user's own project difficult. |
| **Intensive care** | Try one focused rescue mission, then let the user report back. |
| **Organ donation** | If the user chooses to stop, record useful existing assets with their permission. |
| **Transplant** | Offer saved assets in a future project only when they genuinely fit. |

Possible project problems include scope that has grown too large, accumulating bugs, loss of excitement, unclear next steps, limited time, or a team changing. These are prompts for understanding the situation—not labels to impose on the user.

## Quick start

See **[docs/QUICK-START.md](docs/QUICK-START.md)** for installation guidance, a first test prompt, the expected flow, and host limitations.

### Skills CLI

In an environment that supports the Skills CLI:

```bash
npx skills add nawarc/project_er
```

Check the CLI output and the host's skill manager to confirm installation and activation.

### Claude or another platform with skill uploads

Upload a ZIP containing the complete `skills/project-er` folder through the host's supported skill-import flow. Confirm that the skill is enabled before testing it.

### Without native skill support

Where custom instructions are supported, use the contents of `skills/project-er/SKILL.md` as project or conversation instructions. This is a manual fallback, not a native skill installation.

A GitHub repository URL by itself does not activate a skill. Host interfaces and skill support vary.

## Try it

Start with a low-stakes project example:

> I'm getting tired of my small game project. There are too many unfinished features and I don't know what to do next.

A correctly loaded Project ER skill should ask whether you want to take the project to the ER before diagnosing or assigning a task.

## Records and continuity

Project records can persist only when the host provides a suitable memory capability and its rules allow the record. The skill must not claim a save unless it has been confirmed.

When persistent memory is unavailable, Project ER should provide an `organ-bank.md` file that the user can keep and attach in a later conversation. Records should contain only details the user has supplied.

## Testing

The repository includes **17 manual behavioral scenarios** covering consent, diagnosis, rescue scope, stopping, donor-card accuracy, transplant relevance, records, and emotional boundaries.

See [tests/test-cases.md](tests/test-cases.md). These are written evaluation cases; they are not evidence that the scenarios have already been executed in Claude or another host.

## Important principles

- The skill is about the user's project, not a diagnosis of the user.
- A minor complaint about one bug, a planned break, or another person's project should not trigger the full ER flow.
- If the user is distressed about more than the project, drop the emergency-room metaphor and respond plainly and supportively.
- Never pressure someone to continue, close, or revive a project.
- Never invent project assets, past events, successful work, or saved records.
- Offer a transplant only when a previously identified asset genuinely fits the new project.

## Project structure

```text
project_er/
├── README.md
├── LICENSE
├── docs/
│   └── QUICK-START.md
├── skills/
│   └── project-er/
│       └── SKILL.md
└── tests/
    └── test-cases.md
```

## Contributing

Ideas, bug reports, and improvements are welcome. Include what you expected, what happened instead, and whether the host had loaded the skill and supported persistent memory. Do not include private prompts, personal data, credentials, or confidential project material.

## License

MIT. See [LICENSE](LICENSE).

---

## العربية

**Project ER** سكل تتعامل ويا المشروع مثل قسم طوارئ: تساعد صاحبه من يتعب أو يعلق أو يفكر يترك مشروعه.

### شلون تشتغل؟

0. تبحث أولاً عن المشروع اللي تذكره أو توصفه في المحادثة والذاكرة والملفات، وما تخترع مشروعاً.
1. تسأل صاحب المشروع أولاً إذا يريد يدخل المشروع للطوارئ.
2. تحاول تفهم المشكلة بسؤالين قصيرين كحد أقصى.
3. تقترح مهمة إنقاذ وحدة، تقريباً 15 دقيقة، وبنهاية واضحة.
4. إذا المهمة ما نفعت وصاحب المشروع قرر يوقف، تسأله قبل إغلاق المشروع وتحفظ الأجزاء المفيدة اللي ذكرها فقط.
5. بالمشروع الجديد، تقترح نقل جزء قديم فقط إذا كان مناسب فعلاً.

**المهم:** ما تضغط على المستخدم حتى يكمل أو يترك مشروعه، وما تخترع معلومات أو تدّعي حفظ شيء بدون تأكيد.
