# Development Branches

## Branch Overview

SolarVille's development is organized across several specialized branches, each serving a specific purpose in the system's evolution.

## Core Branches

### v0.1 (Stable)

- **Purpose**: Main stable version of the simulation
- **Key Features**:
  - Basic simulation functionality
  - Simulated generation data
  - Energy trading system
  - Real-time plotting
- **Use Case**: Production/demo environment
- **Dependencies**: See `requirements.txt`
- [View Branch Documentation](Branch-v0.1)

### realTime

- **Purpose**: Hardware-integrated version
- **Key Features**:
  - Real hardware integration
  - Live generation data from solar panels
  - Real-time data plotting
  - Hardware monitoring systems
- **Hardware Requirements**:
  - Solar panels
  - Current monitors
  - LCD displays
- [View Branch Documentation](Branch-realTime)

## Specialized Implementations

### Class-Based Implementations

These branches implement the system using object-oriented programming principles:

#### consumerJack

- **Purpose**: Consumer node simulation (Class-based)
- **Key Features**:
  - OOP architecture
  - Consumer-specific functionality
  - LCD display integration
- **Hardware Requirements**:
  - LCD display only
- [View Branch Documentation](Branch-consumerJack)

#### prosumerJack

- **Purpose**: Prosumer node simulation (Class-based)
- **Key Features**:
  - OOP architecture
  - Complete hardware integration
  - Energy generation and consumption
  - Battery management
- **Hardware Requirements**:
  - Solar panel
  - Current monitors
  - Li-ion battery
  - Charge controller
  - LCD display
- [View Branch Documentation](Branch-prosumerJack)

### Procedural Implementations

These branches maintain the same functionality but use a procedural programming approach:

#### consumer

- **Purpose**: Consumer node simulation (Procedural)
- **Features**: Same as consumerJack without OOP
- **Hardware**: LCD display only
- [View Branch Documentation](Branch-consumer)

#### Prosumer

- **Purpose**: Prosumer node simulation (Procedural)
- **Features**: Same as prosumerJack without OOP
- **Hardware**: Full hardware setup
- [View Branch Documentation](Branch-Prosumer)

## Branch Selection Guide

### For Development

- **New Features**: Start from `v0.1`
- **Hardware Testing**: Use `realTime`
- **Consumer Development**:
  - OOP: Use `consumerJack`
  - Procedural: Use `consumer`
- **Prosumer Development**:
  - OOP: Use `prosumerJack`
  - Procedural: Use `Prosumer`

### For Deployment

- **Demo Environment**: Use `v0.1`
- **Hardware Integration**: Use `realTime`
- **Single Node Testing**:
  - Consumer: Use either `consumer` or `consumerJack`
  - Prosumer: Use either `Prosumer` or `prosumerJack`

## Branch Migration Guide

[Instructions for moving between branches based on needs]

## Future Branches

Planned branch additions:

- Weather simulation integration
- Enhanced trading algorithms
- Improved visualization features

## Related Pages

- [System Architecture](System-Architecture)
- [Hardware Setup](Hardware-Setup)
- [Software Implementation](Software-Implementation)
