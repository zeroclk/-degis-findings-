# TESTS.md

## Foundry Test Skeletons

### Test Claim Expiry
```solidity
// test/PayoutPool.t.sol
pragma solidity ^0.8.13;

import "forge-std/Test.sol";

contract PayoutPoolTest is Test {
    PayoutPool pool;
    
    function setUp() public {
        // Deploy contracts
    }
    
    function test_ClaimWithinPeriod() public {
        // Create payout
        // vm.warp(29 days)
        // pool.claim() - should work
    }
    
    function test_RevertClaimExpired() public {
        // Create payout  
        // vm.warp(31 days)
        // vm.expectRevert("Claim period expired")
        // pool.claim()
    }
}
Test Accounting
solidity// test/PriorityPool.t.sol
contract PriorityPoolTest is Test {
    function test_NoPhantomRemainder() public {
        // Setup: cover = 1000
        // Liquidate: 50% = 500 allocated
        // Claims: 20% index = 100 actual
        // Check: activeCovered() == 900
        assertEq(pool.activeCovered(), 900);
    }
}
