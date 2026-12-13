# l2p-genesis-contracts

This repo hold all the genesis contracts on L2 Protocol Chain. More details in [doc-site](https://docs.bnbchain.org/docs/learn/system-contract).

## Prepare

Install node.js dependency:
```shell script
npm install
```

Install foundry:
```shell script
curl -L https://foundry.paradigm.xyz | bash
foundryup
forge install --no-git foundry-rs/forge-std@v1.16.2
```

Install poetry:
```shell script
curl -sSL https://install.python-poetry.org | python3 -
poetry install
```

Tips: You can manage multi version of Node:
```Shell
## Install nvm and node
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/refs/tags/v0.40.5/install.sh | bash
nvm install 18.17.0 && nvm use 18.17.0
```

## Unit test

You can get a free archive node endpoint from https://nodereal.io/.

Run forge test:
```shell script
forge test --fork-url ${archive_node_rpc}
```

## Flatten all system contracts

```shell script
bash scripts/flatten.sh
```

All system contracts will be flattened and output into `${workspace}/contracts/flattened/`.

## How to generate genesis file

1. Edit `init_holders.js` file to alloc the initial L2P holder.
2. Edit `validators.js` file to alloc the initial validator set.
3. Edit system contracts setting as needed.
4. Run `node scripts/generate-genesis.js` will generate genesis.json

## How to generate mainnet/testnet/dev genesis file

```shell 
# build mainnet genesis file & clean
npm run generate:mainnet && poetry run python -m scripts.generate recover

# build testnet genesis file & clean
npm run generate:testnet && poetry run python -m scripts.generate recover

# build local dev-net genesis file & clean
npm run generate:dev && poetry run python -m scripts.generate recover
```
Check the `genesis.json` file, and you can get the exact compiled bytecode for different network.
(`poetry run python -m scripts.generate --help ` for more details)
```
# you can verify the bytecode in genesis.json with solc, take ./contracts/StakeHub.sol for example:
solc-select use 0.8.30
solc --optimize --optimize-runs 200 --abi --metadata-hash none --bin-runtime ./contracts/StakeHub.sol --base-path . --include-path ./node_modules/ -o output
```

You can refer to `generate:dev` in `package.json` for more details about how to custom params for local dev-net.

## How to create a validator

`scripts/create-validator` calls `StakeHub.createValidator`. It signs locally with ethers
and broadcasts a raw transaction, so the node needs no unlocked account and no `personal`
API. Everything is configured through its own `.env`, so the script itself is not edited.

1. Create a BLS key and generate the ownership proof:
```shell script
geth bls account new  --datadir ./bls --blspassword ./bls-password.txt
geth bls account list --datadir ./bls --blspassword ./bls-password.txt
geth bls account generate-proof --datadir ./bls --blspassword ./bls-password.txt \
     --chain-id 12216 <operator address> <BLS pubkey>
```

2. Fill in the settings:
```shell script
cp scripts/create-validator/.env.example scripts/create-validator/.env
```
`.env.example` documents every variable. The operator address is derived from
`OPERATOR_PRIVATE_KEY` and must match the address the BLS proof was generated for.
`RPC_L2P` falls back to the repo root `.env` if it is not set there.

3. Run it:
```shell script
node scripts/create-validator --dry-run   # validate + simulate, sends nothing
node scripts/create-validator             # sign and broadcast
```

Any variable can be overridden for a single run:
```shell script
VALIDATOR_MONIKER=Val02 node scripts/create-validator --dry-run
```

The script refuses to send if the node's chain id differs from `CHAIN_ID`, because the BLS
proof is bound to the chain id. It also refuses an identity, website or details of more than
750 bytes, the `MAX_DESCRIPTION_LENGTH` of StakeHub. Reverts are decoded against the StakeHub, StakeCredit and
GovToken ABIs, so a failed simulation reports the actual custom error.

The transaction value is `minSelfDelegationL2P + LOCK_AMOUNT` (7,000,000 + 3,500 L2P with
the current genesis settings), both read from the chain, unless `VALIDATOR_SELF_DELEGATION`
is set to a higher amount.

## The presale schedule

`contracts/L2PPresale.sol` holds the presale schedule and is placed in genesis at
`0x0000000000000000000000000000000000003000`. It is a read-only schedule: five consecutive eras of
equal length, each offering 1,500,000,000 L2P at a USD price that steps up per era. Selling itself
is not done by this contract; it only answers what the price and the era are at any block.

| Era | Price per L2P | `priceUsd` | L2P on offer  | Raises    |
|-----|---------------|------------|---------------|-----------|
| 0   | $0.0001       | 10000      | 1,500,000,000 | $150,000  |
| 1   | $0.00011      | 11000      | 1,500,000,000 | $165,000  |
| 2   | $0.00012      | 12000      | 1,500,000,000 | $180,000  |
| 3   | $0.00013      | 13000      | 1,500,000,000 | $195,000  |
| 4   | $0.00014      | 14000      | 1,500,000,000 | $210,000  |

Prices use 8 decimals (`PRICE_DECIMALS`), the same convention as `L2PUsdOracle`. The five eras
together last `PRESALE_DURATION` (365 days) of blocks at `BLOCK_INTERVAL_MS` (1500 ms): 21,024,000
blocks, so 4,204,800 blocks (`ERA_BLOCKS`) per era. Both constants are compiled in, and the dev
genesis shortens the presale to 50 minutes (`--presale-duration` in `generate:dev`) so an era
boundary is reachable in a local run.

The schedule has no clock until the owner calls `start()`. That block becomes the first block of era
0 and every era boundary follows from it. `start()` works once; the owner cannot renounce ownership
before it has been called, since genesis cannot be redone. Ownership transfer is two-step
(`transferOwnership` followed by `acceptOwnership` from the new owner).

The owner is written into storage slot 0 by the genesis generator, the way the ENS root owner is.
It is `DEFAULT_PRESALE_OWNER` in `scripts/generate.py` for mainnet and testnet, and
`--dev-presale-owner` for dev.

| Call                          | Returns                                                                   |
|-------------------------------|---------------------------------------------------------------------------|
| `status()`                    | `0` NotStarted, `1` Active, `2` Ended                                     |
| `currentPriceUsd()`           | price of the current era                                                  |
| `currentEraIndex()`           | zero-based index of the current era                                       |
| `currentEra()`                | `(startBlock, endBlock, priceUsd, supply)` of the current era             |
| `blocksUntilNextEra()`        | blocks until the next era begins; in the last era, until the presale ends |
| `eras()`                      | all five eras; block ranges are `0` until `start()` has been called       |
| `era(index)`                  | one era                                                                   |
| `eraIndexAt(blockNumber)`     | the era a given block falls in                                            |
| `startBlock()` / `endBlock()` | first and last block of the presale, `0` before the start                 |

The `current*` and `blocksUntilNextEra()` views revert with `PresaleNotActive(status)` outside the
presale, so check `status()` first when rendering a page.

```shell script
# is it running?
cast call 0x0000000000000000000000000000000000003000 "status()(uint8)" --rpc-url $RPC_L2P

# start it (owner only, once)
cast send 0x0000000000000000000000000000000000003000 "start()" --private-key $OWNER_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 0.1gwei --gas-price 0.1gwei

# current price, era and blocks left in it
cast call 0x0000000000000000000000000000000000003000 "currentPriceUsd()(uint256)" --rpc-url $RPC_L2P
cast call 0x0000000000000000000000000000000000003000 "currentEraIndex()(uint256)" --rpc-url $RPC_L2P
cast call 0x0000000000000000000000000000000000003000 "blocksUntilNextEra()(uint256)" --rpc-url $RPC_L2P
```

Every `cast send` to this chain needs the two gas flags, here and in the sections below. The chain
has a minimum gas price of 0.1 gwei and Foundry's own estimate comes out below it, so without them
the transaction is rejected with `transaction gas price below minimum` and nothing is sent. 0.1 gwei
is the minimum; a higher value works too, which is why the ENS steps use 1 gwei. `cast call` only
reads and needs neither. Mind the spelling: `cast send` takes `--gas-price`, `forge script` takes
`--with-gas-price`, and neither accepts the other's.

Tests: `forge test --match-path test/L2PPresale.t.sol`. The ABI is in `abi/l2ppresale.abi`.

## Starting the emission schedule

`L2PValidatorSet` pays the validator emission out of a 20,000,000,000 L2P pool that sits in the
contract from genesis. It does not pay a fixed amount per block: once a day, at the breathe block, it
pays a yearly yield on the stake of the working validators, for the time since the previous payout.

```text
emission = yield × min(total stake, emissionTargetStake) × seconds elapsed / 365 days
```

The yield is `emissionAprPhaseOne` (750, so 7.5%) for the first `EMISSION_PHASE_ONE_DURATION` (five
years of 365 days) and `emissionAprPhaseTwo` (400, so 4%) after that, with no end until the pool is
empty. Both are over a base of 10,000 and gross, before the validator's commission. Above
`emissionTargetStake` (30,000,000,000 L2P) the total stays the same and the yield per staked coin
falls.

The stake is read on-chain: for each validator in the set, StakeHub's `getValidatorEmissionInfo` gives
its StakeCredit contract and whether StakeHub has jailed it, and `totalPooledL2P()` on that contract
gives its stake. A validator is paid on the smaller of its stake at the previous breathe block and its
stake now, so stake has to be in place for the whole period to earn for it: what is delegated a few
seconds before the payout, or moved in with a redelegate and out again, earns nothing for that period.
The snapshot per credit contract is in `emissionStakes(credit)`, and what is paid out in a breathe
block, the emission share and the fees alike, counts as stake from that moment, so the yield
compounds. Validators that join the set get their first snapshot in the breathe block that elects
them and earn from then on. The payout is
shared in proportion to the stake paid on, so jailed validators and validators StakeHub does not know
get nothing and raise nothing, and a day without any stake is not paid out later. A validator that
spent part of the period in Temporary Maintenance is paid only for the part it was not in it: its
stake is scaled by the time outside maintenance over the length of the period, whether it entered
maintenance itself or SlashIndicator put it there, and whether the stint ended before the breathe block
or at it. That time is kept per consensus address in `emissionMaintenance(validator)`.

At full stake that is at most 2.25 billion L2P a year for five years and 1.2 billion a year after
that: 17.25 billion in ten years, and the pool runs dry a little over twelve years after the start.
The pool is sized to that ceiling, which is why it is 20 billion and not more.

The schedule does not run by itself: it has no clock until the emission starter calls
`startEmission()`. That call does not start anything in the same block. It records the next epoch
boundary (`emissionStartTime`, the next multiple of `BREATHE_BLOCK_INTERVAL` from StakeHub, so 00:00
UTC with the mainnet setting of one day), and the first breathe block at or after that moment starts
the schedule (`emissionStartBlock`). That breathe block pays nothing itself; the epoch that follows it
is the first one paid out. The two phases count from `emissionStartTime`, in seconds, so they do not
move if the block interval ever changes. `startEmission()` works once.

Only `emissionStarter` may call it. It is `EMISSION_STARTER_INIT` at genesis, set by the generator
to `DEFAULT_EMISSION_STARTER` in `scripts/generate.py` for mainnet and testnet and to
`--dev-emission-starter` for dev. Governance can move the right to another address afterwards with
the `emissionStarter` parameter, the usual way (GovHub `updateParam`, a 20-byte address), which is
the recovery path if the key is ever lost, since genesis cannot be redone.

Governance can change the two yields and the target stake through the same route, anywhere up to
their genesis values and never past them:

| Parameter             | Genesis                  | Accepted range              |
|-----------------------|--------------------------|-----------------------------|
| `emissionAprPhaseOne` | `750` (7.5%)             | 1 to 750                    |
| `emissionAprPhaseTwo` | `400` (4%)               | 1 to 400                    |
| `emissionTargetStake` | 30,000,000,000 L2P       | 1 L2P to 30,000,000,000 L2P |

| Call                   | Returns                                                                  |
|------------------------|--------------------------------------------------------------------------|
| `emissionStarter()`    | the address that may call `startEmission()`                              |
| `emissionStartTime()`  | the epoch boundary the schedule starts at, `0` until `startEmission()`   |
| `emissionStartBlock()` | the breathe block that started the schedule, `0` until then              |
| `emissionLastTime()`   | the end of the last period settled, paid out or not: it also moves on a day without stake |
| `emissionPoolRemaining()` | what is left in the pool                                              |
| `totalEmitted()`       | what has been paid out so far                                            |

```shell script
# has it been scheduled, and for when?
cast call 0x0000000000000000000000000000000000001000 "emissionStartTime()(uint256)" --rpc-url $RPC_L2P

# schedule it for the next epoch (emission starter only, once)
cast send 0x0000000000000000000000000000000000001000 "startEmission()" --private-key $STARTER_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 0.1gwei --gas-price 0.1gwei
```

Tests: `forge test --fork-url $RPC_L2P --match-path test/EmissionSchedule.t.sol`.

## The team vesting contract

The team allocation, 15,000,000,000 L2P, is held by `contracts/L2PVesting.sol` at
`0x0000000000000000000000000000000000003002`, not by the team. Nothing is released in the first year.
At the first anniversary of the start a quarter becomes available, and the rest vests linearly, per
second, until the fourth anniversary. `release()` can be called by anyone and always pays the
beneficiary; while nothing is releasable it does nothing. The beneficiary and the schedule cannot be changed, and nothing can be revoked. The
contract cannot stake, so the coins in it carry no voting power until they are released.

No constructor runs in genesis, so `scripts/generate-genesis.js` fills the template with the balance
and the schedule and writes them straight into storage, the same way the presale owner is written:

| Slot | Field           | Value in genesis                                                         |
|------|-----------------|--------------------------------------------------------------------------|
| 0    | `beneficiary`   | `DEFAULT_TEAM_VESTING_BENEFICIARY` in `scripts/generate.py`, `0x5Cf2…522d`; `--dev-team-vesting-beneficiary` for dev |
| 1    | `start`         | the `timestamp` of the genesis block, read from the template by `scripts/generate-genesis.js` |
| 2    | `cliffDuration` | `TEAM_VESTING_CLIFF` in `scripts/generate-genesis.js`, 365 days          |
| 3    | `duration`      | `TEAM_VESTING_DURATION` in `scripts/generate-genesis.js`, 4 × 365 days   |

The balance is `TEAM_VESTING_AMOUNT` in the same file. The generator also adds up every balance it
writes and refuses to write a genesis that does not come to exactly `TOTAL_SUPPLY` (95 billion L2P).

Advisors are paid through the same contract, deployed per advisor with the constructor
(`beneficiary`, `start`, `cliffDuration`, `duration`) and funded from the advisors allocation with a
plain transfer. Coins added later vest on the same schedule as if they had been there from the start.

```shell script
# what can be released right now, and release it to the team
cast call 0x0000000000000000000000000000000000003002 "releasable()(uint256)" --rpc-url $RPC_L2P
cast send 0x0000000000000000000000000000000000003002 "release()" --private-key $ANY_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 0.1gwei --gas-price 0.1gwei
```

Tests: `forge test --match-path test/L2PVesting.t.sol`, and `test/GenesisPredeploys.t.sol` for the
copy in genesis. The ABI is in `abi/l2pvesting.abi`.

## Other predeploys

Besides the system contracts, genesis places a few general-purpose contracts, so that nothing has to
be bootstrapped with keyless or per-chain-signed transactions after launch.

| Contract                         | Address                                      | Source                         |
|----------------------------------|----------------------------------------------|--------------------------------|
| WL2P (wrapped L2P)               | `0x0000000000000000000000000000000000003001` | `contracts/WL2P.sol`, compiled |
| Team vesting                     | `0x0000000000000000000000000000000000003002` | `contracts/L2PVesting.sol`, compiled, see above |
| Multicall3                       | `0xcA11bde05977b3631167028862bE2a173976CA11` | runtime code in the template   |
| CreateX                          | `0xba5Ed099633D3B313e4D5F7bdc1305d3c28ba5Ed` | runtime code in the template   |
| Deterministic deployment proxy   | `0x4e59b44847b379578588920cA78FbF26c0B4956C` | runtime code in the template   |
| Safe singleton factory           | `0x914d7Fec6aaC8cd542e72Bca78B30650d45643d7` | runtime code in the template   |
| ERC-1820 registry                | `0x1820a4B7618BdE71Dce8cdc73aAB6C95905faD24` | runtime code in the template   |
| ImmutableCreate2Factory          | `0x0000000000FFe8B47B3e2130213B802212439497` | runtime code in the template   |

- **WL2P** is the WETH9 source verified on Ethereum mainnet (`0xC02aaA39…6Cc2`, solc 0.4.19) with
  only the contract name, `name` and `symbol` changed. Its `name`, `symbol` and `decimals` live in
  storage slots 0, 1 and 2, so the template writes those slots; without them the token would have
  an empty name and 0 decimals.
- **CreateX**, the **deterministic deployment proxy** (Arachnid's, the default CREATE2 deployer of
  Foundry and the route for Permit2 and the ERC-4337 EntryPoint), the **Safe singleton factory**, the
  **ERC-1820 registry** (interface registry used by ERC-777 tokens) and the **ImmutableCreate2Factory**
  (0age's, the route for OpenSea's Seaport and ConduitController) carry no chain-specific immutables
  and start with empty storage. Their runtime code is copied verbatim from Ethereum and is
  identical on Ethereum, BSC, Polygon, Arbitrum, Base and Optimism. The deterministic deployment
  proxy and the Safe singleton factory are the same code at different addresses.
- The ERC-1820 registry and the ImmutableCreate2Factory are normally bootstrapped with pre-EIP-155
  keyless transactions, which L2P nodes reject over RPC unless started with
  `--rpc.allow-unprotected-txs`. Genesis avoids that.
- With these in place, Permit2, the ERC-4337 EntryPoint, the Safe contracts, Seaport 1.6 and the
  ConduitController can be deployed to their canonical addresses with ordinary transactions, and
  `l2p-swap` deploys through CreateX like on every other chain. Seaport itself does not belong in
  genesis: it keeps the chain id and EIP-712 domain separator in immutables, so its runtime code
  differs per chain.

`test/GenesisPredeploys.t.sol` loads these accounts from `genesis.json`, `genesis-testnet.json` and
`genesis-dev.json` exactly as written there, compares the code hashes, and exercises them: WL2P
deposit, transfer and withdraw, a CREATE2 deployment through each factory, and registering an
interface implementer and manager in the ERC-1820 registry. It also checks that the balances in each
file add up to exactly 95,000,000,000 L2P, with 20 billion in the emission pool, and runs the team
vesting contract from its genesis storage through the cliff to the end. Regenerate the genesis files before
running it, with `poetry run python -m scripts.generate recover` after each network.

## How to deploy ENS and the .l2p TLD

This walks from a clean checkout to a working `.l2p` registrar that anyone can register names on.
Work through the steps in order. Every step says what you should see before you move on.

|                       |                                              |
|-----------------------|----------------------------------------------|
| ENSRegistry (genesis) | `0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e`  |
| Run as                | `0x1B272dC2635CFBE67116434CdBfD7525f8F5196F` |
| Gas needed            | about 0.02 L2P                               |
| Time                  | about 45 minutes                             |

The `ENSRegistry` is placed in genesis, with the root node (`0x0`) owned by the address passed as
`--ensRegistryOwner`. Everything else is deployed as regular transactions by
`foundry-script/DeployENS.s.sol`, which must be run from that same root-owning account.

The ENS sources under `contracts/ens/` are vendored from
[ens-contracts](https://github.com/ensdomains/ens-contracts) v1.7.0. Two files are not upstream:

- `ethregistrar/L2PRegistrarController.sol` is `ETHRegistrarController.sol` with the hardcoded
  `.eth` TLD replaced by `.l2p` (`L2P_NODE` = `namehash("l2p")` and the reverse-record suffix).
  Upstream hardcodes the TLD, so a copy is unavoidable; keep the diff to those lines so it stays
  easy to rebase.
- `ethregistrar/L2PUsdOracle.sol` is the `AggregatorInterface` that upstream's `StablePriceOracle`
  divides its USD prices by. On Ethereum that is a Chainlink ETH/USD feed, which this chain does not
  have, so this one holds the USD price of L2P as a plain value that only its owner can change.
  Upstream's `DummyOracle` is not vendored, because its price setter is unauthenticated.

`NameWrapper` is deliberately not deployed: it hardcodes `.eth` in more places and the v1.7
controller talks to `BaseRegistrarImplementation` directly.

### Phase 1 — Preparation

Everything in this phase happens on your own machine. Nothing reaches a chain yet, so there is
nothing here you can break.

**Step 1. Check your tooling.** You need Foundry (`forge` and `cast`), Node, and `anvil`, which
ships with Foundry.

```shell script
forge --version
cast --version
node --version
```

You should see forge 1.8.1 or newer (CI pins 1.8.1) and node v18 or newer. If Foundry is missing,
install it with `curl -L https://foundry.paradigm.xyz | bash` followed by `foundryup`.

**Step 2. Go to the repo and install the dependencies.** Every command from here on runs from this
directory.

```shell script
cd ~/Git/l2p-genesis-contract
npm install
```

If `lib/forge-std` is not there, also run `forge install --no-git foundry-rs/forge-std@v1.16.2`.

**Step 3. Compile the contracts.**

```shell script
forge build
```

You should see `Compiler run successful`. Warnings about `modifier-used-only-once` and about
contracts exceeding the EIP-170 limit belong there: those are the existing genesis system contracts,
not the ENS contracts.

**Step 4. Run the tests.** These build the whole ENS stack and register a name, so if they pass, the
wiring is right.

```shell script
forge test --match-path test/ENSDeployment.t.sol
```

You should see `Suite result: ok. 18 passed; 0 failed; 0 skipped`.

Stop here if even one test fails. Do not move on to a real chain; find out why first.

### Phase 2 — Dress rehearsal

You run the real deployment against a throwaway copy of your chain first. That copy boots from the
same `genesis.json`, so whatever works here will work for real. If it goes wrong, close the window
and start over.

**Step 5. Start a local copy of the chain.** This window keeps running, so open a **second terminal**
for the steps after it.

```shell script
anvil --init genesis.json --chain-id 12216 --auto-impersonate
```

You should see `Listening on 127.0.0.1:8545`.

**Step 6. Check that the registry from genesis is there.** The ENSRegistry should already be in
genesis, with your address owning the root node.

```shell script
cast call 0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e \
  "owner(bytes32)(address)" \
  0x0000000000000000000000000000000000000000000000000000000000000000 \
  --rpc-url http://127.0.0.1:8545
```

You should see `0x1B272dC2635CFBE67116434CdBfD7525f8F5196F`. If you get `0x0000…0000`, the registry
was not written into genesis correctly; do not continue, check the genesis first.

**Step 7. Deploy the contracts locally.** Locally you do not need the private key: `--unlocked` makes
anvil pretend you have it. On the real chain you will use the key.

```shell script
forge script DeployENS \
  --rpc-url http://127.0.0.1:8545 \
  --broadcast --unlocked \
  --sender 0x1B272dC2635CFBE67116434CdBfD7525f8F5196F
```

You should see the list of deployed addresses, ending in
`ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.`

**Step 8. Stop the rehearsal.** Go to the first terminal and press `Ctrl+C`. The local copy
disappears, which is the point. If step 7 worked, the deployment on the real chain will work too.

### Phase 3 — Deploying for real

From here on, transactions go to the real chain. Read each step through before running it.

**Step 9. Set up your environment.** Create a `.env` in the repo root. It is in `.gitignore`, so it
will not end up in git.

```shell script
RPC_L2P=https://your-rpc-endpoint
DEPLOYER_PRIVATE_KEY=the-key-for-0x1B27...196F
```

The `0x` prefix is allowed but not required; the script accepts both. You do not need to
`source .env` either, because forge reads `.env` from the project root itself.

This is the key that owns the ENS root node. Do not paste it anywhere else, and do not commit it.

**Step 10. Check chain, key, balance and gas price.** Four checks that stop you from deploying to the
wrong chain or with the wrong key.

```shell script
cast chain-id --rpc-url $RPC_L2P
cast wallet address --private-key $DEPLOYER_PRIVATE_KEY
cast balance --ether \
  $(cast wallet address --private-key $DEPLOYER_PRIVATE_KEY) \
  --rpc-url $RPC_L2P
cast gas-price --rpc-url $RPC_L2P
```

You should see `12216`, then `0x1B272dC2635CFBE67116434CdBfD7525f8F5196F`, then a balance of at
least 0.1, then `100000000`.

That last value is the chain's minimum gas price (0.1 gwei), and it is why steps 11 and 12 pass a gas
price explicitly. A different chain id means the wrong RPC; a different address means the wrong key.
In both cases: stop and fix it.

**Step 11. Dry run without broadcasting.** Without `--broadcast`, Foundry simulates everything against
the real chain but sends nothing. This is your last safe moment.

```shell script
forge script DeployENS --rpc-url $RPC_L2P \
  --priority-gas-price 1gwei --with-gas-price 1gwei
```

You should see the full list of addresses and, at the bottom,
`SIMULATION COMPLETE. To broadcast these transactions, add --broadcast`.

**Step 12. Deploy.** The same command with `--broadcast`. This takes a few minutes.

```shell script
forge script DeployENS --rpc-url $RPC_L2P --broadcast \
  --priority-gas-price 1gwei --with-gas-price 1gwei
```

You should see `ONCHAIN EXECUTION COMPLETE & SUCCESSFUL.`

The two gas flags are not optional on this chain. It reports a zero base fee, so Foundry's own
estimate comes out at 1 wei, while the chain demands at least 0.1 gwei. Without the flags every
transaction is rejected with `transaction gas price below minimum`, and nothing is sent.

You do this once. Running the script again stops immediately with
`sending as … but the ENS root node is owned by …`. That is not a bug but the safeguard: the root
node has been handed to the Root contract by then. It is also how you can tell the deployment has
already run.

**Step 13. Record the addresses.** Take them from the output of step 12. You need them for the checks
below, and for wallets and block explorers.

| Contract                  | Address | What it is for                |
|---------------------------|---------|-------------------------------|
| `Root`                    |         | Manages the TLDs              |
| `BaseRegistrar`           |         | The `.l2p` names as NFTs      |
| `ReverseRegistrar`        |         | Address to name               |
| `DefaultReverseRegistrar` |         | Reverse across all chains     |
| `L2PUsdOracle`            |         | The L2P/USD rate, adjustable  |
| `PriceOracle`             |         | Prices in USD, paid in L2P    |
| `L2PRegistrarController`  |         | Where people register         |
| `PublicResolver`          |         | Addresses and text records    |
| `BatchGatewayProvider`    |         | CCIP-read gateways            |
| `UniversalResolver`       |         | What wallets call             |

The deployment also writes `broadcast/DeployENS.s.sol/12216/run-latest.json`, which holds every
transaction and address.

### Phase 4 — Verifying

The script already verifies itself at the end, but these two checks confirm it independently.

**Step 14. Is the `.l2p` TLD owned by the registrar?** The long number is the namehash of `l2p`; it is
fixed and never changes.

```shell script
cast call 0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e \
  "owner(bytes32)(address)" \
  0x81416bb7c03bc54e8597f6c932543fcd87e0649cd943cb29f71df95a7487f431 \
  --rpc-url $RPC_L2P
```

You should see the BaseRegistrar address from step 13.

**Step 15. Are the prices right?**

```shell script
export CTRL=0x...your-controller...

cast call $CTRL "rentPrice(string,uint256)((uint256,uint256))" \
  l2protocol 31536000 --rpc-url $RPC_L2P
```

You should see `(49999999999740480000000, 0)`: 50,000 L2P for a year with no premium, which is $5 at
the default rate of $0.0001 per L2P. The last digits are rounding, see "Settings you can pass".

If the rate on your `.env` differs from the default, check it against the oracle:

```shell script
cast call $(cast call $CTRL "prices()(address)" --rpc-url $RPC_L2P) \
  "usdOracle()(address)" --rpc-url $RPC_L2P
```

That gives the `L2PUsdOracle` address, and `latestAnswer()` on it returns the rate.

### Phase 5 — Registering the first name

Registering takes two moves: first a sealed commitment, then the registration itself. That stops
someone from taking your name while your transaction is in flight. At least 60 seconds sit between
the two.

**Step 16. Prepare the registration data.** This block describes one registration. `SECRET` can be any
value, but it must stay exactly the same in steps 17 and 19.

```shell script
# fill in these four yourself
export CTRL=0x...controller...
export RESOLVER=0x...publicresolver...
export ME=0x1B272dC2635CFBE67116434CdBfD7525f8F5196F
export LABEL=l2protocol

export SECRET=$(cast keccak "something-only-you-know")
export ZERO=0x0000000000000000000000000000000000000000000000000000000000000000
export REG="($LABEL,$ME,31536000,$SECRET,$RESOLVER,[],0,$ZERO)"
```

`31536000` is one year in seconds. Labels shorter than 3 characters are rejected.

**Step 17. Record your commitment.**

```shell script
export SIG="(string,address,uint256,bytes32,address,bytes[],uint8,bytes32)"

export COMMITMENT=$(cast call $CTRL \
  "makeCommitment($SIG)(bytes32)" "$REG" --rpc-url $RPC_L2P)

cast send $CTRL "commit(bytes32)" $COMMITMENT \
  --private-key $DEPLOYER_PRIVATE_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 1gwei --gas-price 1gwei
```

You should see `status 1 (success)`.

**Step 18. Wait at least 60 seconds.** Literally wait. Registering too early gives
`CommitmentTooNew`.

```shell script
sleep 70
```

After that you have 24 hours. Past that the commitment expires and you start again at step 17 with a
new `SECRET`.

**Step 19. Register the name.** You read the price from the controller and send it along in the same
transaction.

```shell script
export PRICE=$(cast call $CTRL \
  "rentPrice(string,uint256)((uint256,uint256))" \
  $LABEL 31536000 --rpc-url $RPC_L2P \
  | tr -d '()' | cut -d, -f1 | awk '{print $1}')

cast send $CTRL "register($SIG)" "$REG" --value $PRICE \
  --private-key $DEPLOYER_PRIVATE_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 1gwei --gas-price 1gwei
```

You should see `status 1 (success)`. Confirm the result:

```shell script
cast call 0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e \
  "owner(bytes32)(address)" \
  $(cast namehash $LABEL.l2p) --rpc-url $RPC_L2P
```

That returns your address.

Reverse resolution additionally requires the forward record to point back at the same address,
otherwise the UniversalResolver reverts with `ReverseAddressMismatch`.

### If something goes wrong

| Message | What is happening | What to do |
|---|---|---|
| `transaction gas price below minimum` | Foundry offered a lower gas price than the chain accepts. | Add `--priority-gas-price 1gwei --with-gas-price 1gwei` to `forge script`, or `--priority-gas-price 1gwei --gas-price 1gwei` to `cast send`. Nothing was sent, so just run it again. |
| `sending as 0x1804c8Ab… but the ENS root node is owned by …` | Forge did not see your key and is using its own test address. | Check that `DEPLOYER_PRIVATE_KEY` is in `.env` in the project root. Forge reads that file itself; `source` is not needed. |
| `sending as <your address> but the ENS root node is owned by 0x…` | The deployment already ran, or you are using the key of a different address. | The message names the real owner. If that is a contract with code, the deployment has already happened. |
| `CommitmentTooNew` | You registered within 60 seconds of your commit. | Wait and retry step 19. Your commitment stays valid. |
| `UnexpiredCommitmentExists` | You already have a commitment with exactly this `SECRET` and label. | Go straight to step 19, or start over with a different `SECRET`. |
| `CommitmentTooOld` | Your commitment is more than 24 hours old. | Make a new `SECRET` and go back to step 17. |
| `NameNotAvailable` | The name is taken, or shorter than 3 characters. | Pick another name. |
| `InsufficientValue` | You sent too little L2P. | Read the price again; an expired name carries a premium on top. |
| `ReverseAddressMismatch` | You set a reverse record, but the name points at a different address. | Set `setAddr` to the same address first. ENS requires the round trip to match. |
| `Compiler run failed` | Dependencies are missing. | Run `npm install`, and `forge install` from step 2 if needed. |

### Settings you can pass

All optional; without them the script uses the defaults. Put them in `.env` before step 12.

| Variable | Default | Meaning |
|---|---|---|
| `ENS_REGISTRY` | `0x0000…2e1e` | The registry from genesis |
| `ENS_OWNER` | the deployer | Receives ownership of every contract at the end, the `L2PUsdOracle` included |
| `ENS_ORACLE_UPDATER` | `0x4c7E…370D` on mainnet, the deployer elsewhere | The key that keeps the L2P/USD rate current, within the oracle's limits |
| `L2P_USD_MIN_E8` | `L2P_USD_PRICE_E8 / 100` | Lowest rate the oracle accepts until its owner moves the bounds |
| `L2P_USD_MAX_E8` | `L2P_USD_PRICE_E8 * 100` | Highest rate the oracle accepts until its owner moves the bounds |
| `L2P_USD_PRICE_E8` | `10000` | USD price of one L2P, times 1e8 (`10000` is $0.0001) |
| `RENT_USD_3_LETTER` | `640` | Yearly price for 3-character names, in whole USD |
| `RENT_USD_4_LETTER` | `160` | Yearly price for 4-character names, in whole USD |
| `RENT_USD_5_LETTER` | `5` | Yearly price for names of 5 characters and up, in whole USD |
| `MIN_COMMITMENT_AGE` | `60` | Seconds between `commit` and `register` |
| `MAX_COMMITMENT_AGE` | `86400` | Seconds after which a commitment expires |
| `START_PREMIUM_USD` | `100000000` | Starting premium of the expiry auction, in whole USD |
| `PREMIUM_TOTAL_DAYS` | `21` | Days over which that premium decays to zero |
| `BATCH_GATEWAY_URLS` | empty | Comma-separated CCIP-read gateways for the UniversalResolver |

Prices are set in USD and paid in L2P, converted at the rate held by the `L2PUsdOracle`. That keeps
the price of a name stable in what people actually reason in: if L2P goes up tenfold, a name still
costs $5, not $50, and if it drops tenfold, names do not become free. The USD amounts are upstream
ENS's own defaults for `.eth`, and the two- and one-character prices are left at zero because the
controller does not accept labels under three characters anyway.

The rate is not read from an external feed, which this chain does not have and which could be
manipulated if it did. It is a value set on-chain, with 8 decimals the way Chainlink feeds report
it: `10000` is $0.0001 per L2P, `100000000` is $1.00. It is updated as the market price moves; the
plan is every hour.

Two keys may set it. The owner is `ENS_OWNER`, the offline key that owns the other ENS contracts too.
It can set any rate within the bounds, move the bounds with `setBounds`, and appoint or remove the
updater with `setUpdater`. The updater is the key that keeps the rate current: `ENS_ORACLE_UPDATER`,
which defaults to `0x4c7E113666b776298246B7208a6564E251Bb370D` on mainnet and to the deployer on any
other chain. It signs every hour, so it sits on a server, and it is held to two limits: the rate has
to stay within `minAnswer` and `maxAnswer`, and within each `UPDATE_WINDOW` (one day) it may end up at
most at double or half of the rate the window began with (`windowStartAnswer`), however many updates
it sends. A leaked updater key therefore needs about a week to move the rate a hundredfold and can
never pass the bounds, so it cannot make names free, and the owner removes it with `setUpdater` long
before then. It cannot touch the bounds, the ownership or any other ENS contract. When the market
moves more than that in a day, the owner sets the rate itself, which also starts a new window from
that rate.
The bounds start at a hundredth and a hundred times the initial rate (`L2P_USD_MIN_E8`,
`L2P_USD_MAX_E8`); the owner moves them when the market leaves that range. Neither key is meant to be
governance: the governor can only call GovHub, and the oracle has no `updateParam`, so a rate handed
to the timelock could never move again. The updater only needs gas: hourly updates cost well under
one L2P a year.

`_verify` at the end of `DeployENS` checks every handover: that `ENS_OWNER` owns the Root, both
registrars, the default reverse registrar, the controller, the oracle and the reverse node, is a Root
controller, and that the oracle's updater is `ENS_ORACLE_UPDATER`.

```shell script
export ORACLE=0x...your-L2PUsdOracle...

# L2P now trades at $0.00025
cast send $ORACLE "setLatestAnswer(int256)" 25000 \
  --private-key $ORACLE_UPDATER_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 1gwei --gas-price 1gwei
```

The change takes effect from the next block on, with nothing else to update. A registration pays
the price of the block it lands in: if the rate moved between quoting and landing, the controller
refunds what was sent too much, or reverts with `InsufficientValue` when it was too little. Zero
and negative values are refused, because the price oracle divides by this number.

A shorter or longer registration is charged pro rata. Upstream stores prices per second and rounds
down, so a year costs a few ten-billionths under the listed amount rather than exactly the amount,
which is why step 15 shows `49999999999740480000000` and not a round number.

Names that expire become cheaper over time rather than being claimable instantly: for
`PREMIUM_TOTAL_DAYS` after the 90-day grace period, a name carries a premium that starts at
`START_PREMIUM_USD` and halves each day down to zero. The default is upstream's, and it is high on
purpose: the first days make sniping pointless, and the auction that matters is the last ten days,
when the premium falls from about $100,000 to nothing.

The USD prices themselves and the controller's reference to the price oracle are immutable, which
is how upstream ENS works. Changing the USD prices therefore means deploying a new
`ExponentialPremiumPriceOracle` (pointing at the same `L2PUsdOracle`) and a new
`L2PRegistrarController`, then calling `addController` on the base registrar for the new one and
`removeController` for the old. Changing the L2P/USD rate never needs that.

### Where the L2P goes

Registration and renewal fees stay in the `L2PRegistrarController`, and its `withdraw()` sends the
whole balance to the controller's owner. Anyone can call it. Fees therefore go to the treasury, not
to a burn: the owner is `ENS_OWNER`, so the name service is revenue for the treasury that key
belongs to. This is upstream's behaviour and involves no changes to the controller. Do not hand the
controller, or any other ENS contract, to the timelock: the governor can only call GovHub, so the fees
and every ENS admin right would be stranded there for good.

```shell script
cast send $CTRL "withdraw()" --private-key $DEPLOYER_PRIVATE_KEY --rpc-url $RPC_L2P \
  --priority-gas-price 1gwei --gas-price 1gwei
```

If the fees should be burnt instead, that is a one-line change in `withdraw()` to send to
`address(0)` or the burn address, but it has to be made before deployment: the controller is not
upgradeable.

### Fixed values

These never change and can be filled in anywhere with confidence.

| What | Value |
|---|---|
| ENSRegistry | `0x00000000000C2E074eC69A0dFb2997BA6C7d2e1e` |
| Root node owner | `0x1B272dC2635CFBE67116434CdBfD7525f8F5196F` |
| namehash `l2p` | `0x81416bb7c03bc54e8597f6c932543fcd87e0649cd943cb29f71df95a7487f431` |
| labelhash `l2p` | `0xb267707bcf4448b9c88ae0b1ba8a5c7257a3b7a87148716c4a5119da716d666b` |
| chainId | `12216` |
| Grace period after expiry | 90 days |

### Tests

```shell script
forge test --match-path test/ENSDeployment.t.sol
```

These run against a fresh registry, no fork needed. They drive the deploy script's own steps, so
the tested wiring is the deployed wiring.

## update ABI files

```bash
forge inspect {{contract}} abi > abi/{{contract}}.abi
```

## How to update contract interface for test

```shell script
// get metadata
forge build

// generate interface
cast interface ${workspace}/out/{contract_name}.sol/${contract_name}.json -p ^0.8.0 -n ${contract_name} > ${workspace}/test/utils/interface/I${contract_name}.sol
```

## License

The library is licensed under the [Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0),
also included in our repository in the [LICENSE](LICENSE) file.
