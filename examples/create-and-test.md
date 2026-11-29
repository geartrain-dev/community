# Create and Test a New Automation

This example shows the workflow to use with an agent: create a manual job, run
it, verify the result, then add a schedule.

It uses no secrets and no external services. The job writes a timestamp to a
file, so it is easy to confirm that the run worked.

## Prompt

```text
Create a job called Daily heartbeat. Write /heartbeat.js so it appends the
current time to /data/heartbeat.log and logs the new line. Keep the job manual
for now. Run it once and show me the console.
```

## What the Agent Should Do

1. Check existing jobs and files before creating anything.
2. Create `/heartbeat.js` with the reference script below.
3. Create a job named `Daily heartbeat` with no schedule.
4. Run the job once.
5. Read the console output and confirm it contains a timestamp and
   `heartbeat`.
6. Tell the user where the log file was written.

## Reference Script

```javascript
import fs from "fs";

const path = "/data/heartbeat.log";

let previous = "";
try {
	previous = await fs.readTextFile(path);
} catch {
	// First run: no log file yet.
}

const line = `${new Date().toISOString()} heartbeat\n`;
await fs.writeTextFile(path, previous + line);

console.log(line.trim());
```

## Expected Output

The console should show one line similar to:

```text
2026-11-29T12:00:00.000Z heartbeat
```

## Verify the Result

1. Confirm the run completed successfully.
2. Open `/data/heartbeat.log` and check that it contains the same line.
3. Run the job again.
4. Confirm the log now contains two lines.

The file is persistent, so the second run should build on the first instead of
replacing it.

## Add the Schedule

After the manual run works, ask the agent:

```text
Looks good. Schedule it for every day at 8 and show me the next run time.
```

The agent should update the job with the cron expression `0 8 * * *` and
confirm the next run time. It should also confirm the timezone shown by the
scheduler before changing the schedule.

## Why This Example

- It demonstrates test-before-schedule.
- It uses persistent files without an external service.
- It needs no secrets or API keys.
- It gives the user a clear result to verify before adding a schedule.

## Related

- [Writing Jobs](https://docs.geartrain.dev/guide/writing-jobs)
- [Running and Debugging](https://docs.geartrain.dev/guide/running-and-debugging)
- [fs API](https://docs.geartrain.dev/api/js/fs)
