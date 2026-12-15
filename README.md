# Bowl Week

Weekly lunch-bowl meal-prep planner: shuffle a week of bowls, get scaled recipes,
a combined Sunday prep timeline, an aisle-grouped grocery list, a bowl builder,
and a History tab. Single file: `index.html`. Live at https://feldzi.github.io/bowlweek/

## Releasing a change

Bump `const BUILD='…'` near the top of the script in `index.html` on every release.
The Home Screen app compares its BUILD to the live file when it opens or comes back
to the foreground, and reloads itself into the new version, so nobody has to
re-add it to their Home Screen.
