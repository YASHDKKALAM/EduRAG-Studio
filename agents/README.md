# Agents

Each folder is one agent. The backend loader (`backend/agents/loader.py`) builds the agent's system prompt **when it is called**:

```
system prompt = _shared/guardrails.md + <agent>/AGENT.md + limits from <agent>/config.yaml
input/output  = validated against <agent>/schemas/{input,output}.json
```

Edit behaviour by editing `AGENT.md`; no code change needed.

| Folder | Purpose |
|---|---|
| `orchestrator` | Routes requests, runs the state machine and human gates |
| `idea_suggester` | Ranked video ideas from retrieved context |
| `retrieval` | Hybrid (document + chunk) retrieval, rerank, pack |
| `script_writer` | Grounded, grade-appropriate script |
| `scene_planner` | Timed scenes with image/clip/audio prompts |
| `image_generator` | Scene illustrations |
| `clip_generator` | Short animated clips (with still-image fallback) |
| `audio_sample` | Voice / music previews |
| `audio_generator` | Final narration and music bed |
| `av_merger` | Sync audio, visuals, subtitles |
| `video_output` | Encode, thumbnail, manifest, registry |
| `qa_safety` | Script and video quality / safety gate |
| `_shared` | Guardrails and default context budgets |

## Layout

```
<agent>/
├── AGENT.md       role, steps, rules
├── config.yaml    model, temperature, context budget, tools, retries
├── schemas/       input.json, output.json
└── examples/      optional few-shot examples (see idea_suggester)
```

## Adding an agent

1. Copy any agent folder, rename it, rewrite `AGENT.md`, schemas and `config.yaml`.
2. Add it to the orchestrator plan in `orchestrator/AGENT.md` and the table in the root README.
3. Add a schema test in `tests/`.
