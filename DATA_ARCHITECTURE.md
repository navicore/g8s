# G8S - Data Architecture & Traffic Visualization

## Data Pipeline Overview

### Phase 1: Core K8s Data (MVP)
Using kube-rs for all Kubernetes API interactions, consuming standard YAML/JSON responses.

```rust
// Core data flow
K8s API → kube-rs Client → Event Stream → Game State → Bevy ECS → Visual Updates
```

### Phase 2: Basic Traffic Metrics
Leveraging existing Kubernetes observability without additional instrumentation.

### Phase 3: Advanced Traffic Monitoring (eBPF)
Real-time network flow visualization using eBPF for deep packet inspection.

## Kubernetes Data Sources

### Primary API Resources (via kube-rs)
```rust
use kube::{Api, Client, runtime::watcher};

// Resources we'll watch
- v1::Pod
- v1::Service  
- v1::Namespace
- apps/v1::Deployment
- apps/v1::StatefulSet
- apps/v1::DaemonSet
- networking.k8s.io/v1::Ingress
- v1::ConfigMap
- v1::Secret
- v1::PersistentVolumeClaim
- networking.k8s.io/v1::NetworkPolicy
```

### Data Transformation Pipeline
```rust
// Example structure
struct K8sToGameEntity {
    // Raw k8s data
    raw_yaml: serde_json::Value,
    metadata: ObjectMeta,
    
    // Computed game data
    position: Vec3,
    health_state: HealthState,
    connections: Vec<EntityId>,
    visual_state: VisualState,
}

// Watcher pattern for real-time updates
async fn watch_pods(client: Client, game_state: Arc<Mutex<GameState>>) {
    let pods: Api<Pod> = Api::all(client);
    let watcher = watcher(pods, watcher::Config::default());
    
    pin_mut!(watcher);
    while let Some(event) = watcher.try_next().await? {
        match event {
            Event::Applied(pod) => update_pod_entity(pod, game_state),
            Event::Deleted(pod) => remove_pod_entity(pod, game_state),
            Event::Restarted(pods) => rebuild_pod_entities(pods, game_state),
        }
    }
}
```

## Traffic Visualization Strategy

### Level 1: Service Discovery & Endpoints
**Data Source**: Kubernetes Service and Endpoints objects
**Visualization**: Static connection lines between services and backing pods

```rust
// Parse service selectors to find pod connections
struct ServiceConnection {
    service: String,
    namespace: String,
    selector: BTreeMap<String, String>,
    endpoints: Vec<PodReference>,
    port_mappings: Vec<PortMapping>,
}
```

**Visual**: Glowing conduits between service nodes and pod machinery

### Level 2: Metrics-Based Traffic
**Data Sources**: 
- Prometheus metrics (if available)
- Metrics Server API
- Service mesh metrics (Istio/Linkerd)

```rust
// Traffic intensity from metrics
struct TrafficFlow {
    source: EntityId,
    destination: EntityId,
    requests_per_second: f32,
    bytes_per_second: f64,
    error_rate: f32,
    p95_latency_ms: f32,
}
```

**Visual**: Animated particles flowing through pipes, intensity/color based on metrics

### Level 3: Network Policy Visualization
**Data Source**: NetworkPolicy objects
**Visualization**: Force fields and barriers showing allowed/blocked traffic

```rust
struct NetworkPolicyVisual {
    affected_pods: Vec<PodSelector>,
    ingress_rules: Vec<IngressRule>,
    egress_rules: Vec<EgressRule>,
    // Visual representation
    barrier_mesh: Handle<Mesh>,
    barrier_color: Color,
}
```

### Level 4: eBPF Real-Time Traffic (Advanced)

**Integration Architecture**:
```rust
// Separate eBPF agent running on nodes
eBPF Probe → Ring Buffer → gRPC Stream → Game Client

// Or via Kubernetes CRDs
eBPF Agent → Custom Resource → K8s API → kube-rs → Game
```

