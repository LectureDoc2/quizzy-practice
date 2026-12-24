# Adding a practice quiz

You need a GitHub account that has been invited to this repository, and a web
browser. Nothing has to be installed.

**Before you start:**

- Everything here is public, including the correct answers. Remove the
  `secret` property. A practice quiz has no presenter. Never add a quiz that you also use for bonus points or an exam.
- Name only yourself as lecturer, or colleagues who agreed to it.
- Use only texts and pictures you may publish.

## 1. Write the quiz

The documentation page of your Quizzy server (`/documentation.html`) explains how to
write a quiz, also with the help of an AI, and has a tool that checks it. Save it as
an ordinary, not encrypted, JSON file. For the file name, use only the letters a–z,
digits, `-`, `_` and `.`, for example `java-arrays-quiz.de.json`. The limit is 1 MB.

## 2. Upload it

1. Open the folder of your subject, for example [programming](programming/).
2. Choose **Add file → Upload files** and drop the quiz there.
3. Choose **Create a new branch for this commit and start a pull request**, then
   **Propose changes**, then **Create pull request**.

## 3. Add it to the list

A quiz appears only if the `catalog.json` in the same folder lists it.

1. In your pull request, click the name of your branch, below the title (after
   "from"). You now see your version of all files.
2. Open `catalog.json` in the folder of your subject and click the pencil.
3. Add an entry to `quizzes`, with a comma between it and the one before:

   ```json
   {
     "id": "java-arrays",
     "file": "java-arrays-quiz.de.json",
     "lecturer": "Prof. Dr. Jane Doe",
     "lecture": "Programmierung 1",
     "unit": "Java – Felder (Arrays)",
     "description": "Ein- und mehrdimensionale Felder.",
     "keywords": ["Java", "Arrays"],
     "language": "de"
   }
   ```

4. Choose **Commit changes**, and commit to your branch.

Only `id` and `file` are required. The `id` becomes part of the link to the quiz: lowercase
letters, digits and hyphens, not used by another quiz, and best never changed. The
other properties help students find the quiz. What `defaults` at the top of the file
states, such as the language, applies to every entry that does not say otherwise. If a property does
not apply to your quiz, write `null`, for example `"lecture": null`. Write names of
lectures and lecturers exactly as in the other entries.

## 4. Wait for the check, then merge

After a minute or two, the pull request shows whether the check **validate** has passed.

- **It passed:** look at **Files changed** first. A warning there names something that is
  missing, such as the lecture, or that you may not have meant. Then choose **Merge pull request**. The quiz appears on the practice page
  within ten minutes or so.
- **It failed:** click **Details**, then **Summary**. It names the file, the line and
  the reason. Correct the file on your branch, as in step 3; the check runs again.

## Later

- **Correcting a quiz:** open the file, click the pencil, and propose the change in the
  same way.
- **Taking a change back:** open the merged pull request, choose **Revert**, and merge
  the new pull request.
- **A new subject:** add a folder with a `catalog.json` of its own and name it in
  `practice.json`. That file decides what the page shows, so the maintainer has to approve
  this one change.
