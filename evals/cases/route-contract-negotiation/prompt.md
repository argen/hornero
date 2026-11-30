---
name: route-contract-negotiation
description: "Natural-language prompt routes to the contract-negotiation skill."
tags: [routing]
runs: 1
max_turns: 4
env:
  EVAL_HORNERO_NO_AUTO_EXTRACT: "1"
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: "The contract-negotiation skill is invoked."
---
Procurement sent our contract back with redlines, prep me for the negotiation
