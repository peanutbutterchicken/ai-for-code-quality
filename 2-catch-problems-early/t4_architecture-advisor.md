```
Before you write code, run your architecture by AI. It won’t make the decision for you, but it’ll surface tradeoffs you hadn’t considered.
```

I'm designing [feature/system]. Help me evaluate my approach.

Context:
- Scale: [Expected users/requests/data volume]
- Team: [Size and experience level]
- Timeline: [Deadline or runway]
- Existing stack: [What we already use]

My current plan:
[Describe your approach]

Evaluate:
1. What are the top 3 risks with this approach?
2. What would break first at 10x scale?
3. What's the simplest version I could ship first?
4. What alternatives should I consider?
5. What would you do differently if you had [more time / less time]?

Be specific. I want tradeoffs, not best practices.


```
Why it works:
    “I want tradeoffs, not best practices” is the line that matters. Without it, you get generic architecture advice. With it, AI analyzes YOUR specific constraints and surfaces what actually matters for your situation.

    “What would break first at 10x scale?” forces thinking about your specific system, not theoretical patterns.

    “What’s the simplest version?” prevents overengineering.

Pro Tips:

    Do this BEFORE writing code — not after you’ve committed to an approach
    Include your timeline constraint — it changes everything
    Ask follow-up questions about specific tradeoffs
    Use this for database schema design, API contracts, and system boundaries
```