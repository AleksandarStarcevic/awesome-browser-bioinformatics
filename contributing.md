# Contribution Guidelines

Thank you for suggesting a tool. This list stays useful only if every entry works and is honestly described, so please check these points before you open a pull request.

## What belongs here

A tool fits the list when all of these are true:

- It deals with protein or nucleic acid structures, molecular docking and ligands, or biological sequences.
- It runs in a web browser or as a web service, with nothing to install on your computer. Google Colab notebooks count.
- It can be used for free. A free tier is fine if it is usable for real work, and the description must name any account requirement, credit limit or non-commercial condition.
- It works today. Open the tool, run its example or a small job, and confirm that you get a result.
- It is maintained. Archived, deprecated or long-broken tools are not added, and existing entries are removed when they stop working.

Commercial tools are welcome if they meet these points. Paid-only tools are not.

## How to add an entry

The quickest way is the **Suggest a tool** form under Issues, which asks for everything below. You can also open a pull request yourself.

- Add one tool per pull request, so each can be checked on its own.
- Put it in the matching section, in alphabetical order.
- Use this format: `- [Tool Name](https://link) - Description.`
- Add the marks from the top of the list right after the link, separated by spaces, when they apply: 🔓 open source, 👤 account needed, 🎓 academic or non-commercial only, 💳 limited free tier with paid plans. For example: `- [Tool Name](https://link) 🔓 👤 - Description.`
- Link to the page where the tool is used, not to a paper or a news post. Leave off a trailing slash in the link.
- Write the description as one sentence that starts with a capital letter and ends with a full stop.
- Say what the tool does, objectively. Leave out marketing words such as "best", "powerful" or "revolutionary", and don't repeat the tool's name in the description.
- If you build or work on the tool you are adding, say so in the pull request. Your entry is reviewed like any other.
- Use a pull request title like `Add Tool Name`.

## Reporting a problem

If a tool is down, has become paid-only or is described wrongly, open an issue or a pull request that fixes or removes the entry, and say what you saw and when.

## Checking the list

Run [awesome-lint](https://github.com/sindresorhus/awesome-lint) before you submit:

```
npx awesome-lint
```

Fix any errors it reports.
