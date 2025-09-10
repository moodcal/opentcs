# openTCS Kernel Module - Detailed Architecture Guide

## Overview

The `opentcs-kernel` module is the core server component of openTCS, implementing the transportation control system's runtime engine. It manages vehicles, coordinates transport orders, handles resource allocation, and provides services to client applications.

## Module Structure

```
opentcs-kernel/
├── src/
│   ├── guiceConfig/          # Dependency injection configuration
│   ├── main/java/org/opentcs/kernel/
│   │   ├── extensions/       # Kernel extensions (watchdog, control center)
│   │   ├── peripherals/      # Peripheral device management
│   │   ├── persistence/      # Model persistence layer
│   │   ├── services/         # Core kernel services
│   │   ├── vehicles/         # Vehicle control and communication
│   │   └── workingset/       # Data management and working sets
│   └── dist/                 # Distribution files and scripts
```

## Core Components

### 1. Kernel Lifecycle Management

#### StandardKernel
- **Purpose**: Main kernel implementation implementing `LocalKernel` interface
- **Key Features**:
  - State machine management (MODELLING → OPERATING → SHUTDOWN)
  - Extension registration and lifecycle
  - Event bus coordination
  - Thread-safe state transitions

```java
// State transitions are handled by different KernelState implementations
Map<Kernel.State, Provider<KernelState>> stateProviders
```

#### KernelStarter
- **Purpose**: Initializes and starts the kernel with all modules
- **Process**:
  1. Registers kernel extensions
  2. Initializes the kernel
  3. Loads plant model
  4. Transitions to OPERATING state

#### Kernel States
- **KernelStateModelling**: Model creation and parameter setup
- **KernelStateOnline**: Basic online operations without order processing
- **KernelStateOperating**: Full operation with transport order processing
- **KernelStateShutdown**: Graceful shutdown process

### 2. Dependency Injection (Guice Configuration)

#### DefaultKernelInjectionModule
- **Purpose**: Main Guice module binding all kernel services
- **Key Bindings**:
  - Core services (PlantModelService, VehicleService, etc.)
  - Strategy components (Dispatcher, Router, Scheduler)
  - Vehicle and peripheral controllers
  - Event bus and executor services

#### Service Discovery
- Uses `ServiceLoader` to discover custom `KernelInjectionModule` implementations
- Allows runtime replacement of default strategies
- Configuration via `META-INF/services/org.opentcs.customizations.kernel.KernelInjectionModule`

### 3. Vehicle Management System

#### DefaultVehicleController
- **Purpose**: Bridge between kernel and vehicle communication adapters
- **Key Responsibilities**:
  - Vehicle state synchronization
  - Movement command processing
  - Resource allocation coordination
  - Error handling and recovery

```java
public class DefaultVehicleController implements VehicleController, Scheduler.Client
```

#### Vehicle Controller Pool
- **LocalVehicleControllerPool**: Manages active vehicle controllers
- **DefaultVehicleControllerPool**: Factory for creating controllers
- **VehicleCommAdapterRegistry**: Registry for communication adapters

#### Vehicle Communication
- **Adapter Interface**: `VehicleCommAdapter` for vehicle-specific protocols
- **Process Model**: `VehicleProcessModel` for state tracking
- **Command Processing**: Movement commands, load handling, energy management

### 4. Core Services

#### Plant Model Service (StandardPlantModelService)
- **Purpose**: Manages the plant topology and model data
- **Features**:
  - Model loading/saving via `ModelPersister`
  - Object lifecycle management
  - Event publishing for model changes
  - Integration with `PlantModelManager`

#### Vehicle Service (StandardVehicleService)
- **Purpose**: Vehicle state and operation management
- **Features**:
  - Vehicle registration and lifecycle
  - State updates (position, energy, load)
  - Transport order assignment
  - Integration with vehicle controllers

#### Transport Order Service (StandardTransportOrderService)
- **Purpose**: Transport order lifecycle management
- **Features**:
  - Order creation and validation
  - State transitions
  - Vehicle assignment
  - Order sequence management

#### Dispatcher Service (StandardDispatcherService)
- **Purpose**: Wrapper for the dispatcher strategy
- **Features**:
  - Order assignment coordination
  - Vehicle dispatching
  - Rerouting triggers

#### Router Service (StandardRouterService)
- **Purpose**: Route computation service
- **Features**:
  - Point-to-point routing
  - Cost calculation
  - Route optimization

### 5. Data Management (Working Set)

#### TCSObjectManager
- **Purpose**: Base class for managing TCS objects
- **Features**:
  - Object repository management
  - Event publishing
  - Object lifecycle tracking

#### PlantModelManager
- **Purpose**: Plant topology management
- **Features**:
  - Point, path, and location management
  - Block and resource management
  - Model validation and consistency

#### TransportOrderPoolManager
- **Purpose**: Transport order pool management
- **Features**:
  - Order lifecycle tracking
  - State management
  - Cleanup and maintenance

#### PeripheralJobPoolManager
- **Purpose**: Peripheral job management
- **Features**:
  - Job lifecycle tracking
  - Peripheral operation coordination

### 6. Kernel Extensions

