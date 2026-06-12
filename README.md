Read `n-sect-plan/SKILL.md` to see how this works.

The `n-sect-plan/` directory is the skill payload. Symlink that directory into
agent skill directories so agents see only `SKILL.md` and bundled resources,
not the repo-level README or license.

I will give one tip on usage:

The skill is designed to make it easy to start over with fresh context;
you should do this regularly for complex plans.

Whenever the model seems to be getting dumber or you don't like the path the discussion has taken for whatever reason,
tell it to "dump the plan".
Then start over with a fresh context:
```
/n-sect-plan
the-plan-file-that-got-dumped-from-your-previous-session.md
```
