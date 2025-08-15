== PayoutPool: Typo & tak ada expiry check ==

Struct & konstanta:
 *         Every time there is a report passed, some assets will be moved to this pool
 *         It is stored as a Payout struct
 *         - amount       Total amount of this payout
 *         - remaining    Remaining amount
 *         - endTimestamp After this timestamp, no more claims
 *         - ratio        Max ratio of a user's crToken
 */
contract PayoutPool is Initializable {
    // ---------------------------------------------------------------------------------------- //
    // ************************************* Constants **************************************** //
    // ---------------------------------------------------------------------------------------- //

    uint256 public constant SCALE = 1e12;

    uint256 public constant CLAIM_PERIOD = 30 days;

    address public constant USDC = 0x23d0cddC1Ea9Fcc5CA9ec6b5fC77E304bCe8d4c3;

    // ---------------------------------------------------------------------------------------- //
    // ************************************* Variables **************************************** //
    // ---------------------------------------------------------------------------------------- //

    // Cover Right Token Factory
    address public crFactory;

    // Policy Center
    address public policyCenter;

    // Priority Pool Factory
    address public priorityPoolFactory;

    // About "ratio" and "coverIndex"
    // E.g. You have 1000 available crTokens
    //      There is a payout with ratio 1e11 and coverIndex 1000
    //      That means:
    //        - 10% of your crTokens can be used for claim (100 crTokens)
    //        - 1 crToken can be used to claim 0.1 USDC (get 10 USDC back)
    struct Payout {
        uint256 amount; // Total amount of this payment
        uint256 remaining; // Remaining amount
        uint256 endTiemstamp; // Claim period end timestamp
        uint256 ratio; // Ratio of your crTokens that can be claimed (SCALE = 1e12 = 100%)
        uint256 coverIndex;  // Index of the cover (ratio of the crTokens to USDC) (10000 = 100%)
        address priorityPool; // Which priority pool this payout belongs to
    }
    // Pool id => Generation => Payout
    // One pool & one generation has only one payout
    mapping(uint256 => mapping(uint256 => Payout)) public payouts;

    // ---------------------------------------------------------------------------------------- //
    // *************************************** Events ***************************************** //
    // ---------------------------------------------------------------------------------------- //

    event NewPayout(
        uint256 indexed _poolId,
        uint256 _generation,

Setter expiry (line ~168):
        uint256 _ratio,
        uint256 _coverIndex,
        address _poolAddress
    ) external onlyPriorityPool(_poolId) {
        Payout storage payout = payouts[_poolId][_generation];

        // Store the information
        payout.amount = _amount;
        payout.endTiemstamp = block.timestamp + CLAIM_PERIOD;
        payout.ratio = _ratio;
        payout.coverIndex = _coverIndex;
        payout.priorityPool = _poolAddress;

        emit NewPayout(_poolId, _generation, _amount, _ratio);
    }


claim() tanpa cek waktu:
     *
     * @return claimed               The actual amount transferred to the user
     * @return newGenerationCRAmount New generation crToken minted to the user
     */
    function claim(
        address _user,
        address _crToken,
        uint256 _poolId,
        uint256 _generation
    )
        external
        onlyPolicyCenter
        returns (uint256 claimed, uint256 newGenerationCRAmount)
    {
        Payout storage payout = payouts[_poolId][_generation];

        uint256 expiry = ICoverRightToken(_crToken).expiry();

        // Check the crToken address and generation matched
        bytes32 salt = keccak256(
            abi.encodePacked(_poolId, expiry, _generation)
        );
        if (ICoverRightTokenFactory(crFactory).saltToAddress(salt) != _crToken)
            revert PayoutPool__WrongCRToken();

        // Get claimable amount of crToken
        uint256 claimableBalance = ICoverRightToken(_crToken).getClaimableOf(
            _user
        );
        // Only part of the crToken can be used for claim
        uint256 claimable = (claimableBalance * payout.ratio) / SCALE;

        if (claimable == 0) revert PayoutPool__NoPayout();

        // Actual amount given to the user
        claimed = (claimable * payout.coverIndex) / 10000;

        // Reduce the active cover amount in priority pool
        (, address poolAddress, , , ) = IPriorityPoolFactory(
            priorityPoolFactory
        ).pools(_poolId);
        IPriorityPool(poolAddress).updateWhenClaimed(expiry, claimed);

        // Burn current crToken
        ICoverRightToken(_crToken).burn(
            _poolId,
            _user,
            // burns the users' crToken balance, not the payout amount,
            // since rest of the payout will be minted as a new generation token
            claimableBalance
        );

        SimpleIERC20(USDC).transfer(_user, claimed);

        // Amount of new generation cr token to be minted
        newGenerationCRAmount = claimableBalance - claimable;
    }
}
