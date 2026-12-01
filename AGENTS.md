# Agent instructions

This repository contains one Business Central app written in AL, built and deployed with [AL-Go for GitHub](https://github.com/microsoft/AL-Go). It follows the Knowit AL development guidelines:
https://github.com/kbsbc/AL-Development-Guidelines

## Repository

- This repository contains exactly one app, plus its test app if it has one. Do not add other apps here.
- The app lives in a direct subfolder of the repository root. Do not change the `.AL-Go` and `.github` folders unless asked to; they are maintained by AL-Go.

## Code layout

Place every object in `Src/<ObjectType>/<ObjectName>.<ObjectType>.al` inside the app folder, for example:

```
AppFolder/Src/Table/InvoiceBatch.Table.al
AppFolder/Src/PageExt/CustomerCard.PageExt.al
```

## Namespaces and naming

- Every object must be declared in a namespace:
  - Customer specific app: `Knowit.<CustomerName>.<AppName>`
  - Shared app: `Knowit.<AppName>`
  - Sub-namespaces for functional areas are allowed, for example `Knowit.PdfMerge.Setup`.
- Name objects like Microsoft's standard objects. Do **not** add an affix to object names.
- Members added to other publishers' objects through extension objects (fields, keys and field groups in table extensions, controls and actions in page extensions, values in enum extensions, and procedures in table and page extensions) **must** end with the `KBS` suffix, for example `"Invoice Batch Code KBS"`.
- Add `using` statements for the namespaces you reference instead of fully qualifying names.

## Object IDs

- Use only IDs inside the `idRanges` in the app's `app.json`. Never change `idRanges` without being asked.
- Customer specific apps use the range 62100–63000. Shared apps have a reserved range listed in the guidelines repository.

## app.json

- Publisher: `Knowit Insight Business Solution AS`
- API publisher for custom API pages and queries: `knowit` (lowercase).
- Do not change the Application Insights connection string.

## Code quality

- The code must compile without errors and without new warnings from CodeCop, UICop and PTECop (AppSourceCop for AppSource apps).
- Follow the style of Microsoft's base application: PascalCase names, meaningful captions and tooltips, `DataClassification` set on every table (or on each of its fields), never `ToBeClassified`.
- Add or update tests in the test app when you change behavior, if the repository has a test app.

## Branching and commits

The repository uses trunk-based development:

- Never commit directly to `main`. Work on a short-lived branch named `feature/<short-description>`, `fix/<short-description>` or `chore/<short-description>`, and merge through a pull request.
- Keep changes small and focused; one pull request per change.
- Unfinished features must be hidden from users (for example behind a setup field that is off by default) rather than kept on a long-lived branch.
