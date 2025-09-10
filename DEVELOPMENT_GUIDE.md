## openTCS Extension & Development Guide

This guide explains how to extend openTCS for secondary development, including:
- Adding new routing and dispatching/scheduling algorithms
- Enhancing simulation capabilities
- Building a modern monitoring/observability system
- Creating a more powerful plant map/modeling tool

It references key modules, interfaces, and DI bindings used in the stock distribution.


### 1. Architecture overview (what to extend where)
- **Kernel (server)**: `opentcs-kernel`
  - Hosts services, vehicle controllers, and loads strategy modules using Guice
  - Entry point: `org.opentcs.kernel.RunKernel` wires modules: Dispatcher, Router, Scheduler
- **APIs**: `opentcs-api-base`, `opentcs-api-injection`
  - Public interfaces for Router/Dispatcher/Scheduler, services, data model, DI extension points
- **Default strategies**: `opentcs-strategies-default`
  - Baseline implementations of Dispatcher, Router, Scheduler (good starting points to replace)
- **Vehicle communication**: `opentcs-commadapter-*`
  - Adapters and loopback simulator for testing
- **Kernel extensions / services**: `opentcs-kernel-extension-http-services`, `...-rmi-services`
  - Web/RMI services and extension injection
- **Clients/Tooling**: `opentcs-modeleditor`, `opentcs-operationsdesk`, `opentcs-kernelcontrolcenter`, `opentcs-plantoverview-*`

Key doc: `opentcs-documentation/src/docs/users-guide/02_system-overview.adoc`


### 2. Dependency Injection and module replacement
openTCS uses Guice to bind strategy implementations. At startup, the kernel:
- Loads default modules: `DefaultDispatcherModule`, `DefaultRouterModule`, `DefaultSchedulerModule`
- Overrides them with custom modules found via `ServiceLoader` (see `RunKernel.customConfigurationModule()`)

To replace a strategy:
1) Create your own Guice module extending `KernelInjectionModule`
2) Bind your implementation for the relevant interface(s)
3) Register the module via Java `META-INF/services` (ServiceLoader) in your Gradle subproject so the kernel discovers it


### 3. Adding new routing algorithms

3.1 Key interfaces/classes
- `org.opentcs.components.kernel.Router` (API)
- `org.opentcs.strategies.basic.routing.DefaultRouter` (baseline implementation with pluggable components)
- `PointRouter` + `PointRouterFactory` (computes point-to-point steps)
- Graph & cost evaluation:
  - `ShortestPathPointRouter` (JGraphT-based), factories for Dijkstra/Bellman-Ford/Floyd-Warshall
  - `EdgeEvaluator*` implementations for costs (distance, travel time, occupancy, etc.)

3.2 Options for extension
- Add a new `PointRouterFactory` (e.g., A*, CH, multi-criteria):
  - Implement `PointRouterFactory`
  - Produce a `PointRouter` using your algorithm (JGraphT or custom)
  - Bind your factory in a custom Router module
- Add/replace cost evaluators:
  - Implement `EdgeEvaluator` variants (time-dependent costs, turns/rotations, congestion penalties, vehicle-size constraints)
  - Contribute bindings via a `MapBinder` in your module
- Introduce dynamic routing policies:
  - Hook into `DefaultRouter` or provide a custom `Router` implementation to support rerouting triggers, avoidance zones, partial route recomputation

3.3 Example binding sketch (module)
```java
public class CustomRouterModule extends KernelInjectionModule {
  @Override
  protected void configure() {
    bindRouter(CustomRouter.class); // or bind(Router.class).to(CustomRouter.class)
    bind(PointRouterFactory.class).to(AStarPointRouterFactory.class);
    edgeEvaluatorBinder()
      .addBinding("time").to(EdgeEvaluatorTime.class);
    edgeEvaluatorBinder()
      .addBinding("turning").to(EdgeEvaluatorTurningCost.class);
  }
}
```

3.4 Configuration
- Use `@ConfigurationPrefix` classes similar to `ShortestPathConfiguration` to expose config:
  - Algorithm choice, heuristic weights, penalties, dynamic toggles
