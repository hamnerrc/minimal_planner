# Planner

A page that shows the one task to do now. Open `dashboard.html`; no server, no build step, no dependencies.

- Design rule: complexity in the backend, simplicity at the point of action. The RN tab stays one task and a Done button.
- How the queue works, and the file map: `README.md`. Undecided questions: `info.txt`; ask rather than settle them yourself.
- `assets/js/engine.js` queue · `store.js` saved data · `views/rn.js` and `views/config.js` the two tabs.
- Today's queue never reshuffles because of a click.
- Data is in localStorage under `planner-dashboard-v2`. Any change to its shape needs a migration in `store.js`.
- There are no tests: after a change, open the page and check adding, finishing and reordering a task.
