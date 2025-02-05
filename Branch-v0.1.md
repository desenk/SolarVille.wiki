# Branch v0.1 Documentation

## Overview

The v0.1 branch represents the stable version of SolarVille's simulation system. This implementation uses simulated generation data to demonstrate the core functionality of the smart grid system.

## Architecture

### Core Components

```mermaid
graph TD
    A[Main Controller] --> B[Data Analysis]
    A --> C[Battery Control]
    A --> D[Trading System]
    A --> E[LCD Interface]
    B --> F[Data Visualization]
    C --> G[Battery State Management]
    D --> H[Peer-to-Peer Trading]
    A --> I[Server Communication]
```

### Key Files

- `main.py`: Primary simulation controller
- `dataAnalysis.py`: Data processing and visualisation
- `batteryControl.py`: Battery state management
- `trading.py`: Energy trading logic
- `server.py`: Network communication
- `config.py`: System configuration
- `dataLogger.py`: Data logging functionality
- `lcdControlTest.py`: LCD display interface

## Installation

### Prerequisites

```bash
# For standard installation (Mac/Linux)
pip install -r requirements.txt

# For Raspberry Pi
pip install -r requirements-pi.txt
```

### Configuration

1. Connect all of the Raspberry Pi's to the same network
2. Set up network configuration in `config.py` by setting the `PI_X_IP` variables to each Pi's IP address. E.g. `PI_1_IP = 10.123.45.67`
3. Adjust simulation parameters as needed E.g. adjust `SOLAR_SCALE_FACTOR` as appropriate to your lighting conditions

## Core Features

### 1. Data Analysis System

- Loads and preprocesses energy consumption data
- Implements real-time data visualisation
- Supports multiple timescales (daily, weekly, monthly, yearly)
- Handles data chunking for large datasets

```python
# Example code
df = load_data(file_path, household, start_date, timescale)
df = simulate_generation(df, mean=0.5, std=0.2)
```

### 2. Battery Management

- Simulates battery charging/discharging
- Maintains state of charge
- Implements safety thresholds
- Supports both real and mock hardware interfaces

### 3. Trading System

- Implements peer-to-peer energy trading
- Dynamic pricing based on supply/demand
- Real-time balance updates
- Currency management

### 4. Network Communication

- Flask-based server implementation
- Peer synchronisation
- Real-time data updates
- Error handling and recovery

The technical page can be found here: [v0.1 Technical Specification](v0.1-Technical-Specification)

## Usage

### Starting the Simulation

```bash
python main.py --file_path <path_to_csv> --household <household_id> \
               --start_date <start_date> --timescale <timescale>
```

### Command Line Arguments

- `file_path`: Path to energy data CSV
- `household`: Household identifier
- `start_date`: Simulation start date (YYYY-MM-DD)
- `timescale`: 'd' (day), 'w' (week), 'm' (month), 'y' (year)
- `separate`: Optional flag for separate plot display

## Data Flow

### 1. Initialisation

1. Load configuration
2. Initialise network connections
3. Load historical data
4. Set up visualisation

### 2. Simulation Loop

1. Process current timestamp
2. Update battery state
3. Calculate energy balance
4. Execute trades
5. Update displays
6. Log data

### 3. Trading Process

1. Calculate energy balance
2. Identify trading opportunities
3. Execute transactions
4. Update balances
5. Log transactions

## Error Handling

- Network communication retries
- Data validation
- Hardware interface fallbacks
- Logging and monitoring

## Testing

- Mock hardware interfaces available
- Test data provided
- Network simulation capabilities

## Known Limitations

1. Simulated generation only
2. Fixed battery parameters
3. Basic pricing model

## Future Improvements

1. Weather simulation integration
2. Enhanced trading algorithms
3. Advanced visualisation features
4. Battery State of Charge integration

## Related Pages

- [Hardware Setup](Setup-Hardware)
- [Software Implementation](Software-Implementation)
- [API Documentation](API-Documentation)
- [Development Branches](Development-Branches)
