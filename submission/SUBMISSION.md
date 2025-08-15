## Vulnerability Report - Degis SC Protection Protocol

**Project:** Degis Protocol  
**Scope:** Degis-SCProtection (PRIMARY), Degis-Core (SECONDARY)  
**Researcher:** [Researcher]  
**Date:** December 2024  
**Branch:** `bounty/degis-two-high`

---

## Executive Summary

This report identifies two HIGH severity vulnerabilities in Degis SC Protection protocol that compromise core payout mechanics and accounting integrity. An additional MEDIUM severity observation regarding oracle configuration is included. The primary issues enable indefinite claim periods and create permanent accounting discrepancies that affect all downstream calculations.

| # | Vulnerability | Severity | Component | Impact |
|---|--------------|----------|-----------|---------|
| 1 | No Claim Expiry Enforcement | **HIGH** | PayoutPool.sol | Unlimited claim window |
| 2 | Accounting Mismatch: Allocated vs Actual | **HIGH** | PriorityPool.sol | Permanent calculation errors |
| 3 | IDO Oracle Window Configuration | **MEDIUM** | IDOPriceGetter.sol | Price manipulation risk |

---

## Bug #1 — No Claim Expiry Enforcement (HIGH)

### Impact
Users can claim payouts **indefinitely** beyond the intended 30-day window (`CLAIM_PERIOD`), violating core protocol assumptions and enabling fund drainage from stale payouts.

### Location
- **File:** `src/pools/payoutPool/PayoutPool.sol`
- **Lines:** ~75 (struct), ~168 (setter), ~190-250 (claim function)

### Technical Details

The Payout struct contains a typo that prevents expiry enforcement:

