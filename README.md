# Operating systems coursework

C programs from my operating systems course at Tanta University (2018 to 2019).

| File | What it shows |
|---|---|
| `Shell.c` | A small Unix shell: runs commands with `fork` and `execvp`, with input and output redirection, pipes and background jobs |
| `MatrixSum.c`, `addition.c` | Matrix addition with one POSIX thread per result cell |

```bash
gcc Shell.c -o shell && ./shell
```

Needs Linux or WSL.
