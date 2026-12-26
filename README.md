# Doc Claude — FamilyCFO final project submission

AI Coding in Finance (Fall 2026), Final Project: *Build Your Own AI-Native Company*
Author: Yao Yuqi (student ID 23300660013), GitHub: [Yuqiwobble](https://github.com/Yuqiwobble)

**`23300660013-aic.zip`** is the complete local project folder, including the full hidden `.git/` history
(29 commits, not shallow, release tags `release/v0.1.0` … `release/v0.3.0`).

FamilyCFO is an AI family CFO: an agent team delivers a monthly household checkup (Product A) and a
suitability-gated wealth plan signed off by the founder (Product B). All household data is synthetic.

## How to review
1. Download and unzip `23300660013-aic.zip`, then open the `Pilot/` folder.
2. Read `Pilot/README.md` (company, product, setup, file guide) and `Pilot/docs/requirements-map.md`
   (each course requirement mapped to its evidence).
3. Verify without any AI (Python 3.11+):
   ```
   pip install -r requirements.txt
   python -m harness check
   ```
4. AI coding agents (Claude Code, Kimi Code, …) should start from `Pilot/AGENTS.md`.
