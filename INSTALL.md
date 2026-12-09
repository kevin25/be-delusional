# Installing stack-aware Be Delusional v3

This archive is an **upgrade overlay** for the existing [kevin25/be-delusional](https://github.com/kevin25/be-delusional) repository. It includes a new `be-delusional/SKILL.md` and 22 technology guides inside `be-delusional/references/`. It **does not** re-bundle the seven original master/module references; retain those existing files.

## Update your GitHub repository

Extract at the GitHub repository root, merging the `be-delusional/` directory while keeping the existing `references/01-...` through `07-...` files. Then:

```bash
git add be-delusional/SKILL.md be-delusional/references/STACK-INDEX.md \
  be-delusional/references/ECOMMERCE-STACKS/ \
  be-delusional/references/SERVER-STACKS/
git commit -m "feat(skill): detect and route application and server stacks"
git push origin main
```

## Update a globally installed Claude Code skill

From your repository root, back up the installed skill and replace it with the entire **merged** skill directory:

```bash
mkdir -p ~/.claude/skills
if [ -d ~/.claude/skills/be-delusional ]; then
  mv ~/.claude/skills/be-delusional \
    "$HOME/.claude/skills/be-delusional-backup-$(date +%Y%m%d-%H%M%S)"
fi
cp -R ./be-delusional ~/.claude/skills/
```

## Verify

```bash
test -f ~/.claude/skills/be-delusional/references/07-master-prompt.md && echo "Original references OK"
test -f ~/.claude/skills/be-delusional/references/STACK-INDEX.md && echo "Routing index OK"
test -f ~/.claude/skills/be-delusional/references/ECOMMERCE-STACKS/02-nextjs-node-postgres.md && echo "App guides OK"
test -f ~/.claude/skills/be-delusional/references/SERVER-STACKS/01-nginx-php-fpm-mariadb-redis.md && echo "Server guides OK"
```

Use `/be-delusional plan audit actual application and server stacks` first to validate routing without edits. Execution behavior has not been tested in Claude Code; the Markdown links and archive layout are statically checked.