**Potential eBPF Solutions**:
1. **Cilium Hubble**: Provides gRPC API for flow data
2. **Pixie**: Full observability platform with eBPF
3. **Custom eBPF**: Using aya-rs (Rust eBPF framework)

```rust
// Example eBPF flow data structure
struct NetworkFlow {
    timestamp: Instant,
    source_pod: String,
    source_ip: IpAddr,
    dest_pod: Option<String>,
    dest_ip: IpAddr,
    dest_port: u16,
    protocol: Protocol,
    bytes: u64,
    packets: u64,
    direction: FlowDirection,
    latency_us: Option<u64>,
}
```

**Visual**: Real-time particle streams, packet bursts, traffic waves

## Traffic Visual Representations

### Visual Language for Network Traffic

#### Connection Types
- **HTTP/HTTPS**: Glowing data packets in tubes
- **gRPC**: Streaming energy beams
- **Database**: Heavy cargo containers
- **Message Queue**: Conveyor belts with packages
- **TCP**: Solid connection pipes
- **UDP**: Dotted/intermittent streams

#### Traffic Characteristics
- **Volume**: Pipe diameter, particle density
- **Latency**: Particle speed, color temperature
- **Errors**: Red sparks, broken particles
- **Retries**: Particles bouncing back
- **Timeouts**: Particles fading out
- **Circuit Breaking**: Emergency valves closing

### Performance Considerations

#### Data Aggregation
```rust
// Aggregate flows to prevent overwhelming visualization
struct AggregatedFlow {
    source_deployment: String,
    dest_service: String,
    total_requests: u64,
    total_bytes: u64,
    time_window: Duration,
}

// Sampling strategy for high-traffic systems
struct FlowSampler {
    sample_rate: f32,  // e.g., 0.01 for 1% sampling
    aggregation_window: Duration,
}
```

#### LOD for Traffic
- **Far**: Show only service-to-service flows
- **Medium**: Show deployment-level traffic
- **Close**: Show individual pod connections
- **Inside**: Show container port-level detail

## Implementation Phases

### MVP: Static Topology
- Service → Pod connections from selectors
- Ingress paths visualization
- Network policy barriers
- No real traffic data yet

### Phase 2: Basic Metrics
- Integrate with Prometheus (if available)
- Show basic request rates
- CPU/Memory pressure affects visual state
- Simple particle effects for known connections

### Phase 3: Service Mesh Integration
- Istio/Linkerd sidecar metrics
- Traffic splitting visualization
- Circuit breaker states
- Retry and timeout visualization

### Phase 4: eBPF Power User
- Real-time packet flows
- Latency heatmaps
- Security anomaly detection
- DNS query visualization
- TCP connection state machines

## Data Storage Strategy

```rust
// In-memory cache for game state
struct ClusterCache {
    pods: HashMap<String, PodEntity>,
    services: HashMap<String, ServiceEntity>,
    flows: RingBuffer<NetworkFlow>,  // Circular buffer for flows
    metrics: TimeSeriesCache,  // Rolling window of metrics
}

// Persistent storage for sessions
struct SessionStore {
    sqlite_path: PathBuf,  // Store interesting findings
    bookmarks: Vec<ViewBookmark>,
    incident_snapshots: Vec<ClusterSnapshot>,
}
```

## Security & Performance

### RBAC Requirements
```yaml
# Minimum permissions needed
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: g8s-viewer
rules:
- apiGroups: ["*"]
  resources: ["*"]
  verbs: ["get", "list", "watch"]
```

### Rate Limiting
- Implement backpressure for watch streams
- Throttle visualization updates to 60 FPS
- Sample high-frequency flows
- Cache API responses appropriately

The phased approach lets us start with static k8s API data and progressively add traffic intelligence, ultimately reaching eBPF-powered real-time network visibility that would make debugging distributed systems feel like watching a living, breathing machine.