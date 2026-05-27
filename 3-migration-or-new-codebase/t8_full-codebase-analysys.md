```
Why it works:
    Joining a new project? Inheriting legacy code? AI can give you a codebase tour in minutes instead of days wandering through folders.
```

Analyze this codebase structure:

[Paste your directory tree or file list]

Tell me:
1. Architecture: What pattern is this? (MVC, microservices, monolith, etc.)
2. Entry points: Where does execution start?
3. Core modules: What are the 5 most important files/folders?
4. Data flow: How does data move through the system?
5. Dependencies: What external services/APIs does this rely on?
6. Red flags: What looks concerning from a maintenance perspective?
7. Where to start: If I need to [specific task], which files should I look at first?

Explain like I'm a senior dev who's never seen this codebase.

then paste key files and ask:
    Now explain [specific file] in detail:
    - What does it do?
    - What depends on it?
    - What does it depend on?
    - What are the gotchas?


```
Why it works:
    “Where to start” is the money question. Instead of wandering through folders, you know exactly which files to read for your specific task.

Pro Tips:
    Start with the directory structure, then drill into specific files
    Ask about the “Red flags” — AI spots patterns humans miss after staring at code for years
    Use this when onboarding to a new team or inheriting legacy code
    Combine with The Documentation Generator to create onboarding docs for future devs
```