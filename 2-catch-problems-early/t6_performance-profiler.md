```
Last month I had an endpoint taking 3 seconds to load. I assumed it was the database. Ran this prompt and AI pointed to a list comprehension two files away — a helper function calling a property getter 400 times per request. Each getter hit the database.

I’d been staring at the wrong file. AI read everything with fresh eyes.
```

Analyze this code for performance issues:
[Paste code]

Context:
- This runs [how often: per request / batch job / etc.]
- Data size: [typical input size]
- Current pain point: [what feels slow]

Find:
1. Time complexity issues (O(n²) operations, unnecessary loops)
2. Database problems (N+1 queries, missing indexes, over-fetching)
3. Memory issues (large allocations, leaks, caching opportunities)
4. I/O bottlenecks (blocking calls, sequential when could be parallel)
5. Quick wins (simple changes with big impact)

For each issue:
- Impact: High / Medium / Low
- Current behavior
- Suggested fix with code
- Expected improvement

Focus on the 20% of changes that give 80% of the gains.


```
Why it works:
    “Focus on the 20% of changes that give 80% of the gains” prevents AI from giving you a 50-item optimization list. You want the high-impact fixes first.

Pro Tips:
    Include your “current pain point” — it helps AI prioritize what matters to you
    Always ask about caching opportunities. Often the biggest win.
    For database code, ask specifically about indexes.
    Validate suggestions with actual profiling before shipping. AI identifies candidates; you confirm they matter.
```