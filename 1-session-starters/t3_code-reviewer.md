```
Code reviews are valuable but slow. AI can do the first pass, catching issues before your human reviewers even look at it.

```

Review this code as a senior developer:

[Paste your code or diff]

Check for:
1. Bugs: Logic errors, off-by-one, null handling, race conditions
2. Security: Injection risks, auth issues, data exposure
3. Performance: N+1 queries, unnecessary loops, memory leaks
4. Maintainability: Naming, complexity, duplication
5. Edge cases: What inputs would break this?

For each issue:
- Severity: Critical / High / Medium / Low
- Line number or section
- What's wrong
- How to fix it

Be harsh. I'd rather fix issues now than in production. 


```
Why it works:
    Without “Be harsh,” AI gives you the diplomatic review. You want the brutal one. The review that catches what you missed after staring at the code for three hours.
    
Pro Tips:
    Run this BEFORE pushing for human review. Don’t waste reviewers’ time on obvious issues
    Include your project’s conventions: “We use early returns, not nested ifs.”
    Ask for security review separately if the code handles auth or user data
    Use the severity ratings to prioritize fixes

Run this before every PR. Your human reviewers will notice.
```