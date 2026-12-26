# WPD Chain daemon source

Public review copy of the chain daemons and the external bridge contracts.

The browsable trees are published as archives under `archives/`:

| Archive | Contents |
| --- | --- |
| `archives/layer1-pos.tar.gz` | `wpd-chaind`, L1 `wpd-mainnet-1`, native denom `pcsm`, exponent 8 |
| `archives/poasidechain.tar.gz` | L2A |
| `archives/layer2b-bridge.tar.gz` | L2B |
| `archives/ethereum-contracts.tar.gz` | External Solidity bridge. The Cosmos chains do not run the EVM. |
| `archives/third_party-x-crypto-0.tar.gz` | `third_party` replace path, part 0 |
| `archives/third_party-x-crypto-1.tar.gz` | `third_party/x-crypto`, part 1 |
| `archives/third_party-x-crypto-2.tar.gz` | `third_party/x-crypto`, part 2 |

```bash
mkdir -p src && cd src
for f in ../archives/*.tar.gz; do tar -xzf "$f"; done
cd layer1-pos
go build -o wpd-chaind ./cmd/wpd-chaind
./wpd-chaind version --long
```

Native `pcsm` maximum is raw `1000000000000000000000000` (10,000,000,000,000,000 PCSM at exponent 8). Genesis was raw `10000000000000000000` (100,000,000,000 PCSM). Three BNB Smart Chain contracts that use PCSM-like names are separate assets. This repository defines no conversion ratio.

This export is not an independent security audit. Match the running host `application_version` and git commit before treating this tree as the live binary.
