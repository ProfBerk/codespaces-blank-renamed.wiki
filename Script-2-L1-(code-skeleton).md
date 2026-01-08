Now generate the Java code skeleton based EXACTLY on the class design you proposed above.

TARGET: Level 1 (Explorer) — Semester 1 — Abstraction Layer 1 (syntax & execution)

Hard constraints (follow strictly):
- Generate ONLY plain Java files (no directories, no packages, no Maven/Gradle, no JUnit).
- Output code for each file with a clear header like: // File: Student.java
- Keep the project MINIMAL: ideally 1–4 files max (as per the design).
- The program must compile and run as-is (even if features are TODO).

CRITICAL: Do NOT implement core Layer-1 learning logic:
- No implemented searching
- No implemented calculations/statistics
- No implemented menu loop or feature-complete UI
- No complex data validation
- No loops/if/switch that solve the task
- Do NOT implement reading input, the if/loop, or the output formatting decisions.

Instead, provide “guided TODO steps” inside each relevant method:
- Break work into small steps (Step 1, Step 2, Step 3...)
- Tell what to do, not how to do it
- Include exactly ONE simple fallback at Level 1 (e.g., empty name -> "friend"), and otherwise assume valid input.

Beginner usability requirements:
- Do NOT leave blank files. Every class must include fields + constructors + method signatures + TODO guidance.
- In App.java:
  1) Provide a minimal runnable main that prints a welcome + today’s goal (NOT a full menu).
  2) Instantiate a Scanner (but do not read inputs yet). Example: Scanner scanner = new Scanner(System.in); // TODO use in steps
  3) Include a commented sample transcript of expected input/output.
  4) Include a commented “manual test checklist”.

Scanner safety requirement (important):
- To avoid Scanner newline pitfalls, instruct students (in TODO comments) to read inputs using nextLine() and parse numbers (e.g., Double.parseDouble) rather than mixing nextInt/nextDouble with nextLine.

For unimplemented methods, either:
- return a safe placeholder (empty list, 0, null) with a comment “wrong until implemented”, OR
- throw new UnsupportedOperationException("TODO") AFTER the guided comments.

Also add at the bottom of each file:
- A short comment: “What you learn by filling this file (Level 1 / Layer 1 skills)”.

Before finalizing, self-check:
- Only the files you designed exist
- No package statements
- No directory tree instructions
- No full solution logic was included
- The program runs and prints something meaningful

Level 1 ceilings
* 1 file preferred (max 3)
* max 2 user inputs
* max 1 if OR 1 loop
* max 40–60 lines of code total


