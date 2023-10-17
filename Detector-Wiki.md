## Fusible loops

### Configuration
* check: `fusible-loops`
* severity: `Optimization`
* confidence: `High`

### Exploit Scenario

```
contract Loop {
    function loop() public {
        uint n = 10;
        for (uint i = 0; i < n; i++) {
            if (i == 3) {
                continue;
            }
            if (i == 5) {
                break;
            }
        }
        for (uint i = 0; i < n; i++) {
            if (i == 3) {
                continue;
            }
            if (i == 5) {
                break;
            }
        }
    }
}
```

These two loops can be merged into one and gas cost for multiple `JUMP` statement will be saved

### Recommendation
use solidity version 0.8.18 with slither
