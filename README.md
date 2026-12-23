# Practice quizzes for Quizzy

Quizzes with which students practise on their own, on the practice page of a
[Quizzy](https://github.com/LectureDoc2/quizzy) server. A change merged here
appears there by itself, usually within ten minutes.

- **To add or change a quiz**, see [CONTRIBUTING.md](CONTRIBUTING.md).
- **Everything here is public**, including the correct answers.

| File | Content |
|---|---|
| `practice.json` | The subjects, in the order in which students see them |
| `<subject>/catalog.json` | The quizzes of a subject: title of the lecture, lecturer, keywords |
| `<subject>/*.json` | The quizzes |
| `.quizzy-version` | The version of Quizzy that checks pull requests (a tag or commit). Keep it the same as on the server |

## What the check looks at

Every pull request is checked by the workflow [Validate](.github/workflows/validate.yml): all
catalogs and all quizzes, by the code the server uses. Findings are shown next to the files in the
pull request (**Files changed**), and all of them on the page of the run (**Summary**).

| | `practice.json`, `catalog.json` | Quizzes |
|---|---|---|
| ✗ **Fails**: does not work | Not valid JSON; a wrong value, such as `"language": "german"`; an `id` used twice; a quiz file that does not exist | Not valid JSON; a missing or wrong value, such as a question without an answer; larger than 1 MB; an unsuitable file name; a `secret` property |
| ✗ **Fails**: would be ignored | An unknown or misspelt property; a property given twice; a catalog that `practice.json` does not include | An unknown or misspelt property; a property given twice; a quiz that no catalog lists |
| ! **Warning**: missing | `category`, `description`, `lecturer`, `lecture`, `unit`, `keywords`, `language` | `title`, `showCorrectAnswers` |
| ! **Warning**: worth a look | Two spellings of the same lecture, lecturer or category | Formulas that lost a backslash, patterns that let students guess, and other advice |

If something is missing on purpose, say so, and the warning disappears: `"lecture": null` in the
catalog, `"showCorrectAnswers": false` in the quiz.

The check cannot tell whether an answer is right.

To check everything on your own machine, in a checkout of Quizzy:

```bash
pnpm validate-practice /path/to/this/directory
```

To try the quizzes there, start the backend with
`PRACTICE_CATALOG=/path/to/this/directory/practice.json`.

To run a server that follows this repository, or one of your own, see
[DEPLOY.md, section 11d](https://github.com/LectureDoc2/quizzy/blob/main/docs/operations/DEPLOY.md).
