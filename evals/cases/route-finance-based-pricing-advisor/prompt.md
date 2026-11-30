---
name: route-finance-based-pricing-advisor
description: "Natural-language prompt routes to the finance-based-pricing-advisor skill."
tags: [routing]
runs: 1
max_turns: 4
env:
  EVAL_HORNERO_NO_AUTO_EXTRACT: "1"
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: "The finance-based-pricing-advisor skill is invoked."
---
How should we price our new product from scratch
