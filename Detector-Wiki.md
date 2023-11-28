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

In Solidity, mapping is more cost-effective than arrays, marking a departure from typical storage mechanisms. The Ethereum Virtual Machine(EVM) operated by storing arrays as separate allocations rather than consecutively in memory. While arrays can be compacted, mappings cannot be. Consequently when dealing with compactable elements like uint8, employing an array is the more economical choice.
 
Map would be a better choice, primarily because:
* Maps allow efficient random access, while arrays become costlier with size.
* Maps have lower gas cost for storage operations.
* Maps reduce the need for loops, which consume gas.
* Maps are more space-efficient when not all keys have values.
* Maps can help delay reaching the storage limit.

However, with mappings, we cannot determine their length or iterate thorough all their elements, so your choice between an array and a mapping may be influenced by your specific use case and gas requirements. 
 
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
In the above smart contract, we can use maps instead of the 2 arrays created to save gas.

### Recommendation
use solidity version 0.8.18 with slither

## Redundant SSTORE operation

This pattern indicates a storage that is never used (e.g., SLOAD) after definition (i.e., SSTORE). Redundant SSTORE operations waste disk space and much money as the gas cost of SSTORE is high.

### Configuration
* check: `redundant-store`
* severity: `Optimization`
* confidence: `Medium`

### Exploit Scenario

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.18;

contract RedundantExample {
    uint baseprice;
    uint check;
    uint another = 0;
    function setBasePrice(uint new_baseprice) public {
        baseprice = new_baseprice;
        for(uint i = 0; i < new_baseprice; i++) {
            check = new_baseprice + i;
        }

        if (new_baseprice > 10) {
            baseprice = baseprice + 1;
        }
    }
}
```

variable 'another' and 'check' has storage operation but they were not used in any of the flows, causing redundant SSTORE operation.

# Gas Estimate from Opcodes

* solidity codes turned into opcodes using solc compiler
  `solc --opcodes filename`
* Opcode minimum gas values collected from [evm.codes](https://www.evm.codes/)
* Compared against collected value to get a rough estimate