#### Watchdog Extension
- **Purpose**: System health monitoring
- **Components**:
  - `BlockConsistencyCheck`: Validates block consistency
  - `StrandedVehicleCheck`: Detects stranded vehicles
  - `KernelHeartbeatLogger`: System heartbeat logging

#### Control Center Extensions
- **Purpose**: Vehicle attachment management
- **Features**:
  - Vehicle-to-adapter mapping
  - Attachment state tracking
  - Configuration management

### 7. Peripheral Management

#### Peripheral Controller System
- **DefaultPeripheralController**: Manages peripheral devices
- **PeripheralAttachmentManager**: Handles device attachments
- **PeripheralCommAdapterRegistry**: Registry for peripheral adapters

#### Peripheral Services
- **StandardPeripheralService**: Peripheral device management
- **StandardPeripheralJobService**: Job coordination
- **StandardPeripheralDispatcherService**: Job dispatching

### 8. Event System

#### ApplicationEventBus
- **Purpose**: Central event distribution
- **Features**:
  - Event publishing and subscription
  - Asynchronous event handling
  - Integration with all kernel components

#### Event Types
- **TCSObjectEvent**: Object lifecycle events
- **KernelStateTransitionEvent**: State change events
- **ProcessModelEvent**: Vehicle process model events

### 9. Persistence Layer

#### ModelPersister
- **Purpose**: Model data persistence
- **XMLFileModelPersister**: XML-based persistence
- **Features**:
  - Model loading and saving
  - Data validation
  - Migration support

### 10. Configuration and Startup

#### KernelApplicationConfiguration
- **Purpose**: Kernel configuration management
- **Features**:
  - System parameters
  - Logging configuration
  - Extension settings

#### RunKernel
- **Purpose**: Main entry point
- **Features**:
  - Module discovery and loading
  - Configuration binding
  - Kernel startup coordination

## Key Design Patterns

### 1. State Machine Pattern
- Kernel states are managed through a state machine
- Each state has specific responsibilities and capabilities
- State transitions are controlled and validated

### 2. Service Layer Pattern
- Services provide high-level operations
- Internal services handle implementation details
- Clear separation between API and implementation

### 3. Event-Driven Architecture
- Components communicate through events
- Loose coupling between components
- Asynchronous processing capabilities

### 4. Dependency Injection
- Guice-based dependency management
- Easy testing and modularity
- Runtime configuration and extension

### 5. Strategy Pattern
- Pluggable algorithms (Dispatcher, Router, Scheduler)
- Runtime strategy selection
- Easy customization and extension

## Extension Points

### 1. Custom Kernel Modules
```java
public class CustomKernelModule extends KernelInjectionModule {
    @Override
    protected void configure() {
        // Bind custom implementations
        bindRouter(CustomRouter.class);
        bindScheduler(CustomScheduler.class);
    }
}
```

### 2. Kernel Extensions
```java
public class CustomExtension implements KernelExtension {
    @Override
    public void initialize() {
        // Extension initialization
    }
    
    @Override
    public void terminate() {
        // Cleanup
    }
}
```

### 3. Vehicle Communication Adapters
```java
public class CustomVehicleAdapter implements VehicleCommAdapter {
    // Implement vehicle-specific communication
}
```

## Threading Model

### 1. Kernel Executor
- Centralized thread pool for kernel operations
- Configurable thread count and behavior
- Used by all kernel components

### 2. Global Synchronization
- `@GlobalSyncObject` for thread coordination
- Prevents race conditions
- Ensures data consistency

### 3. Asynchronous Processing
- Event handling is asynchronous
- Non-blocking operations where possible
- Proper resource cleanup

## Performance Considerations

### 1. Object Pooling
- Vehicle controller pools
- Peripheral controller pools
- Resource reuse and management

### 2. Event Optimization
- Efficient event filtering
- Minimal object creation
- Proper event cleanup

### 3. Memory Management
- Working set cleanup tasks
- Object lifecycle management
- Garbage collection optimization

## Testing Strategy

### 1. Unit Tests
- Individual component testing
- Mock dependencies
- Isolated functionality verification

### 2. Integration Tests
- Full kernel startup testing
- Service interaction testing
- End-to-end scenario testing

### 3. Performance Tests
- Load testing
- Memory usage monitoring
- Response time measurement

## Configuration

### 1. Kernel Properties
- `opentcs-kernel-defaults-baseline.properties`
- System-wide configuration
- Extension-specific settings

### 2. Logging Configuration
- `logging.config` for log4j setup
- Configurable log levels
- Performance monitoring

### 3. Runtime Configuration
- Gestalt configuration provider
- Hot-reload capabilities
- Environment-specific settings

## Troubleshooting

### 1. Common Issues
- Vehicle communication failures
- Resource allocation deadlocks
- State transition errors

### 2. Debugging Tools
- Comprehensive logging
- Event tracing
- State monitoring

### 3. Recovery Procedures
- Graceful error handling
- Automatic recovery mechanisms
- Manual intervention procedures

This kernel module serves as the foundation for all openTCS operations, providing a robust, extensible, and maintainable platform for transportation control systems.
