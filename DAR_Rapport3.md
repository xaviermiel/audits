**Audit Report: Lending pool**

## **1. Introduction**

The smart contract implements a lending and borrowing platform, allowing users to deposit assets as collateral, borrow against their collateral, and repay loans. The contract interacts with reserve contracts and token contracts to facilitate these operations. This audit aims to identify security vulnerabilities, logical errors, and areas for improvement.

---

## **2. Critical Issues**

### **C1: Lack of Access Control**

**Description:**

Several functions lack proper access control, allowing any user to perform sensitive operations that should be restricted to administrators or contract owners. The affected functions include:

- `addReserve`
- Potentially other functions that modify critical contract state.

**Impact:**

- **Reserve Hijacking:** The `addReserve` function can be called by anyone to associate any asset with any reserve address. An attacker can redirect reserves to malicious contracts, manipulate user interactions, and potentially steal funds.

**Example Exploit Scenario:**

1. **Manipulating Borrowing Limits:**

   - An attacker calls the `constructor` function, setting `BORROWING_LIMIT_PERCENT` to an excessively high value (e.g., 1,000,000%).
   - This allows users (including the attacker) to borrow amounts far exceeding their collateral, leading to insolvency of the platform.

2. **Reserve Address Replacement:**

   - An attacker calls `addReserve`, associating a legitimate asset with a malicious reserve contract they control.
   - Users interacting with this asset will unknowingly interact with the attacker's contract, leading to potential theft of deposited assets.

**Recommendation:**

Implement access control mechanisms to restrict sensitive functions to authorized addresses (e.g., contract owner or administrator). Use modifiers or access control libraries to enforce permissions.

---

### **C2: Improper Handling of Large Numerical Values**

**Description:**

The contract frequently converts `u256` numerical values to `u64` and then to `f64`, which can lead to incorrect calculations when dealing with large numbers. The affected areas include:

- Converting amounts in the `borrow`, `repay`, and collateral calculation functions.
- Potential loss of precision and overflow errors when amounts exceed the `u64` maximum value.

**Impact:**

- **Overflow Errors:** If the amounts exceed `u64` limits, conversions can result in incorrect values, leading to improper validations and calculations.
- **Inaccurate Financial Calculations:** Loss of precision can cause users to be under-collateralized or overcharged, affecting the platform's financial stability.

**Example Exploit Scenario:**

An attacker deposits an amount exceeding `u64` maximum value. Due to incorrect conversions, the system miscalculates the collateral value, allowing the attacker to borrow more than they should be able to.

**Recommendation:**

Use appropriate data types that can handle large numerical values without loss of precision. Avoid downcasting from `u256` to `u64` or `f64`. Implement fixed-point arithmetic libraries or use high-precision integer arithmetic for financial calculations.

---

### **C3: Use of Floating-Point Arithmetic**

**Description:**

The contract uses `f64` floating-point numbers for financial calculations, such as calculating total collateral and debt values.

**Impact:**

- **Precision Loss:** Floating-point arithmetic can introduce rounding errors, which are unacceptable in financial applications where exact calculations are crucial.
- **Inconsistent Behavior:** Different systems or compilers might handle floating-point operations slightly differently, leading to inconsistent results.

**Recommendation:**

Use u256 for all financial calculations. This ensures consistent and precise computations across all platforms.

---

### **C4: Price manipulation**

**Description**: The price of an asset is taken directly on the spot price of Dusa in `_getTokenPrice`. 
Also the price is calculated with `ONE_UNIT = 10 ** 9` but the token may not have 9 decimals (ex usdc has 6, weth 18,...).

**Impact**: Possible loss of all the funds

**Recommendation**: 

- Use Umbrella network's off-chain oracle

- Use Dusa's on-chain oracle

## **3. Medium Issues**

### **M1: Potential Reentrancy Vulnerabilities**

**Description:**

The contract performs external calls to user-provided addresses (e.g., token contracts and reserve contracts) without proper checks or state updates before the calls.

**Impact:**

- **Reentrancy Attacks:** Malicious contracts could exploit these external calls to re-enter the contract and manipulate internal state, leading to potential theft of funds or inconsistent state.

**Recommendation:**

- Update the contract's internal state before making external calls.
- Implement reentrancy guards to prevent reentrant calls.
- Ensure that called contracts are trusted and audited.

### **M2: Missing Interest Accrual Mechanism**

**Description:**

The contract lacks an implementation for interest accrual on borrowed amounts over time. In lending platforms, borrowers typically pay interest on their loans, and lenders earn interest on their deposits. The absence of this mechanism means that the platform cannot accurately manage debts and liabilities over time, potentially leading to financial discrepancies and unfair outcomes for users.

**Impact:**

- Without interest accrual, the platform cannot sustain itself or provide fair returns to lenders.

- This can lead to liquidity issues and erosion of user confidence.

**Recommendation:**

- Introduce variables to track when a loan was taken and calculate interest over time.

- Use appropriate mathematical functions to compute compound or simple interest.

---

**Disclaimer:** This audit is based on the provided code snippet and does not account for any external dependencies or system integrations not included in the code. Additional vulnerabilities may exist in other parts of the system.