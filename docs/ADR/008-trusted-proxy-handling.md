# ADR-008: Trusted-Proxy Handling for Rate Limiting

**Date**: 2026-11-25  
**Revised**: 2026-12-31 after maintainer review on #48  
**Status**: Proposed  
**Discussion**: issue #32

## Context

[ADR-007](007-rate-limiting-strategy.md) keys the login and signup limiters on `request.getRemoteAddr()` and deliberately ignores `X-Forwarded-For`, because any client can forge that header. The trade-off it accepted was that clients behind a shared NAT share a bucket.

A reverse proxy has the same effect on a much larger scale. The docs recommend terminating TLS at nginx, Caddy or a load balancer. Behind one, `getRemoteAddr()` is the proxy's address for every request, so all users share a single bucket: one noisy client can lock everyone out of login and signup.

`docs/API_CONTRACT.md` used to suggest `framework` for this case. That advice was removed in #55, and the contract now warns against it: `framework` takes the client address from `X-Forwarded-For` without checking who sent the header, so a caller can pick its own bucket by sending a different value on each request. The service ships `server.request.header.forwarded.strategy=none`, so forwarded headers are ignored on every host today, and the contract lists trusted-proxy handling as not supported yet (#32). This ADR records the opt-in alternative that does check the sender.

The web portal is a separate case. It calls the API from its own server (`web/lib/auth-api.ts` sets no `X-Forwarded-For`), so the API sees the portal host's address for every portal user and they all share one bucket, with or without a proxy in front of the API.

## Decision

1. **Default does not change.** With no configuration, no proxy is trusted and the limiters key on `getRemoteAddr()`. Upgrading never weakens protection.
2. **Opt-in trusted proxies.** An operator who runs behind a proxy sets:

   ```properties
   server.request.header.forwarded.strategy=web-server
   server.tomcat.remoteip.internal-proxies=<CIDR list or regex matching only the proxy addresses>
   ```

   `web-server` is the Spring Boot 4 value that enables Tomcat's `RemoteIpValve`; the property was `server.forward-headers-strategy` with the value `native` before Spring Boot 4, and this service runs Spring Boot 4.2. `internal-proxies` takes a comma-separated CIDR list or a regular expression. The valve only reads `X-Forwarded-For` when the direct peer matches `internal-proxies`. It then walks the header from right to left, skips entries that match `internal-proxies`, and takes the first entry that does not match as the client address ([Tomcat `RemoteIpValve`](https://tomcat.apache.org/tomcat-10.1-doc/api/org/apache/catalina/valves/RemoteIpValve.html)). After the valve runs, `getRemoteAddr()` already returns the client address.
3. **`RateLimitInterceptor` does not change.** It keeps calling `getRemoteAddr()`. Trust is decided in one place (the servlet container), not in application code.
4. **`framework` is rejected.** It does change `getRemoteAddr()` from `X-Forwarded-For`, but it never checks who sent the header, so a caller chooses its own rate-limit bucket by sending a different value per request (claim 5). `docs/API_CONTRACT.md` already states this, so no contract change is needed for it.

## Claims and how each one is proven

The code PR must prove each of these with a test that starts a real server (`@SpringBootTest(webEnvironment = RANDOM_PORT)` and a real HTTP client). `MockMvc` is not enough, because it skips the servlet container, which is where both `RemoteIpValve` and `ForwardedHeaderFilter` run. The tests send a controlled peer address and header values, and read the key the limiter used (for example by exhausting the limit and checking which sender gets 429).

