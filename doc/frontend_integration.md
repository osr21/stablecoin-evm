# EIP-712 Frontend Integration Guide

  This document covers practical gotchas discovered while building production dApps
  that integrate FiatToken's `permit` (EIP-2612) and `transferWithAuthorization`
  (EIP-3009) signing flows through browser wallets.

  The test suite in this repo constructs EIP-712 digests manually using `ecsign`
  from `ethereumjs-util`, which bypasses the wallet entirely. That means these
  issues are invisible in CI but hit every real frontend that routes signatures
  through MetaMask or any wallet implementing `eth_signTypedData_v4`.

  ---

  ## 1. MetaMask `eth_signTypedData_v4` — always include `EIP712Domain` in `types`

  ### The bug

  MetaMask's internal `sanitizeData()` function processes the `types` object you
  pass to `eth_signTypedData_v4`. If you omit `EIP712Domain` from `types`,
  MetaMask silently inserts `EIP712Domain: []` (an empty array), which changes
  how it encodes the domain separator. The resulting signature is structurally
  valid (65 bytes, passes `ecrecover`) but recovers to the wrong address — so
  the on-chain `require` in `_requireValidSignature` always reverts with the
  misleading message `"FiatTokenV2: invalid signature"`.

  This surfaces as a silent failure: the signature looks correct to the caller,
  MetaMask shows no warning, and the revert reason gives no hint about the root
  cause.

  ### Affected calls

  Any `eth_signTypedData_v4` invocation that signs:
  - `Permit` (EIP-2612 — `permit()`)
  - `TransferWithAuthorization` (EIP-3009 — `transferWithAuthorization()`)
  - `ReceiveWithAuthorization` (EIP-3009 — `receiveWithAuthorization()`)
  - `CancelAuthorization` (EIP-3009 — `cancelAuthorization()`)

  ### Broken pattern

  ```ts
  // ❌ Missing EIP712Domain in types — MetaMask inserts [] silently
  const sig = await window.ethereum.request({
    method: 'eth_signTypedData_v4',
    params: [
      userAddress,
      JSON.stringify({
        domain: {
          name: 'USD Coin',
          version: '2',
          chainId: chainId,
          verifyingContract: usdcAddress,
        },
        types: {
          // No EIP712Domain key here
          Permit: [
            { name: 'owner',    type: 'address' },
            { name: 'spender',  type: 'address' },
            { name: 'value',    type: 'uint256' },
            { name: 'nonce',    type: 'uint256' },
            { name: 'deadline', type: 'uint256' },
          ],
        },
        primaryType: 'Permit',
        message: { owner, spender, value, nonce, deadline },
      }),
    ],
  });
  // On-chain: "FiatTokenV2: invalid signature" — recovered address is wrong
  ```

  ### Correct pattern

  ```ts
  // ✅ EIP712Domain explicitly listed — MetaMask uses it as-is
  const sig = await window.ethereum.request({
    method: 'eth_signTypedData_v4',
    params: [
      userAddress,
      JSON.stringify({
        domain: {
          name: 'USD Coin',
          version: '2',
          chainId: chainId,
          verifyingContract: usdcAddress,
        },
        types: {
          EIP712Domain: [                            // <— required
            { name: 'name',              type: 'string'  },
            { name: 'version',           type: 'string'  },
            { name: 'chainId',           type: 'uint256' },
            { name: 'verifyingContract', type: 'address' },
          ],
          Permit: [
            { name: 'owner',    type: 'address' },
            { name: 'spender',  type: 'address' },
            { name: 'value',    type: 'uint256' },
            { name: 'nonce',    type: 'uint256' },
            { name: 'deadline', type: 'uint256' },
          ],
        },
        primaryType: 'Permit',
        message: { owner, spender, value, nonce, deadline },
      }),
    ],
  });
  // On-chain: signature verifies correctly
  ```

  ### Why this is easy to miss

  The existing test helpers (`test/v2/GasAbstraction/helpers.ts` and
  `test/helpers/index.ts`) compute the EIP-712 digest directly with
  `web3.eth.abi.encodeParameters` and then call `ecsign` — no wallet involved.
  A developer can pass all CI tests and still ship broken `permit` signing because
  the MetaMask path is never exercised by the test suite.

  ### Relevant MetaMask source

  `metamask-extension` (`app/scripts/lib/typed-message-manager.js`) —
  `sanitizeData()` iterates `types` entries and for any referenced struct type
  not found in `types` it inserts that type as `[]`. Because `EIP712Domain` is
  referenced internally but not in user-supplied `types`, it gets the empty
  treatment.

  ---

  ## 2. Foundry testing for downstream contracts that import FiatToken

  ### The pattern

  If you build a contract that hardcodes USDC/EURC addresses (e.g.
  `allowedTokens[0x3600000000000000000000000000000000000000] = true;`), you
  cannot simply deploy a fresh mock in tests — the constructor allowlist check
  will reject any address you generate. Use Foundry's `vm.etch` cheatcode to
  place mock bytecode at the exact hardcoded address:

  ```solidity
  // SPDX-License-Identifier: MIT
  pragma solidity ^0.8.20;

  import "forge-std/Test.sol";

  contract MockERC20 {
      mapping(address => uint256) public balanceOf;
      mapping(address => mapping(address => uint256)) public allowance;
      bool public failTransfers;

      function mint(address to, uint256 amount) external {
          balanceOf[to] += amount;
      }

      function setFailTransfers(bool fail) external {
          failTransfers = fail;
      }

      function transfer(address to, uint256 amount) external returns (bool) {
          require(!failTransfers, "MockERC20: transfer failed");
          balanceOf[msg.sender] -= amount;
          balanceOf[to]         += amount;
          return true;
      }

      function transferFrom(address from, address to, uint256 amount)
          external returns (bool)
      {
          require(!failTransfers, "MockERC20: transfer failed");
          allowance[from][msg.sender] -= amount;
          balanceOf[from]             -= amount;
          balanceOf[to]               += amount;
          return true;
      }

      function approve(address spender, uint256 amount) external returns (bool) {
          allowance[msg.sender][spender] = amount;
          return true;
      }
  }

  contract MyContractTest is Test {
      address constant USDC = 0x3600000000000000000000000000000000000000;

      MockERC20 usdc;

      function setUp() public {
          // Deploy the mock anywhere, then copy its bytecode to the hardcoded address
          MockERC20 impl = new MockERC20();
          vm.etch(USDC, address(impl).code);
          usdc = MockERC20(USDC);

          // Now your contract's constructor allowlist check will pass
          // myContract = new MyContract();
      }
  }
  ```

  Storage is per-address — once `vm.etch` places the code, all storage reads and
  writes go to the `USDC` address slot, not the temporary `impl` address. The
  mock's `mint()`, `balanceOf`, and `transferFrom` work correctly.

  ### Why this beats a fork

  - Runs without `--fork-url` — no RPC dependency, no rate limiting, fast CI
  - Full control over balances and failure injection via `setFailTransfers()`
  - Deterministic: no on-chain state leaks between test runs

  ---

  ## 3. Rounding safety in downstream fee contracts

  FiatToken uses 6 decimals (1 USDC = 1 000 000 base units). When downstream
  contracts compute fees or discounts using basis-point math on FiatToken amounts,
  integer division can produce unexpected results at the smallest denominations.

  ### Example: factoring / discount contracts

  A common pattern:

  ```solidity
  uint256 fee          = (faceValue * feeBps) / 10_000;
  uint256 advanceAmt   = (faceValue * advanceBps) / 10_000;
  uint256 financierOut = advanceAmt + fee;          // must be <= faceValue
  ```

  With `faceValue = 3` (three millionths of a USDC), `advanceBps = 8000`,
  `feeBps = 500`:
  - `advanceAmt = (3 * 8000) / 10000 = 2`
  - `fee        = (3 * 500)  / 10000 = 0` (truncates)
  - `financierOut = 2` — fine

  But with `feeBps = 5001`:
  - `fee        = (3 * 5001) / 10000 = 1`
  - `financierOut = 3 = faceValue` — SME gets zero remainder, but no revert

  The key invariant to verify: `financierOut <= faceValue` must hold for every
  combination of `(faceValue, advanceBps, feeBps)` that your validation allows.
  Add an explicit Foundry fuzz test:

  ```solidity
  function testFuzz_RepaymentSplitNeverUnderflows(
      uint64 faceValue,
      uint16 advanceBps,
      uint16 feeBps
  ) public {
      vm.assume(faceValue > 0 && faceValue <= 1e12); // up to 1M USDC
      vm.assume(advanceBps <= 10_000);
      vm.assume(feeBps     <= 10_000);
      vm.assume(uint256(advanceBps) + feeBps <= 10_000); // combined <= 100%

      uint256 advance      = (uint256(faceValue) * advanceBps) / 10_000;
      uint256 fee          = (uint256(faceValue) * feeBps)     / 10_000;
      uint256 financierOut = advance + fee;

      assertLe(financierOut, faceValue, "split underflow");
  }
  ```

  This is discovered from building production factoring/invoice-financing
  contracts on top of USDC; the minimal-denomination edge case is invisible in
  happy-path tests that use round numbers like `1_000_000`.

  ---

  ## Summary

  | Finding | Severity | Affected layer |
  |---------|----------|----------------|
  | Missing `EIP712Domain` in `eth_signTypedData_v4` `types` | High — silent wrong-address recovery | Frontend dApp |
  | No Foundry unit tests for token-logic paths | Medium — test coverage gap | CI / contributors |
  | Basis-point rounding in downstream fee contracts | Low–Medium — edge-case for tiny amounts | Downstream contracts |
  