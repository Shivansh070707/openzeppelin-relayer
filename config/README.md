# Verb relayer configs

`config.dev.hyperEvm.json` and `config.prod.hyperEvm.json` are loaded on every relayer start (`RESET_STORAGE_ON_START=true`). A push to `dev` deploys the dev file; a push to `prod` deploys the prod file.

`policies.whitelist_receivers` is the only check on where a signer may send: the relayer compares the transaction's `to` (lowercased) and never reads calldata. Signing typed data (HyperCore actions such as `evmUserModify`) skips it.

Sources: `shared/src/environments/{dev,prod}.ts`, `cdp-management/src/liquidation/liquidationSweep.ts` (`stepTarget`) and `cdp-management/src/liquidation/liquidationReward.ts` (`LIQUIDATION_REWARD_TOKENS`).

When the backend sends a liquidator transaction to a new contract, add it to every liquidator signer in both files and to this table.
