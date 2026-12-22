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

To check everything on your own machine, in a checkout of Quizzy:

```bash
pnpm validate-practice /path/to/this/directory
```

To try the quizzes there, start the backend with
`PRACTICE_CATALOG=/path/to/this/directory/practice.json`.

To run a server that follows this repository, or one of your own, see
[DEPLOY.md, section 11d](https://github.com/LectureDoc2/quizzy/blob/main/docs/operations/DEPLOY.md).
