# clone-lin-morpho-accrue

Experimental **LIN** clone of Morpho Blue `_accrueInterest` leftover
(uint64-scale elapsed skip, IRM-off skip, `tba.wMulDown(rate.wTaylorCompounded(elapsed))`,
then fee shares from `toSharesDown` without VIRTUAL shares).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - `src/libraries/MathLib.sol` sha256 `ecba320d370012e59918051db28ded3b2c24de39adfb47146d38f112071050e2` blob `0d7b3c16b25f72f7791587bccff52b5d1a48fbf4` (MIT)
  - `src/libraries/SharesMathLib.sol` sha256 `8d7dc6065843ca48db9b2fa4f9482a24f2decdc851fd3fc46ba44349588c5cdb` blob `c8e100827f4f499ea1d22e5eaf19c4bb142cf536` (MIT)
  - `src/libraries/ConstantsLib.sol` sha256 `d6010ca18f06c16d82fbf8c798ee0e59c7af0ff603f5a63234b33d8254cf6c89` blob `4545b657b5c3b1ed1497aa949960d5434c554bfc` (MIT)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_accrue.lin`](src/lin_morpho_accrue.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_accrue_c11.c`](test/oracles/morpho_accrue_c11.c)
- **Transpilable kernel:** [`test/oracles/morpho_accrue_kernel.c`](test/oracles/morpho_accrue_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_accrue/` and `make morpho-accrue-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/block.timestamp/IIrm.borrowRate/SharesMathLib VIRTUAL_SHARES. Not a production Morpho Blue interest engine.

Named goldens (uint64-scale leftover of `_accrueInterest`):

| id | inputs | result |
|---|---|---|
| should(0) | leftover of elapsed==0 | **0** |
| should(1) | leftover of elapsed>0 | **1** |
| irm_on(0) | leftover of irm==address(0) | **0** |
| taylor(100, 1) | leftover of first term 1% | **100** |
| taylor(100, 2) | leftover of second term | **202** |
| taylor(100, 10) | leftover of third term | **1051** |
| apply 1s 1% of 10000 | leftover of tba.wMulDown(taylor) | **100** |
| apply elapsed 0 / irm 0 | leftover of no-op | **0** |
| fee_amt 10% of 100 | leftover of 0.1e18 | **10** |
| fee_shares 10% | leftover of toSharesDown without VIRTUAL | **9** |
| next_tba / next_tsa / next_tss | leftover of 10000+100 / 20000+100 / 20000+9 | **10100 / 20100 / 20009** |
| WAD / I64MIN / MAX_FEE+1 | leftover of uint256 | **ok=0** |

Elapsed, IRM flag, leftover rate and market totals are function arguments
(Solidity uses `block.timestamp`, `IIrm.borrowRate`, storage, WAD=1e18 and
VIRTUAL_SHARES=1e6). Distinct from MathLib `wTaylorCompounded` leftover as
standalone (`clone-lin-morpho-mathlib`), AdaptiveCurveIRM leftover, liquidate
leftover LIF/isHealthy/seize (`clone-lin-morpho-liq`), and liquidate leftover
bad-debt (`clone-lin-morpho-baddebt`).

## Reproduce proofs (in lin-open)

```
make morpho-accrue-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`block.timestamp` / `IIrm.borrowRate` / SharesMathLib VIRTUAL_SHARES=1e6.
LIN replacing Morpho or the EVM. TVL or dollar savings. zk soundness.