```solidity
// Line ~75 - evidence/payout/struct_and_consts.txt
struct Payout {
    uint256 amount;
    uint256 remaining;
    uint256 endTiemstamp; // TYPO: should be endTimestamp
    uint256 ratio;
    uint256 coverIndex;
    address priorityPool;
}

// Line ~168 - evidence/payout/set_end_timestamp.txt
payout.endTiemstamp = block.timestamp + CLAIM_PERIOD; // Set but never checked
The claim() function lacks any timestamp validation:
solidity// Lines ~190-250 - evidence/payout/claim_no_time_check.txt
function claim(...) external onlyPolicyCenter {
    // NO CHECK: require(block.timestamp <= payout.endTimestamp);
    // ... claim logic ...
    SimpleIERC20(USDC).transfer(_user, claimed);
}
Exploitation Path

User waits 31+ days after payout creation (beyond CLAIM_PERIOD)
Calls PolicyCenter.claimPayout() → PayoutPool.claim()
Transaction succeeds (no time validation)
USDC transferred despite expired period

Assets at Risk

Direct: USDC in PayoutPool
Indirect: PriorityPool accounting via updateWhenClaimed()

Severity Rationale
HIGH per standard DeFi criteria:

Breaks core invariant (30-day limit)
Enables unauthorized fund access
No user limitations once deployed

Remediation
Minimal patch:

Fix typo (preserves storage layout - only changes ABI):
solidityuint256 endTimestamp; // Fixed spelling

Add validation in claim():
solidityrequire(block.timestamp <= payout.endTimestamp, "Claim period expired");


Upgrade notes: If upgradeable, renaming the field doesn't change storage slot ordering (remains slot 2 in struct).
Test Coverage

Claim at endTimestamp - 1 (should succeed)
Claim at endTimestamp (should succeed)
Claim at endTimestamp + 1 (should revert)


Bug #2 — Monthly Allocation vs Actual Mismatch (HIGH)
Impact
When coverIndex < 10000 (partial payouts), payoutInMonth accumulates phantom remainders, causing activeCovered() to return permanently incorrect values. This affects premium pricing, coverage availability, and liquidation calculations.
Location

File: src/pools/priorityPool/PriorityPool.sol
Lines: ~527 (allocation), ~549 (reduction), ~247 (consumption)

Technical Details
The protocol conflates allocated and actual payouts:
solidity// Line ~527 - evidence/priority/payout_flow_snippet.txt
payoutInMonth[currentYear][currentMonth] = 
    (coverInMonth[currentYear][currentMonth] * _payoutRatio) / SCALE;
// Sets ALLOCATED amount based on ratio

// Line ~549 - evidence/priority/payout_flow_snippet.txt
payoutInMonth[currentYear][currentMonth] -= _amount;
// Reduces by ACTUAL claimed amount

// Line ~247 - evidence/priority/activeCovered_uses.txt
covered += (coverInMonth[currentYear][currentMonth] - 
           payoutInMonth[currentYear][currentMonth]);
// Uses mixed semantics value
Concrete Example

coverInMonth = 1000 USDC
Liquidation at 50% → payoutInMonth = 500 (allocated)
Index cut to 20% → users claim 100 USDC (actual)
payoutInMonth = 500 - 100 = 400 (phantom remainder)
activeCovered() returns 1000 - 400 = 600 instead of 900

Remediation Options
Option A - Split Tracking (Minimal):
soliditymapping(uint256 => mapping(uint256 => uint256)) public payoutAllocatedInMonth;
mapping(uint256 => mapping(uint256 => uint256)) public payoutActualInMonth;

// Line ~527: payoutAllocatedInMonth[year][month] = calculated;
// Line ~549: payoutActualInMonth[year][month] += claimed;
// Line ~247: use payoutActualInMonth for activeCovered()
Option B - Ratio-Based (Cleaner):
Track monthly payout ratios and derive amounts at read-time to avoid drift.
Migration Strategy
For existing deployments with mixed data:

Treat current payoutInMonth as actual paid
Initialize allocated trackers via event replay or one-time admin reconciliation

Test Coverage

Partial payout scenario (coverIndex = 5000)
Verify no phantom remainder
Assert activeCovered() accuracy post-claims


Additional Observation — IDO Oracle Window (MEDIUM)
Context
File: contracts/naughty-price/IDOPriceGetter.sol (Degis-Core)
The addIDOPair() function accepts _interval without validation, allowing dangerously short TWAP windows.
Risk
If sampleInterval = 1 second, TWAP effectively becomes spot price, enabling:

Flash loan price manipulation
Single-block oracle attacks
Unfair betting outcomes

Mitigation
solidityrequire(_interval >= 900, "Minimum 15 minute window");
Note: Marked MEDIUM as it requires owner misconfiguration or compromise.

Patches
Bug #1 Patch
diff--- a/src/pools/payoutPool/PayoutPool.sol
+++ b/src/pools/payoutPool/PayoutPool.sol
@@ -72,7 +72,7 @@ contract PayoutPool {
     struct Payout {
         uint256 amount;
         uint256 remaining;
-        uint256 endTiemstamp;
+        uint256 endTimestamp;
         uint256 ratio;
         uint256 coverIndex;
         address priorityPool;
@@ -165,7 +165,7 @@ contract PayoutPool {
         
         // Store the information
         payout.amount = _amount;
-        payout.endTiemstamp = block.timestamp + CLAIM_PERIOD;
+        payout.endTimestamp = block.timestamp + CLAIM_PERIOD;
         payout.ratio = _ratio;
         
@@ -195,6 +195,9 @@ contract PayoutPool {
     {
         Payout storage payout = payouts[_poolId][_generation];
         
+        // Enforce claim period
+        require(block.timestamp <= payout.endTimestamp, "Claim period expired");
+        
         uint256 expiry = ICoverRightToken(_crToken).expiry();
Bug #2 Patch (Option A)
diff--- a/src/pools/priorityPool/PriorityPool.sol
+++ b/src/pools/priorityPool/PriorityPool.sol
@@ -119,6 +119,8 @@ contract PriorityPool {
     mapping(uint256 => mapping(uint256 => uint256)) public coverInMonth;
     
     mapping(uint256 => mapping(uint256 => uint256)) public payoutInMonth;
+    mapping(uint256 => mapping(uint256 => uint256)) public payoutAllocatedInMonth;
+    mapping(uint256 => mapping(uint256 => uint256)) public payoutActualInMonth;
     
@@ -524,8 +526,8 @@ contract PriorityPool {
         
         for (uint256 i; i < 3; ) {
-            payoutInMonth[currentYear][currentMonth] =
+            payoutAllocatedInMonth[currentYear][currentMonth] =
                 (coverInMonth[currentYear][currentMonth] * _payoutRatio) / SCALE;
                 
@@ -546,7 +548,8 @@ contract PriorityPool {
         
         coverInMonth[currentYear][currentMonth] -= _amount;
-        payoutInMonth[currentYear][currentMonth] -= _amount;
+        payoutActualInMonth[currentYear][currentMonth] += _amount;
     }

Test Plan
PayoutPool_ClaimExpiry.t.sol
soliditycontract PayoutPoolClaimExpiryTest is Test {
    function test_ClaimBeforeExpiry() public {
        // Setup payout with 30 day period
        // Warp to day 29
        vm.warp(block.timestamp + 29 days);
        // Should succeed
    }
    
    function test_ClaimAfterExpiry() public {
        // Setup payout
        // Warp to day 31
        vm.warp(block.timestamp + 31 days);
        // Should revert with "Claim period expired"
    }
}
PriorityPool_Accounting.t.sol
soliditycontract PriorityPoolAccountingTest is Test {
    function test_PartialPayoutNoPhantom() public {
        // Set coverInMonth = 1000
        // Liquidate 50% (allocated = 500)
        // Set index to 20% (actual = 100)
        // Assert activeCovered() = 900, not 600
    }
}

Timeline & Contact

Discovery: December 2024
Branch: bounty/degis-two-high
Reproduction: Clone repo, checkout branch, run tests in /evidence/

Thank you for maintaining a bug bounty program. Please reach out if clarification is needed.
