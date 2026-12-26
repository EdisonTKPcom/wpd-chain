# WPD Chain daemon source

Public review copy of the chain daemons and the external bridge contracts.

| Tree | Binary / role |
| --- | --- |
| `layer1-pos/` | `wpd-chaind`, L1 `wpd-mainnet-1`, native denom `pcsm`, exponent 8 |
| `poasidechain/` | L2A |
| `layer2b-bridge/` | L2B |
| `ethereum-contracts/` | External Solidity bridge. The Cosmos chains do not run the EVM. |
| `third_party/x-crypto/` | Replace path required by the chain `go.mod` files |

Native `pcsm` maximum is raw `1000000000000000000000000` (10,000,000,000,000,000 PCSM at exponent 8). Genesis was raw `10000000000000000000` (100,000,000,000 PCSM). Three BNB Smart Chain contracts that use PCSM-like names are separate assets. This repository defines no conversion ratio.

This export is not an independent security audit.

## Build L1

```bash
cd layer1-pos
go build -o wpd-chaind ./cmd/wpd-chaind
./wpd-chaind version --long
```

Match the running host `application_version` and git commit before treating this tree as the live binary.
