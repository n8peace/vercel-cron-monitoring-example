# Vercel cron monitoring example (Next.js)

**Find out when your Vercel cron job fails or never runs.** This is a small Next.js app with one scheduled route that reports in after each run. When a run fails or doesn't arrive, you get an alert by email or phone notification.

For anyone with a scheduled job on Vercel. Copy the route into your own app, or run this one first.

**Why you need it:** a cron job that stops running gives no error. Nothing calls your route, so nothing fails loudly. The fix is to have the job report in, and to be told when the report doesn't arrive.

```text
Vercel calls the route on schedule  ->  the job runs  ->  the route reports "ok" or "fail"
                                                          no report on time  ->  you get an alert
```

The alerts come from [Spooky Particles](https://spookyparticles.com/?ct=example-vercel-cron-monitoring-example), a monitoring service by the same author. You can run the example on your computer without an account. Alerts need one.

## The whole idea in one file

From [`app/api/cron/nightly/route.ts`](app/api/cron/nightly/route.ts):

```ts
import { withCheckin } from "spooky-checkin";

const run = withCheckin(async (_req: Request) => {
  // Your real work goes here.
  const processed = 12;
  return Response.json({ done: true, processed });
});

export async function GET(req: Request) {
  const secret = process.env.CRON_SECRET;
  if (!secret || req.headers.get("authorization") !== `Bearer ${secret}`) {
    return new Response("Unauthorized", { status: 401 });
  }
  return run(req);
}
```

`withCheckin` comes from [`spooky-checkin`](https://www.npmjs.com/package/spooky-checkin), one file with no dependencies. The schedule is in [`vercel.json`](vercel.json): every day at 07:00 UTC.

## Run it on your computer

You need [Node.js](https://nodejs.org) 20.9 or newer. No account or key.

```bash
git clone https://github.com/n8peace/vercel-cron-monitoring-example
cd vercel-cron-monitoring-example
npm install
CRON_SECRET=test-secret npm run dev
```

In a second terminal:

```bash
# Refused: no secret
curl -i localhost:3000/api/cron/nightly

# Accepted: Vercel sends this header on real runs
curl -i -H "Authorization: Bearer test-secret" localhost:3000/api/cron/nightly
```

The first call answers 401. The second answers `{"done":true,"processed":12}`. Nothing is sent anywhere, because no check-in link is set.

## Deploy it and watch it

1. Deploy to Vercel. In the project's Environment Variables add `CRON_SECRET` (any long random string). Vercel then sends it with each cron call.
2. Make a check-in link for the job at [Spooky Particles](https://spookyparticles.com/automate-fixes?ct=example-vercel-cron-monitoring-example) and tell it how often the job runs.
3. Add the link as `SPOOKY_PING_URL` in the same Environment Variables page, for Production. Treat it like a password: anyone who has it can say your job ran. Keep it out of code and logs.
4. Redeploy. After the first scheduled run the job shows as up. Only calls from Vercel's own scheduler count, so opening the route yourself or using `curl` won't mark the job as run. (`withCheckin` looks for the `vercel-cron` user agent.)

Each run checks in ok when the route answers 2xx or 3xx, and fail when it throws or answers 4xx or 5xx. Your route's own answer and errors pass through unchanged. If the check-in service cannot be reached, the job still runs as normal.

Is a job already not running? These two guides go through the causes: [Vercel cron job not running](https://spookyparticles.com/vercel-cron-job-not-running) and [GitHub Actions schedule not running](https://spookyparticles.com/github-actions-schedule-not-running).

## Use it for a job that is not a Vercel route

Install the package with `npm i spooky-checkin` and set `SPOOKY_PING_URL` where the job runs.

```ts
import { checkin } from "spooky-checkin";

await checkin("start");
try {
  await doTheWork();
  await checkin("ok", { count: 12 });
} catch (error) {
  await checkin("fail", { note: "import step failed" });
  throw error;
}
```

From a shell script or GitHub Actions step: `curl -fsS -m 10 --retry 3 "$SPOOKY_PING_URL"`.

## Let your coding agent do the setup

Paste this into Claude Code or Codex in your own Vercel project:

> Read https://spookyparticles.com/setup.md and set up Spooky Particles for my Vercel project. Add a check-in to every cron route. Open a pull request. Do not print or commit any key.

## Next step

Already have cron jobs on Vercel? List them with Spooky's [open-source](https://github.com/banana-intelligence-dot-ai/spookyparticles) scanner. It reads `vercel.json` and `.github/workflows` in the current folder and needs no key. Run this in your own project:

```bash
npx github:banana-intelligence-dot-ai/spookyparticles#v0.1.0 scan
```

Something unclear or broken? [Open an issue](https://github.com/n8peace/vercel-cron-monitoring-example/issues).

## License

MIT
