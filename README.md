```
cooyit=# SELECT name, role FROM developer;

        name         |             role
---------------------+------------------------------
 Ahmet Mücahit Şafak | Backend & Database Developer
(1 row)

cooyit=# SELECT layer, tools FROM stack;

  layer   |              tools
----------+---------------------------------
 database | PostgreSQL, PL/pgSQL
 backend  | C#, .NET, ASP.NET Core, EF Core
 frontend | TypeScript, React, Vite
 also     | Python, R
(4 rows)
```

I design PostgreSQL schemas, build .NET APIs on top of them, and run a small team of AI coding agents to ship the rest.

**How I work.** I built a multi-agent setup that organises AI coding sessions like an office. Each one has a desk, a role and a log.

```
me                    data model, architecture, deletions, every push
└── manager           takes the task, assigns it, reviews plan and result; writes no code
    ├── project desks     one agent per project: research, plan, implement, commit
    ├── general workers   small jobs on projects without a desk
    └── cli tools         Claude Code, Codex CLI, Antigravity CLI for the mechanical parts
```

The agents do the typing; I do the deciding.

**Projects**

- [takip](https://github.com/cooyit/takip): personal tracker for habits, daily entries and to-dos, drawn as a paper-planner year grid. ASP.NET Core minimal API, EF Core, PostgreSQL, React.
- ofis (private): the agent office itself: role files, a floor-plan panel, a launcher and a setup script.
