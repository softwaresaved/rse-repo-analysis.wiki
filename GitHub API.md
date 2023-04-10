# GitHub API

Useful snippets for reference.

Events:
```py
from github import Github
g = Github()
r = g.get_repo('softwaresaved/rse-repo-analysis')
events = r.get_events()  # Paginated list of events
for e in events:
    print((e.type, e.actor.login, e.created_at))
```

Somehow this doesn't always return watch events, I think? It did for my own repos, but not for this repo (which is in an org space)...