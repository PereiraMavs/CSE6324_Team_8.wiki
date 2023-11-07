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

## Array to Mapping

Using a map instead of an array in a smart contract can help save gas in certain situations. Primarily because:
* Maps allow efficient random access, while arrays become costlier with size.
* Maps have lower gas cost for storage operations.
* Maps reduce the need for loops, which consume gas.
* Maps are more space-efficient when not all keys have values.
* Maps can help delay reaching the storage limit.

Even though maps are often more gas-efficient than arrays, but the choice depends on your specific use case and data access patterns in the contract.
 
### Configuration
* check: `Array-to-mapping`
* severity: `Optimization`
* confidence: `Medium`

### Exploit Scenario
```
contract ArrayUsageExample {
    uint[] public dynamicArray;
    uint[5] public fixedArray;
    mapping(address => uint) public map;

    constructor() {
        dynamicArray.push(1);
        dynamicArray.push(2);
        dynamicArray.push(3);

        fixedArray[0] = 10;
        fixedArray[1] = 20;
        fixedArray[2] = 30;

        map[msg.sender] = 100;
    }

    function addValueToDynamicArray(uint _value) public {
        dynamicArray.push(_value);
    }

    function getValueFromDynamicArray(uint _index) public view returns (uint) {
        require(_index < dynamicArray.length, "Index out of bounds");
        return dynamicArray[_index];
    }
}
```
In the above smart contract, the we can use maps instead of the 2 arrays created to save gas.

### Recommendation
use solidity version 0.8.18 with slither
