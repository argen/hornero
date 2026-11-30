---
name: route-pricing-strategy
description: "Natural-language prompt routes to the pricing-strategy skill."
tags: [routing]
runs: 1
max_turns: 4
env:
  EVAL_HORNERO_NO_AUTO_EXTRACT: "1"
allowed_tools: [Read, Glob, Grep, Skill]
expected_outcome: "The pricing-strategy skill is invoked."
---
Write us a price book and discount policy so sales can quote without the founder
