# 🛡️ Private Server

To enhance privacy and control, you can host your own private server. This keeps all message data within your infrastructure while maintaining push notification capabilities through our public server at `api.sms-gate.app`. This setup eliminates the need to configure Firebase Cloud Messaging (FCM) or rebuild the Android app, but it does demand some technical know-how.

<center>
```mermaid
flowchart
    %% === MAIN BLOCKS ===
    Users["👥 Users"]
    Android["🤖 SMSGate App"]

    subgraph PrivateServer["Private Server"]
        GoServerPrivate["🐹 Server"]
        GoWorkerPrivate["🐹 Worker"]
        DB["🦭 DB"]

        GoServerPrivate <--> DB
        GoWorkerPrivate --> DB
    end

    subgraph Google["Google"]
        FCM["🔥 FCM"]
    end

    subgraph PublicServer["Public Server"]
        GoServerPublic["🐹 api.sms-gate.app"]
    end

    %% === CONNECTIONS ===
    
    Users -->|REST API| GoServerPrivate
    GoServerPrivate -->|notification| GoServerPublic
    GoServerPublic -->|notification| FCM
    FCM -->|PUSH| Android
    Android <--> GoServerPrivate

    %% === ALTERNATIVE NOTIFICATION PATH ===
    Android -.->|SSE| GoServerPrivate

    %% === STYLING ===
    classDef altConn stroke-dasharray: 5 5,stroke:#888,fill:none;
    class Android,GoServerPrivate,GoWorkerPrivate,DB altConn;
```
</center>

## ✅ Prerequisites

=== "🐳 With Docker"
    - Docker installed on Linux VPS
    - MySQL/MariaDB server with empty database and privileged user
    - Reverse proxy with valid SSL certificate ([project CA](../services/ca.md) supported)

=== "🖥️ From Sources"
    - Git and Go 1.24+ toolchain
    - MySQL/MariaDB server with empty database and privileged user
    - Reverse proxy with valid SSL certificate ([project CA](../services/ca.md) supported)

=== "📦 With Helm"
    - Kubernetes cluster with Helm 3+

## 🔐 Registration Authorization

In private mode the server distinguishes two registration paths:

- **New account (Sign Up)**: requires the `gateway.private_token`.
- **Existing account (Sign In / By Code)**: authenticated with the account's username and password, or a one-time login code generated from an already-registered device. The private token is not required.

The account credentials are account-owner credentials: they are the same pair used by the `/api/3rdparty/v1` API and already grant full access to the account's devices and messages. Treat them accordingly when sharing API access.

## 📦 Installation Methods

=== "🐳 With Docker"

    ```sh title="Docker Command"
    docker run -d --name sms-gateway \
        -p 3000:3000 \
        -v $(pwd)/config.yml:/app/config.yml \
        ghcr.io/android-sms-gateway/server:latest
    ```

=== "🖥️ From Sources"

    1. **Build the binary**
    ```sh
    git clone https://github.com/android-sms-gateway/server.git
    cd server
    go build -o sms-gateway ./cmd/sms-gateway
    chmod +x sms-gateway
    ```

    2. **Run database migrations**
    ```sh
    ./sms-gateway db:migrate up
    ```

    3. **Launch the server**
    ```sh
    ./sms-gateway
    ```

