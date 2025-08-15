== PriorityPool: Allocation vs Actual mismatch ==

Bagian set & reduce payoutInMonth:
    function liquidatePool(uint256 _amount) external onlyExecutor {
        uint256 payout = _amount > activeCovered() ? activeCovered() : _amount;

        uint256 payoutRatio = _retrievePayout(payout);

        _updateCurrentLPWeight();

        _updateCoveredWhenLiquidated(payoutRatio);

        // Generation ++
        // Deploy the new generation lp token
        // Those who stake liquidity into this priority pool will be given the new lp token
        _deployNewGenerationLP(weightedFarmingPool);

        // Update other pools' cover indexes
        IProtectionPool(protectionPool).updateIndexCut();

        emit Liquidation(_amount, generation);
    }

    function _updateCoveredWhenLiquidated(uint256 _payoutRatio) internal {
        (uint256 currentYear, uint256 currentMonth, ) = block
            .timestamp
            .timestampToDate();

        // Only count the latest 3 months
        for (uint256 i; i < 3; ) {
            payoutInMonth[currentYear][currentMonth] =
                (coverInMonth[currentYear][currentMonth] * _payoutRatio) /
                SCALE;

            unchecked {
                if (++currentMonth > 12) {
                    ++currentYear;
                    currentMonth = 1;
                }

                ++i;
            }
        }
    }

    function updateWhenClaimed(uint256 _expiry, uint256 _amount) external {
        require(msg.sender == payoutPool, "Only payout pool");

        (uint256 currentYear, uint256 currentMonth, ) = _expiry
            .timestampToDate();

        coverInMonth[currentYear][currentMonth] -= _amount;
        payoutInMonth[currentYear][currentMonth] -= _amount;
    }

    // ---------------------------------------------------------------------------------------- //
    // *********************************** Internal Functions ********************************* //
    // ---------------------------------------------------------------------------------------- //

    /**
     * @notice Check & update dynamic status of this pool
     *         Record this pool as "already dynamic" in factory
     *
     *         Every time there is a new interaction, will do this check

Pemakaian (activeCovered):
        price = (dynamicRatio * _amount * length) / (SECONDS_PER_YEAR * 10000);
    }

    /**
     * @notice Get current active cover amount
     *         Active cover amount = sum of the nearest 3 months' covers
     *
     * @return covered Total active cover amount
     */
    function activeCovered() public view returns (uint256 covered) {
        (uint256 currentYear, uint256 currentMonth, ) = block
            .timestamp
            .timestampToDate();

        // Only count the latest 3 months
        for (uint256 i; i < 3; ) {
            covered += (coverInMonth[currentYear][currentMonth] -
                payoutInMonth[currentYear][currentMonth]);

            unchecked {
                if (++currentMonth > 12) {
                    ++currentYear;
                    currentMonth = 1;
                }

                ++i;
