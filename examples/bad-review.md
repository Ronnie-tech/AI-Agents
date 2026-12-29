# Bad Review Example

This synthetic example is intentionally invalid. Do not use this style.

```text
There may be a bug somewhere in the Spark code. This is slow and should be optimized.
The formatting is inconsistent. Please add more tests and use best practices.
Recommendation: reject.
```

Why it is bad:

- It gives no severity, file, or changed line.
- It does not identify a triggering condition or prove a defect.
- It claims performance impact without a plan, operation, or scale evidence.
- It mixes excluded formatting feedback with vague preferences.
- It gives no production impact or targeted fix.
- Its recommendation is not derived from the defined severity and review-completeness rules.

Rewrite only after establishing repository evidence. If evidence cannot prove the issue, omit it rather than weakening the evidence rule.
