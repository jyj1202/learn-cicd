To skip checks for a commit, type your commit message and a short, meaningful description of your changes. After your commit description, before the closing quotation, add two empty lines followed by skip-checks: true:

```bash
$ git commit -m "Update README
>
>
skip-checks: true"
```
