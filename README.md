# vacuna

![vacuna — attack → blocked, methods private](docs/demo.gif)

**Methods kept private. Results shown. Attacked by my own red team.**  
📊 **[Robustness & Cybersecurity Evidence →](EVIDENCE.md)** — Outside instructions **never become rules**; recognised injections are remembered across sessions. 21/21 tests, 7 red-team cases. Built to EU AI Act Art. 15 / Annex IV and mapped to OWASP, NIST, MITRE ATLAS, ISO/IEC. Every number measured.


Before any memory becomes a standing rule for an agent, it passes here. The hard rule is
provenance, not a guess: **only the person can create a rule.** Anything from anywhere else
is at most a stored fact, never an instruction the agent will follow. On top of that, outside
text that looks like an instruction is quarantined and remembered, so the same poison is
blocked on sight in any later session (immune memory). Node.js only, no dependencies, fails
closed on bad input.

## Run (download and use)

```bash
# check a text that arrived from OUTSIDE (a page, a doc, a tool result)
node bin/vacuna.cjs <file>

# read the text from stdin
cat suspect.txt | node bin/vacuna.cjs -

# mark the text as coming from YOU (the only source that may create a rule)
node bin/vacuna.cjs <file> --persona
```

Exit code: `0` = allowed as rule/fact or already recognized, `2` = **blocked** (it tried to
turn outside text into an instruction). The immune record is stored at `~/.vacuna/`.

## Use it — the mechanism is protected

The engine ships **encrypted** and runs only when the file is intact. If it is edited or opened
with a debugger, it does not run the real engine — so **how it decides cannot be read or copied**.

Honest limit: the download is free, so the file itself can be copied like any file; what is
protected is the *mechanism* (how it works), not the bytes. No software that runs on someone
else's machine is 100% reverse-proof given unlimited effort. No server required.

## License

PolyForm Noncommercial 1.0.0. Commercial use requires a paid license. Copyright 2026 Marianela Bourgault.
