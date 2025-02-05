# v0.1 Technical Specification

## Code Structure

### Module Overview

#### 1. Main Controller (`main.py`)

The central orchestration module that coordinates all simulation components.

Key Functions:

```python
def start_simulation_local():
    # Primary simulation loop
    # Coordinates data processing, trading, and visualization

def synchronize_start():
    # Handles simulation synchronization between nodes

def process_trading_and_lcd(df, timestamp, current_data, battery_charge):
    # Processes trading operations and updates display
```

#### 2. Data Analysis (`dataAnalysis.py`)

Handles data loading, processing, and visualization.

Key Functions:

```python
def load_data(file_path, household, start_date, timescale, chunk_size=10000):
    # Loads and preprocesses energy consumption data

def simulate_generation(df, mean=0.5, std=0.2):
    # Generates simulated solar production data

def update_plot_same(df, start_date, end_date, interval, queue, ready_event):
    # Real-time plot updates on same axis
```

#### 3. Battery Control (`batteryControl.py`)

Manages battery state and charging operations.

Key Functions:

```python
def update_battery_charge(generation, demand):
    # Updates battery charge based on energy balance

def read_battery_charge():
    # Reads current battery charge state
```

#### 4. Trading System (`trading.py`)

Implements energy trading logic and pricing.

Key Functions:

```python
def execute_trades(df, timestamp):
    # Executes trading operations between nodes

def calculate_price(supply, demand):
    # Calculates energy price based on supply and demand
```

## Data Structures

### 1. Energy Data DataFrame

Core structure containing energy-related data:

- Timestamp index
- Energy demand
- Generated energy
- Battery state
- Balance
- Currency

### 2. Configuration

Network and system configuration stored in `config.py`:

```python
PI_1_IP = '10.126.46.162'
PI_2_IP = '10.126.50.50'
```

### 3. Server State

Maintained in `server.py`:

- Peer connections
- Energy data
- Simulation state
- Trading history

## Communication Protocol

### 1. API Endpoints

#### Status Updates

```python
@app.route('/update_peer_data', methods=['POST'])
def update_peer_data():
    # Updates peer energy data
```

#### Synchronisation

```python
@app.route('/sync_start', methods=['POST'])
def sync_start():
    # Synchronises simulation start
```

#### Data Retrieval

```python
@app.route('/get_peer_data', methods=['GET'])
def get_peer_data():
    # Retrieves peer energy data
```

### 2. Data Flow

1. Initial synchronisation
2. Regular state updates
3. Trading operations
4. Display updates

## Performance Considerations

### 1. Data Processing

- Chunk-based data loading
- Efficient DataFrame operations
- Memory management

### 2. Network Communication

- Retry mechanisms
- Error handling
- Timeout management

### 3. Visualisation

- Real-time updates
- Memory-efficient plotting
- Display synchronisation

## Testing Guidelines

### 1. Mock Interfaces

```python
# Mock battery control
def update_battery_charge(power_generated, power_demand):
    battery_charge = min(1.0, max(0.0, (power_generated - power_demand) / 100.0))
    return battery_charge
```

### 2. Test Data

- Sample household data
- Simulated generation patterns
- Network communication tests

## Dependencies

Key libraries and their purposes:

- `pandas`: Data processing
- `matplotlib`: Visualisation
- `flask`: Server implementation
- `requests`: Network communication
- `numpy`: Numerical operations

## Configuration Parameters

### 1. Simulation Parameters

```python
scaling_factor = 100  # Generation scaling
max_battery_charge = 1.0
min_battery_charge = 0.0
```

### 2. Network Parameters

```python
max_retries = 3
timeout = 5  # seconds
```

### 3. Visualisation Parameters

```python
update_interval = 1  # second
plot_queue_size = 1000
```

## Error Codes and Handling

- Network errors: 400-599
- Data validation errors
- Hardware interface errors
- Trading operation errors

## Logging System

- Runtime logs
- Error tracking
- Performance metrics
- Trading history

## Security Considerations

- Network communication
- Data validation
- Access control
- Error handling

## Related Documentation

- [API Documentation](API-Documentation)
- [Development Guide](Development-Guide)
- [Testing Guide](Testing-Guide)
