# k3s-PCONXT

Kubernetes manifests to deploy [PCONXT](https://github.com/StyxUT/PCONXT) (Power Consumption Optimizer Next) on a K3s cluster.

## Overview

This project provides the Kubernetes resources needed to run PCONXT — a Go application for optimizing residential electrical power consumption by coordinating controllable loads against available power conditions and operational policies. The application code lives in the [styxut/PCONXT](https://github.com/StyxUT/PCONXT) repository. The manifest pins an immutable revision tag rather than the mutable `latest` tag.

## Verified release build

Live verification on 2026-11-06 confirmed that the Deployment and Kustomize
image override select release `0.6.2`, promoted as `0.6.2-20261105-a7c9`:

```text
192.168.50.222:32050/styxut/pconxt@sha256:ee50f844c2d6412f6f3b7a05b0ca7c9f1cdb40c03bad3ef69d13f694e9813d0c
```

The image's OCI labels report source revision
`e0c9b27ac2c676bc74060f7a3f07763c30955cdb`, matching Git tag `v0.6.2`.
That revision contains positive-presence freshness fix `6b038d2`, so another
hotfix rollout was unnecessary. The single existing pod remained running.

For Beads issue `pc-tx8n`, live logs confirmed fresh positive body-control
evidence before Eggbert's 08:30:58 charging start with 2,019 W Export, followed
by observed `Charging` at 08:31:47. Charon also started at 09:47:38 with
3,149 W Export and reported `Charging` at 09:48:10. All times are
America/Denver on 2026-11-06. These are observed outcomes, not just successful
MQTT publications. Existing presence-freshness regression tests and the
`internal/app` and `internal/integrations/teslablemqtt` package suites passed.

## Manifests

| File | Kind | Description |
|------|------|-------------|
| `pconxt-deployment.yaml` | `Deployment` | Single-replica deployment in the `default` namespace, pinned to `k3s-worker-01` and using the immutable image digest in the private registry. Uses a `Recreate` strategy, listens on port `8866`, and configures startup, liveness, and readiness probes. |
| `pconxt-svc.yaml` | `Service` | Exposes port `8866` as NodePort `30886` for HAProxy. |
| `kustomization.yaml` | `Kustomization` | Kustomize overlay that bundles the Deployment and Service, generates the `pconxt-secret` from files in `secrets/`, and disables the name-suffix hash. |
| `pconxt.env.example` | Example configuration | Sanitized reference containing every application setting represented by the live Deployment. |

## Prerequisites

- A K3s (or any Kubernetes) cluster
- `kubectl` configured for the target cluster
- (Optional) `kustomize` or `kubectl` v1.14+

## Usage

### 1. Prepare secrets

Create the secret files in the `secrets/` directory:

```bash
echo -n 'postgres://user:pass@host:5432/db?sslmode=disable' > secrets/postgres_dsn.txt
echo -n '[{"name":"myCar","vin":"..."}]' > secrets/tesla_vehicle_seed.json

# MQTT credentials — leave empty if no authentication is required
touch secrets/mqtt_user.txt
touch secrets/mqtt_password.txt
```

> The `secrets/` directory is gitignored and will never be committed.

### 2. Configure environment

Edit `pconxt-deployment.yaml` to match your runtime environment: MQTT broker address, Power Metrics URL, forecast sleep settings, log levels, etc.

### 3. Deploy

```bash
kubectl apply -k .
```

This will:
1. Generate the `pconxt-secret` Kubernetes Secret from the secret files.
2. Create the `pconxt` Deployment with one replica in the `default` namespace.
3. Create the `pconxt` Service on port `8866` / NodePort `30886`.

### 4. Verify

```bash
kubectl get pods -l app=pconxt
kubectl get svc pconxt
```

The health endpoints are reachable over HTTP on a worker node at NodePort `30886`:
- `/health/live`
- `/health/ready`

For example:

```bash
curl --fail http://192.168.50.221:30886/health/ready
```

### 5. Remove

```bash
kubectl delete -k .
```

## Configuration

### Environment variables

All runtime configuration is provided through environment variables. Variables with a documented default are optional. Variables without a default are optional (the corresponding feature is disabled when unset) unless marked **Required**.

Sensitive values (`PCONXT_POSTGRES_DSN`, `PCONXT_TESLA_VEHICLE_SEED_JSON`, `PCONXT_API_BEARER_TOKEN_FILE`) should be sourced from the `pconxt-secret` Kubernetes Secret rather than set directly in the Deployment manifest.

| Variable | Required | Default | Description |
|---|---|---|---|
| `PCONXT_HTTP_ADDR` | — | `:8080` | HTTP server bind address (e.g. `:8866`) |
| `PCONXT_ENV` | — | `development` | Deployment environment (`development` or `production`) |
| `PCONXT_CONSOLE_LOG_LEVEL` | — | `debug` | Console log level (`trace`, `debug`, `info`, `warn`, `error`) |
| `PCONXT_POSTGRES_LOG_LEVEL` | — | `warn` | PostgreSQL log level (`trace`, `debug`, `info`, `warn`, `error`) |
| `PCONXT_TIME_ZONE` | — | `America/Denver` | IANA time zone name for the application runtime |
| `PCONXT_POSTGRES_DSN` | No¹ | — | PostgreSQL connection string (`postgres://` or `postgresql://` URI). When unset, persistence is disabled and the application runs in local-only mode. |
| `PCONXT_API_BEARER_TOKEN_FILE` | — | — | Path to a mounted file containing the API bearer token. When unset, API authentication is disabled. |
| `PCONXT_POWER_METRICS_URL` | — | — | HTTPS endpoint for solar/power telemetry polling. When unset, the poller is disabled. |
| `PCONXT_POWER_METRICS_POLL_INTERVAL` | — | `60s` | Power metrics poll interval (Go duration, e.g. `30s`, `65s`). Valid range: `5s`–`5m`. |
| `PCONXT_POWER_METRICS_STALE_AFTER` | — | `2 × poll interval` | How old a snapshot may be before it is reported stale. Must be at least the poll interval and at most `30m`. |
| `PCONXT_TESLA_VEHICLE_SEED_JSON` | — | — | JSON array of vehicle-to-VIN mappings: `[{"name":"myCar","vin":"..."}]`. When unset or empty, Tesla vehicle mapping is disabled. |
| `PCONXT_VENSTAR_THERMOSTAT_SEED_JSON` | — | — | JSON array of thermostat policy and Venstar mapping bootstrap entries. Existing durable records remain authoritative. |
| `PCONXT_THERMOSTAT_COOLING_SIGMOID_T` | — | `0.25` | Thermostat cooling consumer-type sigmoid midpoint. |
| `PCONXT_THERMOSTAT_COOLING_SIGMOID_K` | — | `1` | Thermostat cooling consumer-type sigmoid steepness. |
| `PCONXT_VEHICLE_CHARGING_SIGMOID_T` | — | `1` | Vehicle charging consumer-type sigmoid midpoint. |
| `PCONXT_VEHICLE_CHARGING_SIGMOID_K` | — | `1` | Vehicle charging consumer-type sigmoid steepness. |
| `PCONXT_TESLA_ACTIVE_POLL_INTERVAL` | — | `60s` | How often to poll Tesla charge state during active charging. Must be between `60s`–`10m` and a multiple of `30s`. |
| `PCONXT_TESLA_STALE_RECOVERY_INTERVAL` | — | `6h` | How often to perform stale-data recovery refresh. Must be a whole-second duration between `1h`–`24h`. |
| `PCONXT_TESLA_WAKE_SETTLE_DELAY` | — | `60s` | Delay between wake and read-state-charge during stale-data recovery. Must be a whole-second duration between `10s`–`2m`. |
| `PCONXT_MQTT_HOST` | — | — | Tesla BLE MQTT broker hostname (no scheme, port, or path). When unset, MQTT is disabled. |
| `PCONXT_MQTT_PORT` | — | `1883` | MQTT broker port. Valid range: `1`–`65535`. |
| `PCONXT_MQTT_CLIENT_ID` | — | `PCONXT-TeslaBLE-1` | Stable MQTT client identifier. Must not be empty. |
| `PCONXT_MQTT_TLS_MODE` | — | `disabled` | MQTT transport security (`disabled` or `enabled`). |
| `PCONXT_MQTT_USERNAME_SECRET_REF` | — | — | MQTT username secret reference. Must be paired with `PCONXT_MQTT_PASSWORD_SECRET_REF`. When both are unset, MQTT uses no authentication. |
| `PCONXT_MQTT_PASSWORD_SECRET_REF` | — | — | MQTT password secret reference. Must be paired with `PCONXT_MQTT_USERNAME_SECRET_REF`. |
| `PCONXT_VENSTAR_TRUSTED_CIDRS` | — | — | JSON array of CIDRs containing permitted Venstar endpoint addresses. |
| `PCONXT_VENSTAR_TRUSTED_HOSTNAMES` | — | — | JSON array of exact permitted Venstar endpoint hostnames. Hostname addresses must also be within a trusted CIDR. |
| `PCONXT_FORECAST_SLEEP_ENABLED` | — | `false` | Master switch for forecast-driven sleep mode (`true` or `false`). |
| `PCONXT_FORECAST_SLEEP_BASE_URL` | — | — | HTTP endpoint for the solar irradiance forecast service. Only `http://` is supported in v1; `https://` makes the feature unavailable. |
| `PCONXT_FORECAST_SLEEP_AM_IRRADIANCE_THRESHOLD` | — | `800` | AM solar irradiance cutoff in W/m². Must be a positive integer. |
| `PCONXT_FORECAST_SLEEP_PM_IRRADIANCE_THRESHOLD` | — | `800` | PM solar irradiance cutoff in W/m². Must be a positive integer. |

¹ `PCONXT_POSTGRES_DSN` is required for durable persistence (policy storage, migration tracking). The application runs without it but features that require persistence will be degraded or unavailable.

### Probes and HAProxy

The Kubernetes probes are:

- **Startup**: `GET /health/ready`, allowing up to 120 seconds for startup and database migrations
- **Liveness**: `GET /health/live`, every 30 seconds
- **Readiness**: `GET /health/ready`, every 10 seconds

HAProxy should terminate TLS for `https://pconxt.styxut.net` and forward plain HTTP to NodePort `30886`. Use `GET /health/ready` as the backend health check and require an HTTP `200` response. The pod is pinned to `k3s-worker-01`; NodePort routing is available on both approved workers:

- `192.168.50.221:30886` (`k3s-worker-01`)
- `192.168.50.223:30886` (`k3s-worker-03`)

Example HAProxy backend:

```haproxy
backend pconxt
    option httpchk GET /health/ready
    http-check expect status 200
    server k3s-worker-01 192.168.50.221:30886 check
    server k3s-worker-03 192.168.50.223:30886 check
```

### Service exposure

The `NodePort` Service exposes container/service port `8866` through port `30886` on the worker nodes. It uses cluster routing, so either listed worker address can be used as an HAProxy backend.

### Offline operation

The image is promoted to the cluster's private registry, and MQTT and forecast use in-cluster Services. Power Metrics polling is disabled (`PCONXT_POWER_METRICS_URL` is empty): PCONXT requires an HTTPS URL, while the in-cluster Enphase Service currently exposes HTTP only. The app can start and pass its health checks without internet access, but optimization will not receive fresh Power Metrics until an internal HTTPS endpoint is provided.

### Persistent storage

PCONXT stores durable application state in PostgreSQL and does not require a pod-mounted persistent volume. PostgreSQL storage and backups are managed separately.