- Bind configuration instances in your module via `getConfigBindingProvider()`


### 4. Dispatching and scheduling algorithms

4.1 Dispatcher (order assignment, park/recharge, reroute)
- Relevant classes:
  - `DefaultDispatcher`, `FullDispatchTask` and its phases
  - `OrderAssigner`, `TransportOrderUtil` for assignment/activation
- Extend by:
  - Replacing `OrderAssigner` with a scoring or optimization-based matcher (e.g., Hungarian, MCMF)
  - Custom phases for prioritization, batch assignment, SLA/due-time handling
  - Enhanced energy-aware policies (predictive charging, charger queue modeling)
  - Rerouting triggers on incidents/congestion (`DefaultDispatcher.reroute*` utilities)

4.2 Scheduler (collision/deadlock avoidance)
- Interfaces/classes:
  - `org.opentcs.components.kernel.Scheduler`, `DefaultScheduler`
  - `ReservationPool`, `AllocatorTask`, `AllocationAdvisor` (policy hook)
- Extend by:
  - Implementing a custom `AllocationAdvisor` to change fairness/priority/look-ahead window
  - Adding banker-style safe-state checks or zone reservations
  - Replacing `DefaultScheduler` entirely to use tokens, time slots, or reservation waves

4.3 DI binding sketch
```java
public class CustomSchedulerModule extends KernelInjectionModule {
  @Override
  protected void configure() {
    bindScheduler(CustomScheduler.class); // or bind(Scheduler.class).to(CustomScheduler.class)
    bind(AllocationAdvisor.class).to(PriorityAwareAdvisor.class);
  }
}
```

4.4 Configuration
- Introduce config entries for priorities, max look-ahead steps, deadlock mitigation strategy, starvation thresholds


### 5. Enhancing simulation capabilities

Goals:
- High-fidelity physics (optional), stochastic delays, actuator limits
- Sensor/pose noise, localization drift, recovery behavior
- Traffic incidents: blocked edges, dynamic speed limits, lane closures
- Batch scenario execution and reproducible seeds

Entry points:
- Start from `opentcs-commadapter-loopback` (virtual vehicle) and `DefaultVehicleController`
- Extend the loopback adapter:
  - Add a motion model (trapezoidal velocity, acceleration limits)
  - Simulate pose noise and reporting frequency
  - Support pausing/fault injection via adapter commands
- Integrate with Scheduler:
  - Honor allocations and report blocked states
  - Expose simulated timing to affect route cost (via Router edge evaluators)

Useful patterns:
- Add a `SimulationService` kernel extension to coordinate scenarios
- Provide HTTP endpoints (in `kernel-extension-http-services`) to control simulation: load scenario, start/stop, inject incident, set random seed
- Export structured events on `ApplicationEventBus` for observability and post-run analysis


### 6. Modern monitoring/observability

Targets:
- Metrics: assignment latency, route computation time, allocation wait time, queue sizes, reroute frequency, charger occupancy
- Tracing for critical flows (dispatch → routing → scheduling → controller → adapter)
- Event streams: vehicle state, adapter notifications, allocation changes

Implementation outline:
- Metrics
  - Add a kernel extension that instruments core services (Dispatcher, Router, Scheduler) via decorators or event subscribers
  - Choose a metrics backend: Prometheus (HTTP /metrics), OpenTelemetry Metrics, Micrometer bridge
- Logs/Tracing
  - Wrap key operations with OpenTelemetry spans (route compute, allocation attempt, assignment)
  - Correlate transport order IDs and vehicle IDs across spans
- Dashboards
  - Build Grafana dashboards for system health and flow performance
  - Optionally integrate a web UI card in `plantoverview-common` to surface live KPIs

HTTP APIs:
- Extend `opentcs-kernel-extension-http-services` with read-only endpoints for metrics snapshots and event history if you avoid dedicated collectors


### 7. Stronger plant map and model tooling

Goals:
- Advanced editing: lanes, turn restrictions, widths, speed zones, one-way arcs
- Layers: production areas, no-go zones, dynamic closures
- Validation: connectivity, capacity, min turning radius, clearance
- Import/export: GeoJSON/OSM, CAD DXF (optional), CSV interop

