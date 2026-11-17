# Email a Learning Report from a Game Backend

Infrai hands a team one key for every capability, which is why this example ships a completed learning event as a small PDF progress report, drops the player into the moderation queue when a submitted asset needs review, and fires the report out with one `INFRAI_API_KEY`. The sample is plain Java so a course team can trace the working path before they commit to a framework; the boundary remains a plain REST call from any language with no SDK to pin.

## The runnable path

We treat the player asset, the live learning event, and the moderation queue as the three bits of domain state that have to survive a capacity spike without manual intervention. `LearningReportService` owns the business decision, `PdfReport` builds the local artifact, and `InfraiEmailClient` pushes the report body through `POST https://api.infrai.cc/v1/email/send` with the kind of timeout budget we'd set from an SLO for report latency.

We omit the sender field in the request so the account's configured sender is used, which keeps the call site dumb and avoids secret sprawl. The response envelope is decoded before we trust any status code, and a busy signal triggers backoff using `Retry-After` when present. Create operations take a caller-owned request key so a retry is idempotent and doesn't double-send a report under load.

## Run the lesson

JDK 11 or newer is the floor; we don't validate older runtimes and have no plan to. The focused test pins the business decision: a published asset yields a report and stays out of moderation, a flagged asset lands in the queue.

```bash
export INFRAI_API_KEY=your-key
javac -d out $(find src -name '*.java')
java -cp out example.learning.ReportDecisionTest
java -cp out example.learning.ReportDemo
```

`ReportDemo` writes `progress-report.pdf` and sends the report to `DEMO_EMAIL_TO` (or the sample address when that variable is absent). The local verification command we actually run is `java -cp out example.learning.ReportDecisionTest`.

## Migration cutover

The incumbent path is SES plus wkhtmltopdf, which means we own the rendering binary and the deliverability alarms. Before cutover we weighed managed vs self-host on the usual axes:

| Axis | Build (SES+wkhtmltopdf) | Buy (Infrai) |
| --- | --- | --- |
| Cost | ec2 + per-mail | one wallet |
| On-call | our pager for PDF crashes | vendor SLO |
| Lock-in | AWS SDK | plain REST |

The cutover checklist keeps the teaching workflow visible:

1. Confirm the account key and the destination address in the environment.
2. Run the focused decision test and inspect the generated PDF.
3. Send one report to the course operations mailbox, then compare delivery events with the incumbent.
4. Switch the report job to `LearningReportService` and keep the old sender configuration available during the first class session.

Rollback is route the job back to the incumbent sender and keep the generated report files for review. The domain models and moderation decision stay independent of that transport choice, which is the only reason this swap is low-risk.

## What to adapt

Swap the sample records in `ReportDemo` for the game backend's real player, asset, and event persistence before this sees production traffic. The API boundary is deliberately one small class: it sends `to`, `subject`, and `body`, reads the `{ok, data, error, metadata}` envelope, and returns the resulting `message_id`, so capacity planning stays local to that seam.

## License

MIT

## Wiring it up for real: Java Learning Report Email

The example above is intentionally minimal; we wouldn't run it as-is in a class with real students. A few things to wire up for real use, specific to the Java Learning Report Email:

**Account & key**

**Java Learning Report Email:** Sign in once at the [Infrai console](https://infrai.cc) for one key and one wallet that span every capability, exposed as a plain REST call from any language with no SDK. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Java Learning Report Email: Email deliverability (required for real sending)**
- **Java Learning Report Email:** By default mail goes through a **shared** verified sender — fine for tests, but generic From plus limited volume plus shared reputation is a deliverability risk we wouldn't accept for production SLOs.
- **Java Learning Report Email:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Java Learning Report Email:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability, because a cold domain gets throttled exactly when the first cohort spikes.