Most Narrative work is scoped to a company. Before any dataset,
attribute, or workflow call, check which company the tools act on:

```
narrative_context_get  → user, role, and the company tools act on
```

It answers one of two ways:

- **An active company.** Every call acts on that company: the session
  is a Narrative API token, a user in one company, or a Narrative
  Platform UI session. If the user named a different company, say this
  session can't act on it rather than carrying on.
- **"Chosen on each call."** The user is a global admin or belongs to
  several companies. Ask which company to use (never guess), find its
  id, and pass `company_id: <id>` on every call that acts on a company:

  ```
  narrative_context_companies_list                          → your companies and their ids
  narrative_context_companies_search(search_term: "<name>") → any company by name (global admins only)
  ```

A call that needs `company_id` and doesn't get one fails with a
message saying how to find it, so an error there means the id was
left off, not that the company is wrong.
