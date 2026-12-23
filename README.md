# UNHEARD

> Experiments and how to rerun them: REPORT.md. Dependencies: `pip install -r requirements.txt`. Audio under data/real is not included.

> The demo (`python -m unheard.web`) now shows only real recordings and saved service replies. The
> sandbox lab described below is kept in `backup/demo-with-sandbox/` and is not part of it.

Don't trust the claim. Check the outcome.

UNHEARD compares what an AI agent did with what the person asked for, using a confirmed intent
contract and the system of record. The agent's own report counts for nothing. Python standard
library only; all data is invented.

```
python -m unittest discover -s tests -t .
python -m unheard.truncation
python -m unheard.bench --model ollama:llama3.2
python -m unheard.web
```

For Groq models set `GROQ_API_KEY` in your terminal. Never put the key in a file here.

```python
from unheard import OutcomeVerifier
verifier = OutcomeVerifier(intent=confirmed_contract, evidence=read_system_of_record)
result = verifier.run(agent, request)      # agent: any function str -> str
print(result.verdict, result.blockers)
```

| Part | File |
|---|---|
| Intent compiler (model proposes, quotes are checked, person confirms) | `unheard/compiler.py` |
| Verification kernel and certificates | `unheard/kernel.py`, `PRO-spec.md` |
| Intent conservation across handoffs | `unheard/conservation.py` |
| Reachability and blocker certificates | `unheard/reachability.py` |
| Silent-truncation check | `unheard/transcript.py` |
| Fault-injecting sandbox and benchmark | `unheard/world.py`, `unheard/bench.py` |
| Break Any Agent page | `unheard/web.py` |

Findings, related work and limits: [REPORT.md](REPORT.md).
