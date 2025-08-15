# PATCHES.md

## Patch Rationale & Implementation

### Bug #1: Claim Expiry
**Rationale:** Minimal change preserving storage layout while adding critical validation.

```diff
--- a/src/pools/payoutPool/PayoutPool.sol
+++ b/src/pools/payoutPool/PayoutPool.sol
@@ -72,7 +72,7 @@
-        uint256 endTiemstamp; // Typo
+        uint256 endTimestamp; // Fixed
        
@@ -195,6 +195,7 @@
     function claim(...) external {
+        require(block.timestamp <= payout.endTimestamp, "Expired");
Bug #2: Accounting Split
Rationale: Separates allocated vs actual to prevent phantom accumulation.
diff+    mapping(uint256 => mapping(uint256 => uint256)) public payoutActualInMonth;
     
-            payoutInMonth[year][month] -= _amount;
+            payoutActualInMonth[year][month] += _amount;