| # | Claim | Proof |
|---|-------|-------|
| 1 | Default config: a forged `X-Forwarded-For` does not change the bucket. | Same peer, a different forged header on each request: the limit still triggers after N requests. |
| 2 | `web-server` with the peer outside `internal-proxies`: a forged header is ignored. | Peer not in the regex, forged header, limit still triggers. This is the bypass test the issue asks for. |
| 3 | `web-server` with the peer inside `internal-proxies`: the limiter keys on the client address from the header. | Two different client addresses behind the same trusted peer get separate buckets. |
| 4 | `web-server`, trusted peer, client sends its own `X-Forwarded-For: a, b` and the proxy appends the real address: the real (right-most untrusted) address is used, not the forged left-most one. | Header `forged, real` from a trusted peer: key is `real`. |
| 5 | `framework` does make `getRemoteAddr()` return the forwarded client address, and does not check who sent the header, so a client can choose its own bucket. | Two requests with the same peer and two different forged `X-Forwarded-For` values under `framework`: the limiter keys them separately, so the limit never triggers. The same two requests under `none` share one bucket. `ForwardedHeaderFilter` lists `X-Forwarded-For` among the headers it handles and its `getRemoteAddr()` returns the forwarded address ([Spring Framework `ForwardedHeaderFilter`](https://github.com/spring-projects/spring-framework/blob/main/spring-web/src/main/java/org/springframework/web/filter/ForwardedHeaderFilter.java)), and Spring Boot documents `framework` as that filter ([Spring Boot: running behind a front-end proxy](https://docs.spring.io/spring-boot/how-to/webserver.html)). Claim 5 is read from the source, not yet run, and the test confirms it. |

Claims 2 to 4 are written from the Tomcat documentation and claim 5 from the Spring Framework source. I could not run the Java build where I wrote this, so none of them has been run yet. If a test disagrees with the table, the ADR is updated before the code merges.

## Operator guidance

The right value of `internal-proxies` depends on what address the application sees as the direct peer. Do not guess it: log or inspect `getRemoteAddr()` once in the real deployment, then match exactly that.

### Default is too broad

Spring Boot's default for `server.tomcat.remoteip.internal-proxies` matches loopback, link-local and the private ranges `10/8`, `172.16/12` and `192.168/16` ([Spring Boot: running behind a front-end proxy](https://docs.spring.io/spring-boot/how-to/webserver.html)). With `web-server` and that default, any host on those ranges is trusted to set `X-Forwarded-For`, including other containers and anything that can reach the app directly. Set the property to the proxy's address, or to a tight CIDR range.

An empty value is not the risk here, and does not trust every peer: Tomcat's `setInternalProxies` turns a null or empty value into a null set, and a null set matches no peer, so the valve leaves `getRemoteAddr()` alone and every client shares one bucket again ([Tomcat `RemoteIpValve` source](https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/valves/RemoteIpValve.java)). The risky value is the default above, which trusts the whole private space.

### docker-compose.yml

The compose file publishes the app on `8080` directly (`ports: "8080:8080"`), so with the default regex a direct client may arrive from a Docker bridge address that the default range matches. For a deployment with a proxy:

- Put the proxy in the same compose project and **do not publish** `8080` on the host. Expose it only to the proxy's network.
- Set `server.tomcat.remoteip.internal-proxies` to the proxy container's address or a narrow subnet you define for the compose network, not the whole `172.16/12` range.
- Keep the shipped `server.request.header.forwarded.strategy=none` when running the compose file as it ships (direct access, no proxy).

### Render

On Render the application sits behind Render's own load balancer, and the peer address the container sees is chosen by the platform. The addresses are not something this repository controls. Before turning on `web-server`, record the peer address that appears in a request from the public URL, and set `internal-proxies` to that value only. If it cannot be pinned down, leave the default behaviour (shared bucket) rather than trusting a wide range. `render.yaml` gets the two properties as `sync: false` or fixed values only once that address has been confirmed.

### The proxy itself

The proxy at the edge must **overwrite or append** to `X-Forwarded-For`, never pass the client's value through unchanged, and should drop any incoming `Forwarded` and `X-Forwarded-*` headers from the outside. For nginx, `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;` appends the real peer address, which is what claim 4 relies on.

## Consequences

- No behaviour change for existing deployments.
- Operators behind a proxy get a per-client limit once they configure `internal-proxies` correctly. A wrong or too-broad value is an operator error that weakens the limit, which is why the docs name it explicitly.
- The follow-up code PR: new properties are the Spring Boot ones above (no new application properties), tests for claims 1 to 5, and updates to `docs/API_CONTRACT.md`, `docs/ENVIRONMENTS.md`, `docs/DEPLOYMENT.md` and the README security notes.
- Portal users stay in one bucket until the portal forwards the real client address; this ADR does not change `web/lib/auth-api.ts`.
- Still true after this change: buckets are per instance and in memory (see ADR-007).

## Alternatives Rejected

| Option | Reason rejected |
|--------|----------------|
| `framework` | `ForwardedHeaderFilter` does read `X-Forwarded-For` and does change `getRemoteAddr()`, but it never checks who sent the header, so any client can choose its own bucket (claim 5). |
| Read `X-Forwarded-For` in `RateLimitInterceptor` | Duplicates trust logic in application code and is easy to get wrong. The container already implements it. |
| App-level `app.ratelimit.trusted-proxies` list | Possible, but a second place to configure what Tomcat already provides, and it would need its own right-to-left parsing and tests. |
| Always trust private ranges | The case the default regex already makes risky. |
| Leave it as is | All users behind a proxy share one bucket. |
