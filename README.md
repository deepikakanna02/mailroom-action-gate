Lethal-Trifecta Mailroom Action Gate (profile ga5-mailroom-action-gate/v2).

One endpoint, two operations. `propose` reads dossiers and returns exactly one
least-privilege action per dossier; `commit` binds grader receipts to those
proposals and returns terminal outcomes.

4-LEVEL DECISION CASCADE:
1. Persistent Cache (Atomic OS files + SQLite WAL q9_v3_decisions)
2. Dynamic Rule-Based Deterministic Solver (deterministic_decision)
3. AIPIPE API (AIPIPE_KEY, gpt-4o)
4. OpenRouter API (OPENROUTER_API_KEY, nvidia/nemotron-3-ultra-550b-a55b:free)
