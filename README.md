# SentraX Anti-Cheat Integration Guide

![SentraX Logo](SentraX.png)

**Developer:** mero | **Telegram:** @QP4RM

---

## Installation Steps

### 1. Download SentraX Package

Download all SentraX files to your game directory:

```
YourGame/
├── SentraX/
│   ├── cor/      (Core engine files)
│   ├── det/      (Detection modules)
│   ├── hwid/     (Hardware ID protection)
│   ├── ban/      (Ban system)
│   ├── ai/       (AI detection)
│   ├── sec/      (Security)
│   └── run.py    (Main launcher)
```

### 2. Integration with Your Game

#### For C++ Games:

```cpp
#include "SentraX/cor/eng.cpp"
#include "SentraX/det/aim.cpp"
#include "SentraX/det/wall.cpp"
#include "SentraX/det/esp.cpp"
#include "SentraX/hwid/ban.cpp"

int main() {
    SentraX::AntiCheatEngine engine;
    engine.initialize();
    
    while (gameRunning) {
        engine.scan_all_systems();
        
        if (engine.is_player_cheating()) {
            engine.ban_player();
        }
        
        your_game_loop();
    }
    
    engine.shutdown();
    return 0;
}
```

#### For C# Games (Unity/Unreal):

```csharp
using SentraX;

public class GameManager : MonoBehaviour
{
    private AntiCheatEngine sentrax;
    
    void Start()
    {
        sentrax = new AntiCheatEngine();
        sentrax.Initialize();
    }
    
    void Update()
    {
        sentrax.ScanAllSystems();
        
        if (sentrax.IsPlayerCheating())
        {
            sentrax.BanPlayer();
            Application.Quit();
        }
    }
    
    void OnDestroy()
    {
        sentrax.Shutdown();
    }
}
```

### 3. Server-Side Integration

#### Setting Up Server Protection:

```python
# server.py
import sys
sys.path.append('./SentraX')

from cor.eng import AntiCheatEngine
from hwid.ban import HardwareBanSystem

engine = AntiCheatEngine()
ban_system = HardwareBanSystem()

def on_player_connect(player_id, hwid):
    if ban_system.is_hardware_banned(hwid):
        return "BANNED"
    
    engine.register_player(player_id, hwid)
    return "ALLOWED"

def on_player_action(player_id, action_data):
    result = engine.analyze_action(player_id, action_data)
    
    if result.is_suspicious:
        ban_system.ban_player(player_id, result.reason)
        return "PLAYER_BANNED"
    
    return "OK"
```

### 4. Configuration File

Create `sentrax_config.ini`:

```ini
[AntiCheat]
EnableFlyDetection=true
EnableAimbotDetection=true
EnableWallhackDetection=true
EnableSpeedDetection=true
EnableESPDetection=true
EnableHWIDProtection=true

[BanSettings]
MinimumBanDuration=180
EnableHardwareBan=true
EnableIPBan=true
AutoBanOnDetection=true

[Detection]
AimbotSensitivity=95
WallhackSensitivity=90
ESPSensitivity=92
SpeedHackThreshold=150

[AI]
EnableAIDetection=true
NeuralNetworkModel=models/detector.h5
ConfidenceThreshold=0.85
```

### 5. Database Setup

#### PostgreSQL Schema:

```sql
CREATE TABLE banned_players (
    player_id VARCHAR(255) PRIMARY KEY,
    hwid VARCHAR(512) NOT NULL,
    ban_reason TEXT NOT NULL,
    ban_timestamp BIGINT NOT NULL,
    ban_duration BIGINT NOT NULL,
    is_permanent BOOLEAN DEFAULT FALSE
);

CREATE TABLE detection_logs (
    log_id SERIAL PRIMARY KEY,
    player_id VARCHAR(255) NOT NULL,
    detection_type VARCHAR(100) NOT NULL,
    confidence_score FLOAT NOT NULL,
    timestamp BIGINT NOT NULL,
    evidence TEXT
);

CREATE INDEX idx_hwid ON banned_players(hwid);
CREATE INDEX idx_player ON detection_logs(player_id);
```

### 6. API Integration

#### REST API Endpoints:

```
POST /api/sentrax/check_player
{
    "player_id": "user123",
    "hwid": "ABC123...",
    "ip_address": "192.168.1.1"
}

Response:
{
    "allowed": true/false,
    "reason": "BAN_REASON",
    "ban_duration": 180
}

POST /api/sentrax/report_detection
{
    "player_id": "user123",
    "detection_type": "AIMBOT",
    "confidence": 0.95,
    "evidence": {...}
}

Response:
{
    "action_taken": "BANNED",
    "ban_id": "ban_12345"
}
```

### 7. Game Launch Integration

Add SentraX to your game launcher:

```bash
#!/bin/bash
# game_launcher.sh

# Start SentraX protection
python SentraX/run.py &
SENTRAX_PID=$!

# Wait for SentraX to initialize
sleep 2

# Launch your game
./YourGame.exe

# Cleanup
kill $SENTRAX_PID
```

### 8. Client-Side Protection

#### Protecting Game Memory:

```cpp
#include "SentraX/sec/cry.cpp"
#include "SentraX/prc/blk.cpp"

void protect_game_memory() {
    SentraX::ProcessBlocker blocker;
    blocker.scan_and_kill_processes();
    
    SentraX::CryptoSystem crypto;
    crypto.encrypt_critical_memory();
}
```

### 9. Real-Time Monitoring

#### Dashboard Integration:

```javascript
// admin_dashboard.js
const sentraxAPI = 'http://your-server.com/api/sentrax';

async function getActiveDetections() {
    const response = await fetch(`${sentraxAPI}/active_detections`);
    const detections = await response.json();
    
    detections.forEach(detection => {
        console.log(`Player ${detection.player_id}: ${detection.type}`);
    });
}

setInterval(getActiveDetections, 5000);
```

### 10. Testing Your Integration

```bash
# Run SentraX tests
cd SentraX
python run.py --test

# Check all systems
python run.py --check-all

# Verify integration
python run.py --verify
```

### 11. Production Deployment

```bash
# Build production version
python setup.py build

# Deploy to game servers
./deploy_sentrax.sh --production

# Enable monitoring
./monitor_sentrax.sh --enable
```

---

## Advanced Features

### Hardware ID Collection

```cpp
std::vector<HardwareComponent> collect_hwid() {
    std::vector<HardwareComponent> components;
    
    // CPU
    components.push_back(get_cpu_info());
    
    // GPU
    components.push_back(get_gpu_info());
    
    // Disk
    components.push_back(get_disk_info());
    
    // Network
    components.push_back(get_network_info());
    
    return components;
}
```

### Custom Ban Messages

Edit `ban/rsn.txt` to customize ban messages (30MB of predefined messages included).

### AI Model Training

```python
# Train custom detection model
from ai.nn import NeuralDetector

detector = NeuralDetector()
detector.train(training_data)
detector.save_model('custom_model.h5')
```

---

## Troubleshooting

### Issue: False Positives

**Solution:** Adjust sensitivity in config file:
```ini
AimbotSensitivity=90  # Lower = less sensitive
```

### Issue: Performance Impact

**Solution:** Enable performance mode:
```ini
PerformanceMode=true
ScanInterval=1000  # milliseconds
```

### Issue: Integration Errors

**Solution:** Check logs:
```bash
tail -f SentraX/logs/error.log
```

---

## Support

**Developer:** mero  
**Telegram:** @QP4RM  
**Version:** 7.9.4

For technical support and custom integration assistance, contact via Telegram.

---

## License

Proprietary software by mero. Unauthorized distribution prohibited.
