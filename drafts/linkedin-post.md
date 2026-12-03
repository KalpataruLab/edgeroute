# LinkedIn post draft

Status: draft, on hold until the GitHub org rebrand. Update the links and any org name before posting.

---

Earlier this year, on a contract project, we had an NGINX proxy that was carrying too much load. Our load tests showed that about 3,000 concurrent requests were enough to exhaust it.

We needed an L7 gateway in front of it, something like Kong. It had to decide, per request, whether traffic went to the main NGINX server or straight to an API service running on Kubernetes. Some endpoints were also open to the public internet, and there was no time to add proper auth to every backend service, so we needed request signatures checked before anything reached our servers.

Cloudflare's built-in tools can do most of this: Origin Rules, Transform Rules, Load Balancing, WAF rate limits, Cache Rules. But the setup was spread across five different places, and keeping them in sync got messy fast.

So I built a small gateway on Cloudflare Workers with Hono. Hono is fast, tiny, and made for Workers.

The numbers:
📉 NGINX load dropped by 90–95% when we replayed our peak day's traffic
📈 5 million requests handled over the peak 48 hours
⏱️ Up to 100,000 requests in a single hour

It became Edgeroute, a config-driven API gateway that runs at the edge:

🔀 Path-prefix routing, first match wins, with prefix stripping and URL rewriting
⚖️ Several targets per route: weighted load balancing, failover, and a circuit breaker
🔐 HMAC request signing with key rotation, so backends get only verified traffic
🚦 Per-IP rate limiting and optional edge caching for GET requests
⚡ Routes kept in KV and cached in memory, so config changes need no redeploy and no request waits on a lookup
📊 Structured JSON logs and Analytics Engine metrics

I kept working on it after the project. It now also runs self-hosted with Docker (workerd + Caddy), with optional Prometheus/Grafana monitoring, for teams that can't or don't want to depend on Cloudflare.

It's open source under the MIT license. The docs and GitHub repo are here: https://edgeroute.kalpatarulab.com

If you're running NGINX close to its limits and Kong feels like too much, I'd like to hear how you're handling it.

#CloudflareWorkers #Hono #APIGateway #EdgeComputing #DevOps #Kubernetes #OpenSource

---

## Notes

- Hono: Cloudflare did not acquire it (its creator works at Cloudflare); keep the acquisition claim out.
- The 3,000 concurrent figure is a load-test limit; don't compare it directly with the hourly traffic numbers (100k/hour is about 28 req/s average).
- The Docker paragraph describes the `self-hosted` branch; post it only once that is merged or released.
