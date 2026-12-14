# zopon usage

zopon exists because vtimezone check on calendar files kept going wrong in our scripts.

```sh
npx zopon sample.ical
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.ical"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N events |
| `--stop` | halt after the first failing check |
| `--no-output` | only the exit status matters |
