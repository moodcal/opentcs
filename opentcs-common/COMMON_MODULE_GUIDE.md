# openTCS Common Module - Detailed Architecture Guide

## Overview

The `opentcs-common` module provides shared utilities, common interfaces, and foundational components used across all openTCS applications. It serves as the common foundation that other modules depend on, containing essential utilities, data structures, and cross-cutting concerns.

## Module Structure

```
opentcs-common/
├── src/
│   ├── main/java/org/opentcs/
│   │   ├── common/           # Common interfaces and base classes
│   │   └── util/             # Utility classes and helpers
│   │       ├── gui/          # GUI utilities and components
│   │       ├── logging/      # Logging utilities
│   │       └── persistence/  # Model persistence and serialization
│   └── resources/
│       ├── i18n/             # Internationalization resources
│       └── org/opentcs/util/ # Resource files and schemas
```

## Core Components

### 1. Common Interfaces and Base Classes

#### KernelClientApplication
- **Purpose**: Base interface for kernel client applications
- **Key Features**:
  - Online/offline state management
  - Auto-connect capabilities
  - Lifecycle management integration

```java
public interface KernelClientApplication extends Lifecycle {
    void online(boolean autoConnect);
    void offline();
    boolean isOnline();
}
```

#### PortalManager
- **Purpose**: Manages connections to remote kernel portals
- **Key Features**:
  - Connection state management (CONNECTING, CONNECTED, DISCONNECTING, DISCONNECTED)
  - Multiple connection modes (AUTO, MANUAL, RECONNECT)
  - Service portal access
  - Connection parameter management

```java
public interface PortalManager {
    boolean connect(ConnectionMode mode);
    void disconnect();
    boolean isConnected();
    KernelServicePortal getPortal();
}
```

#### ClientConnectionMode
- **Purpose**: Defines connection modes for client applications
- **Modes**:
  - `AUTO`: Automatic connection with predefined parameters
  - `MANUAL`: Manual connection with user dialog
  - `RECONNECT`: Reconnect to previous connection

### 2. Environment and System Information

#### Environment
- **Purpose**: Provides system-wide environment information
- **Key Features**:
  - Version information (baseline and customization)
  - Build date tracking
  - Customization details
  - System property management

```java
public final class Environment {
    public static String getBaselineVersion();
    public static String getBaselineBuildDate();
    public static String getCustomizationName();
    public static String getCustomizationVersion();
    public static void logSystemInfo();
}
```

#### TimeProvider
- **Purpose**: Centralized time management
- **Features**:
  - Current time access
  - Time-based operations
  - Consistent time handling across modules

### 3. Utility Classes

#### Colors
- **Purpose**: Color manipulation utilities
- **Key Features**:
  - Hexadecimal color encoding/decoding
  - RGB color space operations
  - Color format conversion

```java
public class Colors {
    public static String encodeToHexRGB(Color color);
    public static Color decodeFromHexRGB(String rgbHex);
}
```

#### UniqueStringGenerator
- **Purpose**: Generates unique strings with patterns
- **Key Features**:
  - Pattern-based name generation
  - Collision avoidance
  - Configurable prefixes and suffixes
  - Generic selector support

```java
public class UniqueStringGenerator<S> {
    public void registerNamePattern(S selector, String prefix, String suffixPattern);
    public String generateString(S selector);
    public void addString(String newString);
}
```

#### Comparators
- **Purpose**: Common comparison utilities
- **Features**:
  - Object comparison helpers
  - Sorting utilities
  - Equality checks

#### NumberParsers
- **Purpose**: Number parsing utilities
- **Features**:
  - Safe number parsing
  - Error handling
  - Type conversion helpers

#### MapValueExtractor
- **Purpose**: Map value extraction utilities
- **Features**:
  - Safe value extraction
  - Type conversion
  - Default value handling

### 4. GUI Utilities

#### Icons
- **Purpose**: Icon management for GUI applications
- **Key Features**:
  - Multi-resolution icon support
  - Icon loading and caching
  - Resource path management

```java
public final class Icons {
    public static List<Image> getOpenTCSIcons();
}
```

#### GUI Components
- **StringListCellRenderer**: Custom list cell renderer for strings
- **StringTableCellRenderer**: Custom table cell renderer for strings
- **BoundsPopupMenuListener**: Popup menu positioning utilities

#### Dialog Components
- **ConnectToServerDialog**: Server connection dialog
- **ConnectionParamSet**: Connection parameter management
- **CancelButton**: Standardized cancel button component

### 5. Logging Utilities

#### UncaughtExceptionLogger
- **Purpose**: Global exception handling
- **Key Features**:
  - Uncaught exception logging
  - Configurable exit behavior
  - Error reporting

```java
public class UncaughtExceptionLogger implements Thread.UncaughtExceptionHandler {
    public UncaughtExceptionLogger(boolean exitOnException);
    public void uncaughtException(Thread t, Throwable e);
}
```

#### SingleLineFormatter
- **Purpose**: Single-line log formatting
- **Features**:
  - Compact log output
  - Structured logging
  - Performance optimization

### 6. Persistence and Serialization

#### ModelParser
- **Purpose**: Plant model file parsing and writing
- **Key Features**:
  - Multi-version model support (v0.0.4, v0.0.5, v6.0.0)
  - XML-based serialization
  - UTF-8 encoding support
  - Version detection and migration

```java
public class ModelParser {
    public PlantModelCreationTO readModel(File file) throws IOException;
    public void writeModel(PlantModelCreationTO model, File file) throws IOException;
    public String peekModelVersion(File file) throws IOException;
}
```

#### Version-Specific Parsers
- **V004ModelParser**: Parser for model version 0.0.4
- **V005ModelParser**: Parser for model version 0.0.5
- **V6ModelParser**: Parser for model version 6.0.0 (current)

