# vpn-sidecar-health Specification

## Purpose

Ensures Gluetun VPN sidecar containers in the `torrents` namespace expose Kubernetes readiness and liveness health checks so pods with stalled or disconnected VPN tunnels are removed from Service endpoints and restarted automatically.

## Requirements

### Requirement: VPN sidecars report readiness based on tunnel health
Every `*-gluetun` sidecar container in the `torrents` namespace SHALL define a Kubernetes `readinessProbe` that verifies the VPN tunnel is operational before the pod is marked `Ready`.

#### Scenario: Tunnel is healthy
- **WHEN** the Gluetun healthcheck succeeds after initial VPN startup
- **THEN** Kubernetes marks the pod `Ready` and includes it in Service endpoints

#### Scenario: Tunnel drops or stalls
- **WHEN** the Gluetun healthcheck fails consecutively beyond the readiness threshold
- **THEN** Kubernetes marks the pod `NotReady` and removes it from Service endpoints

### Requirement: VPN sidecars automatically restart on persistent tunnel failure
Every `*-gluetun` sidecar container in the `torrents` namespace SHALL define a Kubernetes `livenessProbe` with an initial delay sufficient for VPN bootstrap so kubelet restarts the container when a tunnel remains unresponsive.

#### Scenario: Transient VPN reconnect during startup
- **WHEN** Gluetun is within its initial startup window (`initialDelaySeconds >= 90`)
- **THEN** kubelet does not terminate the container prematurely

#### Scenario: Persistent tunnel wedge
- **WHEN** the Gluetun healthcheck fails consecutively beyond the liveness failure threshold
- **THEN** kubelet restarts the `*-gluetun` container to re-establish the VPN connection
