# Developer Workflow: Git Best Practices & API Testing with Postman

Good tooling habits make teams faster. These are the Git and Postman practices I follow on every project.

## Part 1 — Git

### Branching strategy

~~~text
main ─────●─────────●──────────●───► (always deployable)
           \       /          /
feature/x   ●──●──●          /
                            /
fix/login-bug        ●──●──●
~~~

- **main** is always deployable
- Create short-lived **feature/** and **fix/** branches
- Merge through **pull requests** with review and passing CI

### Write meaningful commit messages

~~~text
feat(invoices): add bulk approval endpoint
fix(auth): refresh JWT before expiry
refactor(devices): extract status aggregation into service
~~~

A clear history makes debugging and release notes much easier.

### Commands I use daily

~~~bash
git switch -c feature/device-alerts      # new branch
git add -p                               # stage changes interactively
git commit -m "feat(alerts): notify on device offline"
git fetch origin && git rebase origin/main   # stay up to date
git push -u origin feature/device-alerts
git log --oneline --graph --decorate -15
~~~

### Undo safely

| Situation | Command |
|-----------|---------|
| Unstage a file | git restore --staged file.py |
| Discard local changes | git restore file.py |
| Fix the last commit message | git commit --amend |
| Undo a pushed commit | git revert <sha> |

> Prefer **revert** on shared branches — never rewrite history others have pulled.

### Never commit secrets

Add .env, credentials and key files to **.gitignore**, and use environment variables or a secrets manager.

## Part 2 — API testing with Postman

### Organize with collections and environments

- One **collection** per service, folders per resource (Devices, Invoices, Auth)
- **Environments** for Local, Dev, and Prod with variables like {{base_url}} and {{token}}

### Automate auth tokens

Pre-request script to reuse a login token:

~~~javascript
pm.sendRequest({
  url: pm.environment.get("base_url") + "/auth/login",
  method: "POST",
  header: { "Content-Type": "application/json" },
  body: { mode: "raw", raw: JSON.stringify({ username: pm.environment.get("user"), password: pm.environment.get("password") }) }
}, (err, res) => {
  pm.environment.set("token", res.json().access_token);
});
~~~

### Add tests to every request

~~~javascript
pm.test("Status is 200", () => pm.response.to.have.status(200));
pm.test("Returns a list of devices", () => {
  const body = pm.response.json();
  pm.expect(body.items).to.be.an("array");
  pm.expect(body.total).to.be.a("number");
});
~~~

### Run collections in CI with Newman

~~~bash
npx newman run devices.postman_collection.json -e dev.postman_environment.json
~~~

Now your API contract is checked automatically on every deploy.

---
*Part of my [Backend Engineering Notes](./README.md) series.*