=== "📦 With Helm"

    1. **Add the chart repository**
    ```sh
    helm repo add sms-gate https://s3.sms-gate.app/charts
    helm repo update
    ```

    2. **Create values.yaml file**
    ```yaml title="values.yaml"
    image:
      pullPolicy: IfNotPresent

    database:
      deployInternal: true
      mariadb:
        rootPassword: ${GENERATE_MARIADB_ROOT_PASSWORD}
      password: ${GENERATE_DATABASE_PASSWORD}

    gateway:
      privateToken: ${GENERATE_PRIVATE_TOKEN}
    ```

    3. **Install the chart**
    ```sh
    helm upgrade --install sms-gate-server sms-gate/server \
        --create-namespace \
        --namespace sms-gate \
        --values values.yaml
    ```
    !!! danger "Security Warning"  
        **Never commit secrets to version control!**  
        Replace placeholder values with actual high-entropy secrets:
        
        - Generate unique passwords/tokens using: `openssl rand -base64 32`
        - Use environment variables or secret management tools
        - Consider [sealed-secrets](https://github.com/bitnami-labs/sealed-secrets) for Kubernetes
        - Use cloud secret managers (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager)

    For detailed Helm chart documentation, see [Helm Chart Documentation](https://github.com/android-sms-gateway/server/blob/master/deployments/helm-chart/README.md).

## 🌐 Reverse Proxy Configuration

### Example Nginx Configuration

```nginx title="Example Nginx Config"
location / {
    proxy_pass http://localhost:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
}
```

!!! note "API URL Structure"
    When configuring clients to interact with your private server, remember that the URL path must include `/api` as a prefix:
    
    - **Android App**: `https://your-domain.com/api/mobile/v1`
    - **External API Calls**: `https://your-domain.com/api/3rdparty/v1/...`
    
    This differs from the cloud server (`api.sms-gate.app`) where the `api` part is in the domain name. See [Getting Started with Private Server](../getting-started/private-server.md#using-the-api) for details.

<figure markdown>
  ![Private Server Settings](../assets/private-server.png){ width="400" align=center }
  <figcaption>Android app configured for a private server</figcaption>
</figure>

### SSE (Event Stream) Configuration

The Android app can keep a long-lived Server-Sent Events connection open at `/api/mobile/v1/events` to receive messages in real time. A reverse proxy must not buffer this response and must keep it open while the server sends keepalives (every 15 seconds by default).

```nginx title="Nginx SSE Configuration"
location /api/mobile/v1/events {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 1h;
}
```

!!! warning "Do not buffer SSE"
    If `proxy_buffering` stays on, events may arrive in bursts or the stream may stall. The server also sends `X-Accel-Buffering: no`, but an explicit `proxy_buffering off;` is more reliable. Keep `proxy_read_timeout` well above the keepalive interval (`SSE__KEEP_ALIVE_PERIOD_SECONDS`, 15s by default). The Android app treats 60 seconds of silence as a dead stream and reconnects, so keep the keepalive interval below 60 seconds, with enough margin for scheduling or network delay; raising the keepalive to or above 60 seconds also requires raising the app's read timeout.

### VPN and Split Tunneling

If the private server is reachable only through a VPN (Tailscale, WireGuard, etc.), keep the server route stable. With split tunneling, the device may send some traffic through the tunnel and some directly; if the route changes while the SSE stream is open, the connection can hang without a TCP reset. The Android app detects a stalled stream after 60 seconds and reconnects, but configuring the server's domain or IP to always use the tunnel (or always bypass it) avoids the drop.

### Advanced Configuration

For SSL termination and advanced routing scenarios, consider:

- Enabling HTTP/2 support
- Configuring proper timeout values
- Adding security headers
- Setting up rate limiting
- Implementing proxying for SSE connections (see [SSE Configuration](#sse-event-stream-configuration))

!!! warning "Rate limiting is not built in"
    The server does not throttle authentication attempts itself. Deployments must enforce request rate limiting at the reverse proxy (the reference Docker Swarm/Traefik deployment ships per-router limits). Without an edge limiter, account credentials can be brute-forced.

## Message Queue Limits

The server implements queue limits to prevent devices from being overwhelmed with message processing tasks. These limits are configurable for Private Server deployments.

### Overview

Queue limits monitor device message queues and enforce three types of limits:

| Limit Type          | Description                                             |
| ------------------- | ------------------------------------------------------- |
| **Max Pending**     | Maximum number of pending messages in a device's queue  |
| **Max Pending Age** | Maximum age of pending messages before they're rejected |
| **Max Failed**      | Maximum failed messages in a time window                |

When any limit is exceeded, the API returns **HTTP 503 Service Unavailable**.

### Configuration

Configure queue limits via environment variables:

| Variable                                  | Description                              | Default         |
| ----------------------------------------- | ---------------------------------------- | --------------- |
| `MESSAGES__QUEUE__MAX_PENDING`            | Maximum pending messages per device      | `0` (unlimited) |
| `MESSAGES__QUEUE__MAX_PENDING_AGE`        | Maximum age of pending messages          | `0` (unlimited) |
| `MESSAGES__QUEUE__MAX_FAILED`             | Maximum failed messages in time window   | `0` (unlimited) |
| `MESSAGES__QUEUE__MAX_FAILED_AGE`         | Time window for failed message counting  | `0` (unlimited) |
| `MESSAGES__QUEUE__STATS_REFRESH_INTERVAL` | Interval for refreshing queue statistics | `5s`            |
| `MESSAGES__QUEUE__STATS_CACHE_TTL`        | Cache TTL for limit check results        | `60s`           |

## ⚙️ Background Worker

The background worker operates as a separate process from the main server and handles these core maintenance tasks:

- **`devices:cleanup`**: Removes inactive devices older than retention period
- **`messages:cleanup`**: Cleans up old message records
- **`messages:hashing`**: Processes message content for privacy compliance

### Launching the Worker

=== "🐳 With Docker"

    ```sh title="Docker Command"
    docker run -d --name sms-gateway-worker \
        -v $(pwd)/config.yml:/app/config.yml \
        ghcr.io/android-sms-gateway/server:latest \
        /app/app worker
    ```

=== "🖥️ From Sources"

    Use the same binary as the main server:

    ```sh
    ./sms-gateway worker
    ```

=== "📦 With Helm"

    The Helm chart automatically deploys the worker as a separate deployment. No additional configuration is needed beyond the main `values.yaml`.

### Worker Configuration

The worker uses the following sections from the `config.yml`:

```yaml
http:
  listen: :3000  # Metrics endpoint
database:
  host: localhost
  port: 3306
  user: root
  password: root
  database: sms
  timezone: UTC
tasks:
  devices_cleanup:
    interval: 24h
    max_age: 720h  # 30 days
  messages_cleanup:
    interval: 24h
    max_age: 720h  # 30 days
  messages_hashing:
    interval: 168h  # 7 days
```

### Monitoring

The worker exposes Prometheus metrics at `/metrics`:

- `worker_executor_active_tasks_total`: Current running tasks count
- `worker_executor_task_result_total{task, result}`: Task success/failure counts
- `worker_executor_task_duration_seconds{task}`: Task execution duration histogram

For production deployments, set up alerts for:

- Task failures exceeding threshold (monitor `worker_executor_task_result_total{result="error"}`)
- Tasks running longer than expected (monitor `worker_executor_task_duration_seconds`)
- Worker process downtime (monitor process uptime)

### Operational Best Practices

- **Task Configuration**: Adjust intervals based on your data volume and retention requirements
- **Batch Processing**: For high-volume systems, consider shorter intervals with smaller batch sizes
- **Zero-Downtime Updates**: Worker can be restarted independently of the main server
- **Lock Management**: The worker uses MySQL named locks (e.g., `worker:devices:cleanup`) to coordinate execution
