# Yuubin Proxy Configuration Examples

This folder contains documentation for various configuration scenarios. The YAML files are located in the `examples/` subfolder.

## 1. Load Balanced Reverse Proxy
**File:** [examples/load-balanced-reverse-proxy.yml](examples/load-balanced-reverse-proxy.yml)  
**Description:** Distributes incoming traffic across three backend servers. It uses `IP_HASH` to ensure session persistence (sticky sessions) and includes automatic health checks to skip offline servers.

## 2. API Gateway & Virtual Hosts
**File:** [examples/api-gateway-routing.yml](examples/api-gateway-routing.yml)  
**Description:** Demonstrates host-based and path-based routing. Routes `api.example.com` differently based on the version path (`/v1` vs `/v2`) and handles `web.example.com` separately. Includes the rule matching priority order.

## 3. Secure SOCKS5 Proxy
**File:** [examples/secure-socks5-proxy.yml](examples/secure-socks5-proxy.yml)  
**Description:** A classic SOCKS5 proxy configuration with mandatory username/password authentication and IP blacklisting.

## 4. Rate Limiting & TLS (HTTPS)
**File:** [examples/rate-limited-tls-proxy.yml](examples/rate-limited-tls-proxy.yml)  
**Description:** Configures an HTTPS endpoint (TLS v1.3) with a PKCS12 keystore. Includes a per-IP Token Bucket rate limit on the `/api/search` path to prevent DDoS or scraping abuse.

## 5. Proxy Chaining (Upstream)
**File:** [examples/proxy-chaining-upstream.yml](examples/proxy-chaining-upstream.yml)  
**Description:** Useful in corporate environments where outbound requests must be routed through a parent proxy. Demonstrates both server-level chaining (all traffic) and rule-level chaining (per-path and per-host). Includes a host-based rule that permits HTTPS CONNECT on a listed port.

## 6. Advanced Logging
**File:** [examples/logging-advanced.yml](examples/logging-advanced.yml)  
**Description:** Showcases custom Apache-style log formats with a complete token reference (`%h`, `%m`, `%q`, `%>s`, etc.), optional response auditing, and Logback-based file rotation (daily, weekly, monthly, or size-based). Access logs go to **either console or file** (never both) — enabling file logging automatically disables console output for access logs.

## 7. Kubernetes-Ready Authentication
**File:** [examples/kubernetes-auth.yml](examples/kubernetes-auth.yml)  
**Description:** Demonstrates the three authentication sources: YAML files, Kubernetes ConfigMap/Secret directory mounts, and environment variables. Runs both HTTP and SOCKS5 proxies with auth enabled and exposes a `/health` endpoint for K8s liveness probes.

## 8. IP Blacklisting & Admin Server
**File:** [examples/ip-blacklist-admin.yml](examples/ip-blacklist-admin.yml)  
**Description:** Shows how to block known-bad IPs at two scopes: globally (across all proxies) and per-proxy. Also configures the built-in admin server with `/health` and `/metrics` (Prometheus) endpoints.

## 9. Proxy Certificates (Netskope / Zscaler)
**File:** [examples/proxy-certificates.yml](examples/proxy-certificates.yml)  
**Description:** Step-by-step guide for running Yuubin Proxy behind enterprise TLS-intercepting proxies (Netskope, Zscaler, BlueCoat). Explains how to create a custom PKCS12 truststore with the enterprise CA certificate and pass it to the JVM, so upstream HTTPS connections are accepted without `PKIX path validation failed` errors.

---

### How to use these examples

**For Linux Native Packages (.deb / .rpm):**
When installed via a package manager, the primary configuration lives at `/etc/yuubin-proxy/application.yml`. To test an example, simply copy it over the existing file:
```bash
sudo cp docs/examples/api-gateway-routing.yml /etc/yuubin-proxy/application.yml
```

*(Because the native service employs Graceful Live Reload, it will automatically detect the new `application.yml` file modification and seamlessly reload the proxy servers within seconds without dropping any active connections—no `systemctl restart` required!)*

**For Standard Archives (.tar.gz / .zip):**
To start the Java archive proxy with a specific example file:
```bash
./bin/run.sh --config docs/examples/api-gateway-routing.yml
```