Approach:
- Extend `opentcs-modeleditor` and `plantoverview-*`:
  - Data model: add properties on `Point`, `Path`, `LocationType`, `Vehicle` (width, turning radius, speed profile)
  - Persist via existing plant model services; ensure migration of existing models
  - Editor UI: new property panels, drawing tools for zones/lanes, snapping & constraints
  - Live validation panel with fixes/suggestions
- Router integration:
  - Edge evaluators read new attributes (e.g., speed zones/turn costs) to affect route costs
  - Vehicle-specific graph build respecting width/turn restrictions


### 8. Configuration and packaging

- Add configuration classes using `@ConfigurationPrefix`, similar to `ShortestPathConfiguration`
- Bind them in your modules using `getConfigBindingProvider()`
- Provide sensible defaults and expose YAML/Properties in the distribution
- Package new modules as Gradle subprojects; register via `META-INF/services`


### 9. Testing strategy

- Unit tests
  - Algorithmic units (routing heuristic/costs, assignment scoring, advisor policy) with deterministic fixtures
- Integration tests
  - Kernel boots with custom modules; simulate vehicles via loopback
  - Scenarios for congestion, deadlock, charger queues, blocked edges; assert KPIs and outcomes
- Performance tests
  - Benchmark route computation and dispatch throughput under varying graph sizes and order rates


### 10. Migration and rollout plan

1) Introduce modules side-by-side with feature flags (config driven)
2) Shadow routing/scheduling decisions and compare with baseline in logs/metrics
3) A/B test on subsets of vehicles/orders; gradually increase coverage
4) Bake in failure fallbacks: on exception or degraded KPIs, switch to default strategies


### 11. Quick start checklist

- Create subprojects:
  - `custom-router`, `custom-scheduler`, `custom-dispatcher`, `simulation-ext`, `monitoring-ext`, `map-tools-ext`
- For each, implement:
  - Guice module extending `KernelInjectionModule`
  - Implementations and configuration classes
  - `META-INF/services` entry for ServiceLoader discovery
- Start kernel and verify bindings:
  - Logs should show your modules loaded and configuration values applied


### 12. Reference hotspots (by file)

- Kernel composition
  - `opentcs-kernel/src/guiceConfig/java/org/opentcs/kernel/RunKernel.java`
- Dispatcher
  - `opentcs-strategies-default/.../dispatching/FullDispatchTask.java`
  - `.../dispatching/phase/assignment/OrderAssigner.java`
  - `.../dispatching/DefaultDispatcher.java`
- Router
  - `opentcs-strategies-default/.../routing/DefaultRouter.java`
  - `.../routing/jgrapht/*PointRouterFactory.java`, `ShortestPathPointRouter.java`
  - `.../routing/*EdgeEvaluator*`
- Scheduler
  - `opentcs-strategies-default/.../scheduling/DefaultScheduler.java`
  - `.../scheduling/AllocatorTask.java`, `ReservationPool.java`, `AllocationAdvisor`
- Vehicle control & simulation
  - `opentcs-kernel/.../vehicles/DefaultVehicleController.java`
  - `opentcs-commadapter-loopback/...`
- Services & HTTP API
  - `opentcs-kernel-extension-http-services/...`


### 13. Roadmap suggestions (optional)

- Routing
  - A* with admissible heuristic; time-dependent edges; contraction hierarchies for large graphs
  - Multi-criteria optimization (Pareto frontier) with policy selection
- Scheduling
  - Priority and fairness; banker-style checks; reservation horizons; zone-based locks
- Dispatcher
  - Hungarian/MCMF batch assignment; predictive charging; SLA-driven deferrals
- Simulation
  - Scenario DSL; randomized seeds; incident injection; physics-lite motion model
- Monitoring
  - Prometheus+Grafana, OpenTelemetry traces, structured events, SLO dashboards
- Map tooling
  - Speed/turn zones; lane directions; importers; validation wizards


This guide should give you the end-to-end blueprint to add algorithms, simulation, monitoring, and editor features while staying aligned with openTCS’s architecture and extension mechanisms.


