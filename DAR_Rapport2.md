# Security Audit Report for `reserve.ts` Contract

## Introduction

This report provides a comprehensive security audit of the `reserve.ts` contract. The primary goal is to identify vulnerabilities, logical errors, and security risks that could compromise the integrity of the protocol or be exploited by malicious actors.

The code under review is located in the `Develop/assembly/contracts` directory of the repository: [massa_landing_borrowing](https://github.com/Dar-Blockchain/massa_landing_borrowing/tree/Develop/assembly/contracts).

## Summary of Findings

The audit identified several critical vulnerabilities and security issues in the `reserve.ts` contract:

1. **Usage of `f64`**: Using `f64` (64-bit floating-point numbers) in smart contracts, especially in financial computations, is generally discouraged due to potential issues with precision, determinism, and security. In the `reserve.ts` contract, there are several instances where `f64` is used in calculations involving interest rates, time differences, and other financial computations.

2. **Usage of `u256.toString()`**: `u256.toString()` is not optimised at all and is gas exhausting.

3. **Incorrect Utilization and Interest Rate Calculations**: The calculation of utilization rates and interest rates may be incorrect due to improper handling of total liquidity and borrowed amounts, leading to inaccurate interest accrual and reward distributions.

4. **Reentrancy Vulnerabilities**: External calls to untrusted contracts (e.g., ERC20 tokens) are made without reentrancy guards, exposing the contract to potential reentrancy attacks.

5. **Arithmetic Overflow and Underflow Risks**: The contract performs arithmetic operations without checks for overflows or underflows, risking incorrect calculations and state inconsistencies.

6. **Potential for Manipulating User Balances**: Lack of thorough input validation and checks may allow users to manipulate their balances under certain conditions.

7. **Uneeded events**: There is still a lot of events used for debugging.

8. **missing `calculateAvailableToBorrow()`**: This function does not exist

## Detailed Findings

### 1. Usage of `f64`
**Concerns with Using `f64` in Smart Contracts:**

1. **Precision Loss and Rounding Errors:**

   - Floating-point numbers cannot precisely represent all decimal fractions, which can lead to rounding errors.
   - Small discrepancies in calculations can accumulate over time, leading to significant financial inaccuracies.

2. **Non-Determinism:**

   - Different machines or compilers may handle floating-point arithmetic slightly differently, which can cause inconsistencies in a decentralized network.
   - Deterministic behavior is crucial for smart contracts to ensure all nodes reach the same consensus.

3. **Security Risks:**

   - Attackers might exploit precision errors to manipulate calculations in their favor.
   - Unexpected rounding can result in incorrect balances, interest calculations, or rewards.

**Specific Instances in the Code:**

1. **`calculateAccruedInterestForRepay` Function:**

   ```typescript
   function calculateAccruedInterestForRepay(borrower: string): u256 {
       // Get the current borrow rate (APR)
       const borrowRateBytes = Storage.get(borrow_coef);
       const borrowRate = bytesToF64(borrowRateBytes);  // Convert to f64

       // Get the user's total borrowed amount
       assert(userBorrows.contains(borrower), "No borrow found for the user");
       const principal = userBorrows.getSome(borrower);

       // Calculate the time elapsed since the last interest update
       const lastInterestTime = getLastRewardTime(borrower);
       const currentTime = u256.fromU64(Context.timestamp());
       const timeDifference = u256.sub(currentTime, lastInterestTime);

       // Convert time difference to seconds (assuming Context.timestamp() is in milliseconds)
       const timeDifferenceInSeconds = bytesToU64(u256ToBytes(timeDifference)) / 1000;

       // Calculate the interest
       const principal_u64 = bytesToU64(u256ToBytes(principal));
       const interest = u256.fromF64(
           f64(principal_u64) * borrowRate * f64(timeDifferenceInSeconds) / (365 * 24 * 3600)
       );

       generateEvent("Accrued interest for borrower: " + borrower + " is " + interest.toString());

       return interest;
   }
   ```

   - This function uses `f64` to calculate interest, converting large integer values to floating-point numbers.

2. **`calculateAccruedInterest` Function:**

   ```typescript
   export function calculateAccruedInterest(binaryArgs: StaticArray<u8>): StaticArray<u8> {
       // Similar usage of f64 in calculations
   }
   ```

**Potential Issues:**

- **Rounding Errors in Interest Calculations:**

  - Using `f64` can cause rounding errors in interest calculations, leading to users being overcharged or undercharged.

- **Inconsistencies Across Nodes:**

  - If different nodes process the same transaction but get slightly different results due to floating-point arithmetic, it can lead to consensus failures.

**Recommendations:**

1. **Use Fixed-Point Arithmetic (`u256`):**

   - Replace floating-point calculations with fixed-point arithmetic using integers.
   - Define a scaling factor (e.g., `SCALE = 1e18`) and represent all fractional numbers as integers scaled by this factor.
   - Perform all calculations using integer arithmetic to maintain precision and determinism.

2. **Refactor Interest Calculations:**

   - **Before:**

     ```typescript
     const interest = u256.fromF64(
         f64(principal_u64) * borrowRate * f64(timeDifferenceInSeconds) / (365 * 24 * 3600)
     );
     ```

   - **After:**

     ```typescript
     const secondsInYear = u256.fromU64(365 * 24 * 3600);
     const numerator = u256.mul(u256.mul(principal, borrowRate),timeDifferenceInSeconds);
     const interest = u256.div(u256.div(numerator, secondsInYear), SCALE_FACTOR);
     ```

     - Here, `SCALE_FACTOR` is used to adjust for the precision of the rates.

3. **Represent Rates as Integers:**

   - Store interest rates and other percentages as integer values multiplied by a scaling factor.
   - For example, represent a 5% rate as `500` with a scaling factor of `10,000` (i.e., `5% = 500 / 10,000`).

   ```typescript
   const MIN_REWARD_RATE = u256.fromU64(500);    // Represents 5% with SCALE_FACTOR = 10,000
   const SCALE_FACTOR = u256.fromU64(10_000);
   ```

4. **Adjust Time Calculations:**

   - Ensure that time differences are calculated using integers.
   - If necessary, use higher precision integers to avoid losing fractional seconds.

5. **Avoid Implicit Conversions:**

   - Be cautious of implicit conversions between integer and floating-point types.
   - Ensure that all variables involved in calculations are of integer types.

6. **Test for Edge Cases:**

   - Rigorously test the refactored code with edge cases, such as very small or large amounts, to ensure accuracy and correctness.

7. **Ensure Determinism:**

   - By using integer arithmetic, you ensure that all nodes will perform calculations identically, maintaining consensus across the network.

**Example Refactored Calculation:**

Let's refactor the `calculateAccruedInterestForRepay` function to eliminate `f64`:

```typescript
function calculateAccruedInterestForRepay(borrower: string): u256 {
    // Get the current borrow rate (APR) scaled by SCALE_FACTOR
    const borrowRateBytes = Storage.get(borrow_coef);
    const borrowRate = bytesToU256(borrowRateBytes);  // Already scaled

    // Get the user's total borrowed amount
    assert(userBorrows.contains(borrower), "No borrow found for the user");
    const principal = userBorrows.getSome(borrower);

    // Calculate the time elapsed since the last interest update in seconds
    const lastInterestTime = getLastRewardTime(borrower);  // In milliseconds
    const currentTime = u256.fromU64(Context.timestamp()); // In milliseconds
    const timeDifference = u256.sub(currentTime, lastInterestTime); // In milliseconds
    const timeDifferenceInSeconds = u256.div(timeDifference, u256.fromU64(1000));

    // Constants
    const secondsInYear = u256.fromU64(365 * 24 * 3600);  // Total seconds in a year

    // Interest Calculation: (Principal * BorrowRate * TimeElapsedInSeconds) / (SecondsInYear * SCALE_FACTOR)
    const numerator = u256.mul(u256.mul(principal, borrowRate), timeDifferenceInSeconds);
    const denominator = u256.mul(secondsInYear, SCALE_FACTOR);
    const interest = u256.div(numerator, denominator);

    generateEvent("Accrued interest for borrower: " + borrower + " is " + interest.toString());

    return interest;
}
```

**Key Points in the Refactored Code:**

- **All calculations use `u256` integers.**

- **Rates are scaled integers:** Rates like `borrowRate` are stored as integers multiplied by `SCALE_FACTOR`, which must be consistently used in calculations.

- **Time is handled in integers:** Time differences are calculated in seconds using integer division.

**Benefits of Using Integer Arithmetic:**

- **Precision:** Eliminates rounding errors associated with floating-point arithmetic.

- **Determinism:** Ensures consistent calculations across all nodes in the network.

- **Security:** Reduces the risk of precision-related vulnerabilities that could be exploited.

### 2. Usage of `u256.toString()`

**Description**: `u256.toString()` is not optimised at all and is gas exhausting. 42 usage of it would be enough to use all the gas of a block.

**Impact**: Error out of gas once multiple operation are done.

**Recommendation**:

- Convert the u256 to bytes:
  ```typescript
  /**
   * @notice Function to convert a u256 to a UTF-16 bytes then to a string
   * @dev u256.toString() is too expensive in as-bignum so we use this instead
   */
   export function u256ToString(u: u256): string {
     return String.UTF16.decode(changetype<ArrayBuffer>(u));
   }
   ```

It can be decoded later (on the frontend/sdk) with:
```typescript
    static decodeU256 = (bytes: string): bigint =>
        bytesToU256(strEncodeUTF16(bytes))
    
    const strEncodeUTF16 = (str: string): Uint8Array => {
        const buf = new ArrayBuffer(str.length * 2)
        const bufView = new Uint16Array(buf)
            for (let i = 0, strLen = str.length; i < strLen; i++) {
                bufView[i] = str.charCodeAt(i)
            }
        return new Uint8Array(buf)
    }
```

### 3. Incorrect Utilization and Interest Rate Calculations

**Description**: The calculation of utilization rates, borrow rates, and reward rates may be incorrect due to improper handling of total liquidity and borrowed amounts.

**Impact**: Inaccurate interest and reward calculations can lead to financial discrepancies, unfair interest charges, and incorrect reward distributions.

**Evidence from Code**:

- **Utilization Calculation May Be Incorrect**:

  ```typescript
  const totalLiquidity = getTotalDisponibleTokens();  // Available tokens in reserve
  const totalBorrowed = getTotalBorrowedTokens();     // Borrowed tokens in reserve
  // Utilization calculation
  const utilization = u256.div(u256.mul(totalBorrowed, SCALE_FACTOR), totalLiquidity);
  ```

  The calculation uses `totalLiquidity` as the denominator, which may lead to incorrect utilization percentages, especially when `totalLiquidity` doesn't account for borrowed tokens.

**Recommendation**:

- Adjust the utilization calculation to accurately reflect the total assets:

  ```typescript
  const totalAssets = u256.add(getTotalDisponibleTokens(), getTotalBorrowedTokens());
  const utilization = u256.div(u256.mul(getTotalBorrowedTokens(), SCALE_FACTOR), totalAssets);
  ```

- Review and correct the interest rate calculations to ensure they are based on accurate utilization rates.

### 4. Reentrancy Vulnerabilities

**Description**: The contract performs external calls to ERC20 token contracts without implementing reentrancy guards, potentially exposing it to reentrancy attacks.

**Impact**: Malicious tokens could exploit reentrancy to manipulate the contract's state, leading to unauthorized withdrawals or state corruption.

**Evidence from Code**:

- **External Call Without Reentrancy Guard in `borrow` Function**:

  ```typescript
  new IERC20(new Address(tokenAddress)).transfer(new Address(borrower), amount);
  ```

**Recommendation**:

- Implement reentrancy guards using mutex patterns or the "checks-effects-interactions" pattern.

- Ensure all state changes are completed before making external calls.

  ```typescript
  // Update state before external call
  userBorrows.set(borrower, newUserBorrowed);
  // External call
  new IERC20(new Address(tokenAddress)).transfer(new Address(borrower), amount);
  ```

### 5. Arithmetic Overflow and Underflow Risks

**Description**: The contract performs arithmetic operations without checks for overflows or underflows, which can lead to incorrect calculations.

**Impact**: Overflows or underflows may result in users owing negative debts or having inflated balances.

**Evidence from Code**:

- **Potential Underflow in `repay` Function**:

  ```typescript
  const newUserBorrowed = u256.sub(userBorrowed, amount);
  ```

  If `amount > userBorrowed`, this operation could underflow despite the prior assert check.

- **Lack of SafeMath Usage**:

  The `u256` library does not automatically handle overflows/underflows securely.

**Recommendation**:

- Utilize safeMath libraries or implement checks to prevent overflows and underflows.

- Re-validate arithmetic operations even after assert statements to ensure safety.

### 6. Potential for Manipulating User Balances

**Description**: The lack of thorough input validation and checks in certain functions may allow users to manipulate their balances.

**Impact**: Users may exploit these weaknesses to alter their balances or debt amounts illegitimately.

**Evidence from Code**:

- **Insufficient Validation in `deposit` and `borrow` Functions**:

  - The contract assumes that the Lending Pool will provide correct values without additional checks.

- **No Verification of Token Balances**:

  - The contract does not verify that it has sufficient token balances before executing transfers.

**Recommendation**:

- Implement comprehensive input validation in all functions.

- Verify that the contract's token balances are sufficient before processing transfers.

- Add sanity checks on amounts to prevent unrealistic values.

### 7. Debugging events

**Description**: There is still a lot of events used for debugging

**Impact**: It is gas exhauting.

**Recommendation**:

- Remove uneeded events

### 8. missing `calculateAvailableToBorrow()`

**Description**: `calculateAvailableToBorrow()` is used is Reserve.ts interface and used in the lending pool smart contract but does not exist. This lead to unfunctionning functions.

## Additional Observations

- **Documentation and Code Comments**: The code lacks sufficient comments and documentation, which can lead to misunderstandings or misimplementation. Enhance the code with clear comments explaining the logic and purpose of functions and calculations.


---

**Disclaimer**: This audit report is based on the provided code and information as of the time of analysis. Security audits cannot identify all potential vulnerabilities, and new threats may emerge over time. Continuous security practices and code reviews are essential to maintain the protocol's security.