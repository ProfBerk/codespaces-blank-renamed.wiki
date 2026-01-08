Now generate the Java code skeleton based EXACTLY on the class design you proposed above.

TARGET: Level 2 (Syntax Practitioner) — Semester 1 later — Abstraction Layer 1 deepening

Hard constraints (follow strictly):
- Generate ONLY plain Java files (no directories, no packages, no Maven/Gradle, no JUnit).
- Output code for each file with a clear header like: // File: Student.java
- Keep the project SMALL: 2–5 files max (as per the design).
- The program must compile and run as-is (even if features are TODO).

CRITICAL: Do NOT implement the core learning logic students must practice at Level 2:
- Do not implement the menu loop logic (while/switch) that drives the program
- Do not implement searching logic
- Do not implement statistics calculations
- Do not implement array processing logic
- Do not implement formatting tricks (printf) beyond very basic prints
- Do not implement helper method bodies that contain the key algorithm
- Do not implement the menu loop, parsing/dispatch, array insertion, eligibility logic, or listing loop.

Instead, provide “guided TODO steps” inside each relevant method:
- Break work into small steps (Step 1, Step 2, Step 3...)
- Tell what to do, not how to do it
- Level 2 may introduce small helper methods (signatures provided; bodies TODO).

App.java requirements (Level 2):
1) Print a welcome message and show a SIMPLE menu text (3–6 options max).
2) Create Scanner and show the menu once.
3) Provide TODO steps for:
   - implementing a loop that repeats until exit
   - reading the user’s choice safely (prefer nextLine + parsing)
   - calling the correct helper methods per choice (switch or if-else)
4) Include a commented sample transcript.
5) Include a manual test checklist.

Data structure constraint:
- If the design uses arrays, keep them small and fixed-size (e.g., max 10 entries).
- Do NOT use ArrayList unless explicitly allowed for the target cohort.

For unimplemented methods, either:
- return a safe placeholder (empty array, 0, null) with a comment “wrong until implemented”, OR
- throw new UnsupportedOperationException("TODO") AFTER the guided comments.

Also add at the bottom of each file:
- A short comment: “What you learn by filling this file (Level 2 skills)”.

Before finalizing, self-check:
- Only the files you designed exist
- No package statements
- No directory tree instructions
- No full solution logic was included
- The program runs and prints something meaningful

Level 2 ceilings
* max 5 files
* menu max 4–6 options
* max 1 array (fixed size)
* max 2 core workflows (e.g., add + check OR add + list)


