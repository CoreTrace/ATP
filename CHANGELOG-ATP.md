# ATP changelog

Every change made to the Acceptance Test Plan, newest first. The version is the
one shown in the *Info & Access* tab of `ATP_CoreTrace.xlsx`.

## v1.3.1 — 2026-11-30

Corrections to the wording and the steps of nineteen toolchain scenarios and
of one desktop-application scenario, after
the peer evaluations of projects 904 and 800, then a review and a full replay
of the 44 toolchain scenarios. The tools under test, the revisions and the
Docker image are unchanged. No scenario was failing: the changes make the plan
say exactly what a tester sees.

From the evaluation by project 904:

- **STACK-10** — the expected result no longer says the output is "exactly"
  two lines: the analyzer prints a blank line between `Mode: IR` and the
  summary. The step now prints the exit code (`exit=0`), which the expected
  result already required.
- **STACK-13** — new step 5 lists the four artifact files and checks that the
  two `.sarif` files are valid JSON; the expected result asserted both without
  a step showing them.
- **CONC-10** — renamed "Library linked by an external CMake project". The
  objective and the expected result now say what the scenario proves: the
  consumer links the library and compiles a source, it does not call the
  analysis entry point. The analysis call asked for by the evaluation is not
  added: it requires changing the consumer program in the analyzer repository.
- **CORE-06** — new step 6 shows that the server process has exited after the
  shutdown call.
- **CORE-07** — two new steps show the server process still running after the
  two rejected calls, then stopped after the call carrying the right token.
  The evaluation suggested an `/api` request between the calls; looking at the
  process is simpler and the `202` of the last call shows the server answers.
- **CORE-11** — new step 3 runs two tools inside a single `ctrace` with `-j1`
  then `-j4` and compares the results. Step 2 (the F7 script) starts one
  `ctrace` per tool, which does not exercise `-j` between tools.
- **CORE-13** — new step 3 prints the analyzer versions embedded in `ctrace`
  (stack analyzer v0.23.1, concurrency analyzer v0.7.1), which are not the
  revisions tested by the STACK and CONC scenarios. The same information is
  added to the *Info & Access* tab, row "Revisions under test". The evaluation
  asked for it in `/atp/VERSIONS`; that file is left as is, because changing
  it means rebuilding the image.

From the evaluation by project 800:

- **STACK-08** — expected result rewritten in the order of the steps, each
  named by its number.
- **STACK-17** — expected result laid out as a list, one category per line,
  with the number of files where a category has more than one.
- **RUN-02** — expected result now says where to read each element in the
  output.
- **CONC-08** — stated duration widened: about 3 minutes on an 8-core laptop,
  up to 10 minutes on a slower machine or under WSL. `README.md` section 3
  updated accordingly.
- **RUN-09** — stated duration widened to 30 seconds to one minute.

From the review and the replay that followed:

- **Exit codes** — STACK-05, STACK-06, STACK-08, STACK-09, STACK-12, RUN-01,
  RUN-02, RUN-09 and CORE-10 asserted an exit code that no step displayed.
  Their last step now prints the exit code with `echo "exit=$?"` and the
  expected result quotes `exit=0`.
- **STACK-08** — step 6 writes the F5 report to `/tmp/stack08-f5.txt` and
  prints its first line and its length, instead of a thousand lines whose
  first one held the verdict.
- **STACK-12** — the expected result said the SMT pass "did not change the
  verdicts"; it removes a few diagnostics by design. It now says that every
  fixture meets the expectations written for each pass, and names the seven
  `skipping` lines of the output.
- **STACK-16**, **CONC-10** — stated durations widened (1 to 3 minutes; 30
  seconds to 6 minutes for the build, which runs 99 build steps).
- **STACK-17** — the rule to apply to each line is stated exactly (rules are
  printed in alphabetical order), and two files of safe code that the
  analyzer still reports are named, with what their own header says.
- **STACK-06**, **STACK-13** — the expected results name the steps by their
  number instead of "the first command" and "first run / second run".
- **RUN-02** — the expected result says which of the two
  `heap-buffer-overflow` lines to read, and that the `exit_code=0` printed in
  the output is the exit code of the analysed program.
- **CORE-06**, **CORE-07** — the `/shutdown` calls send an empty body
  (`-d ''`): without one the server waits 5 seconds before answering. The
  expected results say that server log lines and shell job notices are normal
  and, for CORE-06, that the analyzer report printed before the JSON is not a
  failure.
- **GUIDE_TESTEUR.md** — the first line of each block after ENV-02 now starts
  from `/atp` (`cd /atp/<repository>`, or `cd /atp && …` for CORE-12) instead
  of a separate `cd /atp` line, so that line N of a block is step N of the
  workbook, which the expected results quote.

Desktop application:

- **GUI-F24** — the prerequisite and the "CoreTrace account" row of the
  *Info & Access* tab no longer quote an amount of CTU, which would become
  wrong when the pricing changes. They state the rule instead: a new account
  is created with enough CTU to run the scenario, the balance must cover the
  quote displayed before anything is debited, and the scenario is recorded as
  not run otherwise. From the evaluation by project 904.

Not addressed in this version: the remarks of project 904 on GUI-F12, GUI-F14
and GUI-F15 (desktop application).

## v1.3 — 2026-11-22

Version delivered on the Innovation platform and evaluated by projects 800 and
904: 68 scenarios (44 toolchain, 24 desktop application). Starting point of
this changelog.