#### Transfer Objects (TOs)
- **PlantModelElementTO**: Base class for plant model elements
- **PointTO, PathTO, LocationTO**: Specific model element TOs
- **VehicleTO, BlockTO**: Vehicle and block TOs
- **PropertyTO**: Property management TOs

### 7. Threading and Concurrency

#### LoggingScheduledThreadPoolExecutor
- **Purpose**: Enhanced thread pool executor with logging
- **Features**:
  - Thread naming for debugging
  - Exception handling
  - Performance monitoring

#### SameThreadExecutorService
- **Purpose**: Synchronous executor for testing
- **Features**:
  - Immediate execution
  - Testing support
  - Deterministic behavior

### 8. Internationalization (i18n)

#### I18nCommon
- **Purpose**: Common internationalization utilities
- **Features**:
  - Resource bundle management
  - Locale handling
  - Message formatting

#### Resource Bundles
- **Bundle.properties**: Default English messages
- **Bundle_de.properties**: German translations
- **Extensible**: Easy addition of new languages

### 9. Peripheral Support

#### NullPeripheralCommAdapterDescription
- **Purpose**: Null object pattern for peripheral adapters
- **Features**:
  - Default implementation
  - Testing support
  - Fallback behavior

### 10. File System Utilities

#### FileSystems
- **Purpose**: File system operation utilities
- **Features**:
  - Safe file operations
  - Path handling
  - Cross-platform compatibility

## Design Patterns

### 1. Utility Class Pattern
- Static utility methods
- Private constructors to prevent instantiation
- Stateless operations

### 2. Null Object Pattern
- Default implementations for optional components
- Graceful degradation
- Testing support

### 3. Factory Pattern
- Object creation utilities
- Configurable instantiation
- Type-safe creation

### 4. Strategy Pattern
- Pluggable algorithms
- Runtime behavior selection
- Extensible functionality

### 5. Template Method Pattern
- Common operation structure
- Customizable steps
- Consistent behavior

## Key Features

### 1. Cross-Module Compatibility
- Shared interfaces and base classes
- Consistent API design
- Version compatibility

### 2. Resource Management
- Efficient resource loading
- Caching mechanisms
- Memory optimization

### 3. Error Handling
- Comprehensive exception handling
- Graceful degradation
- User-friendly error messages

### 4. Performance Optimization
- Efficient algorithms
- Minimal object creation
- Caching strategies

### 5. Extensibility
- Plugin architecture support
- Configurable behavior
- Easy customization

## Dependencies

### External Libraries
- **JAXB Runtime**: XML binding and serialization
- **SemVer4j**: Semantic versioning support
- **SLF4J**: Logging framework

### Internal Dependencies
- **opentcs-api-base**: Core API interfaces
- **opentcs-common**: Self-contained utilities

## Configuration

### 1. Build Configuration
- Version information injection
- Build date tracking
- Customization support

### 2. Resource Configuration
- Icon resource paths
- Schema file locations
- Internationalization resources

### 3. Runtime Configuration
- Environment properties
- System information
- Customization parameters

## Testing Strategy

### 1. Unit Tests
- Individual utility testing
- Edge case coverage
- Performance validation

### 2. Integration Tests
- Cross-component testing
- Resource loading validation
- Version compatibility testing

### 3. Approval Tests
- Model parsing validation
- Output format verification
- Regression testing

## Usage Examples

### 1. Environment Information
```java
// Get system information
String version = Environment.getBaselineVersion();
String buildDate = Environment.getBaselineBuildDate();
Environment.logSystemInfo();
```

### 2. Color Utilities
```java
// Color encoding/decoding
String hexColor = Colors.encodeToHexRGB(Color.RED);
Color color = Colors.decodeFromHexRGB("#FF0000");
```

### 3. Unique String Generation
```java
// Generate unique names
UniqueStringGenerator<String> generator = new UniqueStringGenerator<>();
generator.registerNamePattern("vehicle", "Vehicle", "%03d");
generator.addString("Vehicle001");
String uniqueName = generator.generateString("vehicle"); // "Vehicle002"
```

### 4. Model Parsing
```java
// Parse plant model
ModelParser parser = new ModelParser();
PlantModelCreationTO model = parser.readModel(new File("model.xml"));
parser.writeModel(model, new File("output.xml"));
```

### 5. Icon Management
```java
// Load application icons
List<Image> icons = Icons.getOpenTCSIcons();
```

## Extension Points

### 1. Custom Utilities
- Extend utility classes
- Add new functionality
- Maintain compatibility

### 2. Custom Parsers
- Implement new model versions
- Add custom serialization
- Maintain backward compatibility

### 3. Custom GUI Components
- Extend existing components
- Add new renderers
- Maintain look and feel

### 4. Custom Logging
- Implement custom formatters
- Add new handlers
- Maintain performance

## Performance Considerations

### 1. Resource Loading
- Lazy loading where appropriate
- Efficient caching strategies
- Memory usage optimization

### 2. String Operations
- StringBuilder usage for concatenation
- Efficient pattern matching
- Minimal object creation

### 3. File Operations
- Buffered I/O operations
- Efficient parsing algorithms
- Memory-mapped files where appropriate

## Troubleshooting

### 1. Common Issues
- Resource loading failures
- Version compatibility problems
- Memory leaks in utilities

### 2. Debugging Tools
- Comprehensive logging
- Performance monitoring
- Memory profiling

### 3. Best Practices
- Proper resource cleanup
- Exception handling
- Performance optimization

This common module serves as the foundation for all openTCS applications, providing essential utilities, common interfaces, and cross-cutting concerns that ensure consistency and maintainability across the entire system.
