# Console Quiz System (C# / .NET)

A console-based Quiz System that loads multiple-choice questions from a text
file, evaluates the user's answers, tracks the score, and stores results
persistently in `results.txt`.

## Features

- Loads quiz questions from `questions.txt` (one question per line, pipe-delimited)
- Displays questions one at a time with options **A, B, C, D**
- Accepts and validates user answers (accepts a skip option, `S`)
- Calculates and displays the final score and percentage
- Assigns a letter grade based on percentage
- Saves each attempt (student name, score, percentage, date, time) to `results.txt`
- Lets the user replay the quiz or exit after finishing
- Shows the correct answer for every question answered incorrectly (or skipped)
- Handles invalid/empty input gracefully with clear error messages, without crashing

## Project Structure

```
QuizSystem/
├── Program.cs        # Main application logic
├── QuizSystem.csproj # .NET project file
├── questions.txt     # Question bank (editable)
├── results.txt       # Created automatically after the first quiz attempt
└── README.md
```

## Requirements

- [.NET SDK 8.0](https://dotnet.microsoft.com/download) or later
  (Program.cs uses only standard C# / .NET features, so it will also run
  on .NET 6/7 — just edit `<TargetFramework>` in `QuizSystem.csproj` if needed.)

## How to Run

1. Open a terminal in the `QuizSystem` folder.
2. Restore/build and run:

   ```bash
   dotnet run
   ```

   The first `dotnet run` will automatically build the project.

3. Follow the on-screen prompts:
   - Enter your name.
   - For each question, type **A**, **B**, **C**, or **D**, or **S** to skip.
   - After the last question, view your score, percentage, grade, and a
     review of every question you got wrong (with the correct answer shown).
   - Choose **Y** to retake the quiz (questions are re-shuffled) or **N** to exit.

## Editing / Adding Questions

Each line in `questions.txt` uses this pipe-delimited format:

```
Question Text|Option A|Option B|Option C|Option D|CorrectLetter
```

Example:

```
What does RAM stand for?|Random Access Memory|Read Access Memory|Run Active Memory|Rapid Access Module|A
```

Rules:
- Exactly 6 fields separated by `|`.
- `CorrectLetter` must be one of `A`, `B`, `C`, or `D` (case-insensitive).
- Blank lines and lines starting with `#` are ignored (you can use `#` for comments).
- Malformed lines are skipped automatically with a warning, so one bad line
  won't crash the whole program.

## Results File Format

Every completed attempt appends one line to `results.txt`, for example:

```
Name: Garvit | Score: 8/10 | Percentage: 80.00% | Date: 2026-07-23 | Time: 14:05:32
```

`results.txt` is never overwritten — new attempts are always appended, so it
builds up a persistent history of every quiz taken.

## Error Handling Covered

- Missing or unreadable `questions.txt` → clear error message, program exits gracefully.
- Empty question bank → clear error message, no crash.
- Malformed question lines → skipped individually with a warning; the rest of the quiz still loads.
- Empty name input → re-prompted until valid.
- Invalid answer input (not A/B/C/D/S, or empty) → re-prompted with an explanation.
- Invalid replay input (not Y/N) → re-prompted.
- Failure to write `results.txt` (e.g. permissions issue) → caught and reported without crashing the app.

## Notes

- Questions are shuffled each time the quiz is run/replayed, so repeat
  attempts don't show questions in the same order.
- You can freely expand `questions.txt` with as many questions as you like;
  the program adapts automatically.
