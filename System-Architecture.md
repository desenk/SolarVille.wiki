# System Architecture

## Overview

SolarVille's architecture comprises multiple interconnected Raspberry Pi nodes that simulate a smart grid environment, with both consumer and prosumer nodes interacting through a peer-to-peer network.

## System Components

### Hardware Layer

```mermaid
graph TD
    A[Prosumer Node] -->|Solar Generation| B[Local Energy Management]
    C[Consumer Node] -->|Energy Demand| B
    B -->|Trading| D[P2P Network]
    E[Battery Storage] -->|Charge/Discharge| B
    F[LCD Display] -->|User Interface| B
```

#### Prosumer Nodes

- Raspberry Pi 4
- Solar Panel Components:
  - Mini solar panels
  - Current monitor
- Storage Components:
  - Li-ion battery
  - Charge controller
  - Current monitor
- LCD Display
- Network Interface

#### Consumer Nodes

- Raspberry Pi 4
- LCD Display
- Network Interface

### Software Layer

#### Core Components

```mermaid
graph TD
    A[Main Controller] --> B[Data Analysis]
    A --> C[Battery Control]
    A --> D[Trading System]
    A --> E[LCD Interface]
    B --> F[Data Visualisation]
    C --> G[Battery Management]
    D --> H[P2P Trading]
    A --> I[Server Communication]
```

#### Key Modules

- **Main Controller**: Orchestrates system components
- **Data Analysis**: Processes consumption and generation data
- **Battery Control**: Manages energy storage
- **Trading System**: Handles P2P energy exchange
- **Network Communication**: Manages inter-node communication

## Communication Protocol

### Network Architecture

- Flask-based server on each node
- API endpoints
- Real-time data synchronisation
- Peer-to-peer trading communication

### Data Flow

1. Energy Data Collection
   - Consumer demand readings
   - Solar generation measurements
   - Battery state monitoring
2. Local Processing
   - Data analysis
   - Trade calculations
   - Balance updates
3. Network Communication
   - Peer data exchange
   - Trade execution
   - State synchronization

## Implementation Versions

### Stable Simulation (v0.1)

- Uses simulated generation data
- Full trading system implementation
- Visualization capabilities
- [Detailed Documentation](Branch-v0.1)

### Hardware Integration (realTime)

- Real hardware sensor readings
- Live data processing
- Physical component interaction
- [Detailed Documentation](Branch-realTime)

### Object-Oriented Implementation

- Class-based architecture
- Specialized node types:
  - [consumerJack Documentation](Branch-consumerJack)
  - [prosumerJack Documentation](Branch-prosumerJack)

### Procedural Implementation

- Traditional procedural approach
- Functionally equivalent to OOP version
- [Consumer Documentation](Branch-consumer)
- [Prosumer Documentation](Branch-Prosumer)

## Performance Considerations

### Data Processing

- Chunk-based data loading
- Real-time visualization optimization
- Memory management strategies

### Network Communication

- Retry mechanisms
- Error handling
- Connection management

### Hardware Integration

- Sensor reading optimization
- Battery management efficiency
- Display update management

## Security Considerations

- Network communication security
- Data validation
- Access control
- Error handling

## Future Enhancements

- Weather simulation integration
- Enhanced trading algorithms
- Advanced visualization features
- Improved hardware integration

## Related Documentation

- [Hardware Setup](Setup-Hardware)
- [Software Setup](Setup-Software)
- [Development Branches](Development-Branches)
- [User Guide](Guide-User)
