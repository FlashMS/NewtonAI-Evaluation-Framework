# Newton Interview Notes

Problem:

How do we detect behavior changes caused by:

- Prompt updates
- Skill changes
- Tool changes
- Model changes

Approach:

1. Identify key agent workflows
2. Identify failure modes
3. Create benchmark datasets
4. Define evaluation rubrics
5. Measure regressions over time

Example Failure:

Hallucinated analytics

Benchmark:

Campaign performance report

Verifier:

Reported metrics match source data

Rubric:

- Correctness
- Completeness
- Grounding
- Business Value
