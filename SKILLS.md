# AI assistant skills

This workspace ships skills for AI coding assistants in `.claude/skills/`.
[Claude Code](https://claude.com/claude-code) and [Cursor](https://cursor.com) both load them
automatically, so you don't have to set anything up. Just describe what you want in plain words.
The assistant picks the matching skill, or you can name one (in Claude Code: `/<skill-name>`).

| Skill | What it does | Ask for example |
|---|---|---|
| `calibration-node-create` | Adds a new calibration node: the numbered script in `calibrations/` and its package in `calibration_utils/`, following the same shape as the existing nodes. | "Add a node that sweeps the readout length." |
| `calibration-node-edit` | Changes an existing node (sweep, pulse sequence, parameter, fit, plot, state update), going straight to the one file that owns the change. | "Make the T1 sweep go up to 200 µs." |
| `calibration-node-analysis` | Debugs or improves a node's fit and plots by replaying a stored run (`load_data_id`), without touching hardware. | "Why does the Ramsey fit fail on qA3 in run #412?" |
| `workspace-backends` | Shows the active backend, switches or adds backends, tells you where state and run data live, and reads state values. It never changes state. | "Switch to my other backend." · "What's the T1 of every active qubit?" |
| `update-state` | Every change to your local state: merges in the latest cloud state (showing what changed on each side and applying your choices), downloads a clean copy only after showing what you'd lose, sets single values by hand, and manages `.sync_keep` pins and backups. | "Pull the latest cloud state but keep my readout tuning." · "Set qA2's T1 to 30 µs." |
| `workspace-troubleshoot` | Diagnoses failures in setup, the cloud token, the backend, missing state, imports or template updates, and gives the fix. | "install.py says the cloud rejected my token." |

The skills never run calibrations on hardware unless you ask. They ask before overwriting state,
switching backends or re-running setup.
