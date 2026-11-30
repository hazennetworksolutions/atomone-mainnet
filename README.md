<div align="center">

# ⚛️ AtomOne Mainnet Full Node & Validator Setup Guide

**A complete guide to running an AtomOne mainnet full node and registering as a validator**  
*System preparation, binary installation, Cosmovisor setup, snapshot or state sync, and validator creation — step by step.*

[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04+-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![AtomOne](https://img.shields.io/badge/AtomOne-Mainnet-6B7CFF?style=flat-square)](https://atom.one)
[![Version](https://img.shields.io/badge/Node%20Version-v4.1.0-brightgreen?style=flat-square)](https://github.com/atomone-hub/atomone/releases/tag/v4.1.0)
[![Chain ID](https://img.shields.io/badge/Chain%20ID-atomone--1-blue?style=flat-square)](https://docs.atom.one)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](LICENSE)

[hazennetworksolutions.com](https://hazennetworksolutions.com)

</div>

---

> **Network:** AtomOne Mainnet (Chain ID: atomone-1)  
> **Version:** v4.1.0  
> **Last Updated:** November 2026

---

## Table of Contents

- [Hardware Requirements](#hardware-requirements)
- [Network Endpoints](#network-endpoints)
- [Step 1 — System Verification](#step-1--system-verification)
- [Step 2 — System Update and Dependencies](#step-2--system-update-and-dependencies)
- [Step 3 — Install Go](#step-3--install-go)
- [Step 4 — Download and Build Binary](#step-4--download-and-build-binary)
- [Step 5 — Install Cosmovisor](#step-5--install-cosmovisor)
- [Step 6 — Create Systemd Service](#step-6--create-systemd-service)
- [Step 7 — Initialize the Node](#step-7--initialize-the-node)
- [Step 8 — Download Genesis and Addrbook](#step-8--download-genesis-and-addrbook)
- [Step 9 — Configure Ports, Gas Prices and Pruning](#step-9--configure-ports-gas-prices-and-pruning)
- [Step 10 — Configure Seeds and Peers](#step-10--configure-seeds-and-peers)
- [Step 11 — Sync the Node](#step-11--sync-the-node)
- [Step 12 — Start the Node](#step-12--start-the-node)
- [Step 13 — Create a Wallet](#step-13--create-a-wallet)
- [Step 14 — Register as a Validator](#step-14--register-as-a-validator)
- [Monitoring the Node](#monitoring-the-node)
- [Useful Commands](#useful-commands)
- [Staying Updated](#staying-updated)

---

## Hardware Requirements

| Component | Minimum | Recommended |
|---|---|---|
| Operating System | Ubuntu 22.04+ | Ubuntu 24.04 |
| CPU | 4 cores | 8 cores |
| RAM | 16 GB | 32 GB |
| Disk | 500 GB NVMe SSD | 2 TB NVMe SSD |
| Network | 100 Mbps | 1 Gbps |

> ⚠️ Disk usage grows over time. Plan for long-term storage growth if running an archival node.

---

## Network Endpoints

Public endpoints operated by HazenNetworkSolutions:

| Type | Endpoint |
|---|---|
| RPC | `https://atomone-mainnet-rpc.hazennetworksolutions.com` |
| REST API | `https://atomone-mainnet-api.hazennetworksolutions.com` |
| gRPC | `atomone-mainnet-grpc.hazennetworksolutions.com:443` |
| WebSocket | `wss://atomone-mainnet-rpc.hazennetworksolutions.com/websocket` |
| Seed | `000ed3c4e4246ced484feafa28bf13be5b5b7605@atomone-mainnet-seed.hazennetworksolutions.com:27666` |
| Peer | `477865a63ed04b5afed717b48a08501da6609a6c@atomone-mainnet-peer.hazennetworksolutions.com:27656` |
| Snapshot | https://server-3.hazennetworksolutions.com/atomone-mainnet/ (pruned, daily) |
| State Sync | `https://atomone-mainnet-rpc.hazennetworksolutions.com:443` |
| Address Book | https://server-3.hazennetworksolutions.com/atomone-mainnet/addrbook.json |
| Explorer | https://explorer.hazennetworksolutions.com/atomone-mainnet/ |
| GitHub | https://github.com/atomone-hub/atomone |

---

## Step 1 — System Verification

After SSH-ing into your server, verify the system meets requirements:

```bash
lsb_release -a          # Should be Ubuntu 22.04 or higher
uname -r                # Kernel version
lscpu | grep -E "Model name|CPU\(s\)|Thread|Socket|Core"
free -h                 # Minimum 16 GB RAM
df -h                   # Minimum 500 GB free disk
```

---

## Step 2 — System Update and Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git wget htop tmux build-essential jq make zstd gcc unzip
```

---

## Step 3 — Install Go

AtomOne v4.1.0 requires **Go 1.26.4**. `make build` compares the installed Go version with `go.mod` and stops if they are not exactly the same:

```bash
cd $HOME
VER="1.26.4"
wget "https://golang.org/dl/go$VER.linux-amd64.tar.gz"
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf "go$VER.linux-amd64.tar.gz"
rm "go$VER.linux-amd64.tar.gz"

echo "export PATH=\$PATH:/usr/local/go/bin:\$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
[ ! -d ~/go/bin ] && mkdir -p ~/go/bin
```

Verify the installation:

```bash
go version
```

Expected output: `go version go1.26.4 linux/amd64`

---

## Step 4 — Download and Build Binary

```bash
cd $HOME
rm -rf atomone
git clone https://github.com/atomone-hub/atomone
cd atomone
git checkout v4.1.0
make build

mkdir -p $HOME/.atomone/cosmovisor/upgrades/v4/bin
mv build/atomoned $HOME/.atomone/cosmovisor/upgrades/v4/bin/
rm -rf build

ln -sfn $HOME/.atomone/cosmovisor/upgrades/v4 $HOME/.atomone/cosmovisor/current
sudo ln -sfn $HOME/.atomone/cosmovisor/current/bin/atomoned /usr/local/bin/atomoned
```

> The binary goes into `cosmovisor/upgrades/v4` (the name of the latest on-chain upgrade) instead of `genesis`, because the node starts from a recent snapshot (Step 11) and Cosmovisor must already be on that upgrade.

Verify:

```bash
atomoned version
```

Expected output: `v4.1.0`

> **Alternatively**, download the pre-built binary and verify its checksum:
> ```bash
> cd $HOME
> wget https://github.com/atomone-hub/atomone/releases/download/v4.1.0/atomoned-v4.1.0-linux-amd64
> wget https://github.com/atomone-hub/atomone/releases/download/v4.1.0/SHA256SUMS-v4.1.0.txt
> sha256sum --ignore-missing -c SHA256SUMS-v4.1.0.txt   # must print: OK
> chmod +x atomoned-v4.1.0-linux-amd64
> mkdir -p $HOME/.atomone/cosmovisor/upgrades/v4/bin
> mv atomoned-v4.1.0-linux-amd64 $HOME/.atomone/cosmovisor/upgrades/v4/bin/atomoned
> rm SHA256SUMS-v4.1.0.txt
> ln -sfn $HOME/.atomone/cosmovisor/upgrades/v4 $HOME/.atomone/cosmovisor/current
> sudo ln -sfn $HOME/.atomone/cosmovisor/current/bin/atomoned /usr/local/bin/atomoned
> ```

---

## Step 5 — Install Cosmovisor

Cosmovisor handles automatic binary upgrades:

```bash
go install cosmossdk.io/tools/cosmovisor/cmd/cosmovisor@v1.6.0
```

Verify:

```bash
cosmovisor version
```

---

## Step 6 — Create Systemd Service

Set your moniker and port prefix before creating the service:

```bash
MONIKER="YOUR_MONIKER"
PORT="26"   # Default is 26. Change to avoid conflicts (e.g. 27, 28...)
```

Create the service file:

```bash
sudo tee /etc/systemd/system/atomoned.service > /dev/null << EOF
[Unit]
Description=AtomOne Node Service
After=network-online.target

[Service]
User=$USER
ExecStart=$(which cosmovisor) run start --home $HOME/.atomone
Restart=on-failure
RestartSec=10
LimitNOFILE=65535
Environment="DAEMON_HOME=$HOME/.atomone"
Environment="DAEMON_NAME=atomoned"
Environment="UNSAFE_SKIP_BACKUP=true"
Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin:$HOME/.atomone/cosmovisor/current/bin"

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable atomoned
```

---

## Step 7 — Initialize the Node

```bash
atomoned config set client chain-id atomone-1
atomoned config set client keyring-backend os
atomoned config set client node tcp://localhost:${PORT}657

atomoned init $MONIKER --chain-id atomone-1
```

Set environment variables permanently:

```bash
echo "export MONIKER=$MONIKER" >> $HOME/.bash_profile
echo "export ATOMONE_CHAIN_ID=\"atomone-1\"" >> $HOME/.bash_profile
echo "export ATOMONE_PORT=$PORT" >> $HOME/.bash_profile
source $HOME/.bash_profile
```

---

## Step 8 — Download Genesis and Addrbook

```bash
wget -O $HOME/.atomone/config/genesis.json \
  https://atomone.fra1.digitaloceanspaces.com/atomone-1/genesis.json

wget -O $HOME/.atomone/config/addrbook.json \
  https://server-3.hazennetworksolutions.com/atomone-mainnet/addrbook.json
```

> The address book is exported every hour from the HazenNetworkSolutions AtomOne RPC node.

Verify genesis checksum:

```bash
sha256sum $HOME/.atomone/config/genesis.json
```

---

## Step 9 — Configure Ports, Gas Prices and Pruning

### Custom Ports

If you changed the default port prefix, apply it here:

```bash
sed -i.bak -e "s%:1317%:${ATOMONE_PORT}317%g;
s%:8080%:${ATOMONE_PORT}080%g;
s%:9090%:${ATOMONE_PORT}090%g;
s%:9091%:${ATOMONE_PORT}091%g" $HOME/.atomone/config/app.toml

sed -i.bak -e "s%:26658%:${ATOMONE_PORT}658%g;
s%:26657%:${ATOMONE_PORT}657%g;
s%:6060%:${ATOMONE_PORT}060%g;
s%:26656%:${ATOMONE_PORT}656%g;
s%^external_address = \"\"%external_address = \"$(wget -qO- eth0.me):${ATOMONE_PORT}656\"%;
s%:26660%:${ATOMONE_PORT}660%g" $HOME/.atomone/config/config.toml
```

### Gas Prices

```bash
sed -i 's|minimum-gas-prices =.*|minimum-gas-prices = "0.01uatone,0.01uphoton"|g' \
  $HOME/.atomone/config/app.toml
```

> Transaction fees on AtomOne are paid in **PHOTON** (`uphoton`). ATONE (`uatone`) is accepted as a fee only for `MsgMintPhoton`. The chain's `x/dynamicfee` module is enabled and sets the required gas price on-chain (minimum base price `0.01uphoton`), so this local value is only a fallback.

### Pruning

```bash
sed -i -e "s/^pruning *=.*/pruning = \"custom\"/" $HOME/.atomone/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \"100\"/" $HOME/.atomone/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \"19\"/" $HOME/.atomone/config/app.toml
```

### Enable Prometheus (optional)

```bash
sed -i -e "s/prometheus = false/prometheus = true/" $HOME/.atomone/config/config.toml
```

### Disable Indexer (saves disk space)

```bash
sed -i -e "s/^indexer *=.*/indexer = \"null\"/" $HOME/.atomone/config/config.toml
```

---

## Step 10 — Configure Seeds and Peers

```bash
SEEDS="000ed3c4e4246ced484feafa28bf13be5b5b7605@atomone-mainnet-seed.hazennetworksolutions.com:27666,8542cd7e6bf9d260fef543bc49e59be5a3fa9074@seed.publicnode.com:26656,f19d9e0f8d48119aa4cafde65de923ae2c29181a@atomone-mainnet-seed.itrocket.net:61656,258f523c96efde50d5fe0a9faeea8a3e83be22ca@seed.atomone-1.atomone.aviaone.com:10293,57e11247cd5c12420c37e68fe3157bc51ca84ca3@mainnet.seednode.citizenweb3.com:26756,08bc9afd0cac4ae6cf8f1877920b0cc7e58a6f42@seeds.tendermint.roomit.xyz:40011"
PEERS="477865a63ed04b5afed717b48a08501da6609a6c@atomone-mainnet-peer.hazennetworksolutions.com:27656,57e11247cd5c12420c37e68fe3157bc51ca84ca3@78.46.79.242:26756,eec666a28728bad46a31fd352cc61bc5998efc1d@116.202.156.139:26706,13745b16a6e037d9282c7d77980f05f20c4cbd41@mainnet-atomone.konsortech.xyz:12656,515ceece87f911801d53ebb873ac1cf7ead53f3e@rpc.atomone.indonode.net:30656,2633ca24776531e8c6a948a6a0d56a83bda02354@atomone-mainnet-peer.oshvank.xyz:55656,94341185b259fee57dad87ff6261d224e8c92fd9@195.201.160.23:15656,6ec1488c456256ad56946ccd4c5adb8c5c433f63@5.9.95.101:30656"

sed -i -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*seeds *=.*/seeds = \"$SEEDS\"/}" \
       -e "/^\[p2p\]/,/^\[/{s/^[[:space:]]*persistent_peers *=.*/persistent_peers = \"$PEERS\"/}" \
       $HOME/.atomone/config/config.toml
```

> The first seed and the first peer are run by HazenNetworkSolutions (the peer is the AtomOne RPC node that also serves state sync snapshots). The others are taken from the [Cosmos Chain Registry](https://github.com/cosmos/chain-registry) and [atomone-hub/networks](https://github.com/atomone-hub/networks/tree/master/atomone-1).

---

## Step 11 — Sync the Node

AtomOne has gone through several chain upgrades, so syncing from genesis means running every historical binary in turn (see [atomone-hub/networks](https://github.com/atomone-hub/networks/tree/master/atomone-1)). Instead, start from a recent snapshot or use state sync. Choose **one** of the options below.

> ⚠️ On an existing validator, stop the service first (`sudo systemctl stop atomoned`) and always keep your own `priv_validator_state.json` as shown in each option.

### Option A — HazenNetworkSolutions Snapshot (Recommended)

A pruned snapshot (~1.25 GB, `zstd`-compressed) is taken every day at 03:30 UTC from the HazenNetworkSolutions AtomOne RPC node, pruned with [cosmprund](https://github.com/01builders/cosmprund) and published at [server-3.hazennetworksolutions.com/atomone-mainnet](https://server-3.hazennetworksolutions.com/atomone-mainnet/). The archive contains only the `data/` folder (`application.db`, `blockstore.db`, `state.db`, `evidence.db`); AtomOne has no `wasm` folder.

Check the latest snapshot:

```bash
curl -s https://server-3.hazennetworksolutions.com/atomone-mainnet/latest.json | jq '{blockHeight, blockTime, sizeBytes, appVersion, sha256}'
```

> `appVersion` is the binary the snapshot was taken with. It must match the binary installed in Step 4 (`v4.1.0`).

Download and extract (the archive is `zstd`, not `lz4`):

```bash
sudo systemctl stop atomoned
cp $HOME/.atomone/data/priv_validator_state.json $HOME/.atomone/priv_validator_state.json.backup
rm -rf $HOME/.atomone/data

curl -fL https://server-3.hazennetworksolutions.com/atomone-mainnet/atomone-1_latest.tar.zst | zstd -dc - | tar -xf - -C $HOME/.atomone

mv $HOME/.atomone/priv_validator_state.json.backup $HOME/.atomone/data/priv_validator_state.json
```

> **Verify the checksum (optional).** `latest.json` names the newest snapshot file and its `sha256` (the stable `atomone-1_latest.tar.zst` link points to the same file). To check it before touching `data/`, download the file first (~1.25 GB of extra free disk space needed):
> ```bash
> cd $HOME
> META=$(curl -s https://server-3.hazennetworksolutions.com/atomone-mainnet/latest.json)
> SNAP_URL=$(echo "$META" | jq -r .url)
> SNAP_SHA=$(echo "$META" | jq -r .sha256)
>
> wget -O atomone-1_snapshot.tar.zst "$SNAP_URL"
> echo "$SNAP_SHA  atomone-1_snapshot.tar.zst" | sha256sum -c -   # must print: OK
>
> sudo systemctl stop atomoned
> cp $HOME/.atomone/data/priv_validator_state.json $HOME/.atomone/priv_validator_state.json.backup
> rm -rf $HOME/.atomone/data
> zstd -dc atomone-1_snapshot.tar.zst | tar -xf - -C $HOME/.atomone
> mv $HOME/.atomone/priv_validator_state.json.backup $HOME/.atomone/data/priv_validator_state.json
> rm atomone-1_snapshot.tar.zst
> ```
> `index.json` in the same folder lists every snapshot kept on the server with its height and `sha256`.

Refresh the address book (exported every hour from the same RPC node):

```bash
wget -O $HOME/.atomone/config/addrbook.json \
  https://server-3.hazennetworksolutions.com/atomone-mainnet/addrbook.json
```

Then start the node in Step 12 (on an existing node: `sudo systemctl start atomoned`).

### Option B — State Sync

The HazenNetworkSolutions AtomOne RPC node serves state sync snapshots (one every 1,000 blocks, the latest 2 are kept). State sync restores the current application state in a few minutes, but the node keeps no block history from before the snapshot height. Cosmovisor must already point to `upgrades/v4` (Step 4).

Get a trusted height and hash from the HazenNetworkSolutions RPC:

```bash
STATE_SYNC_RPC="https://atomone-mainnet-rpc.hazennetworksolutions.com:443"

LATEST_HEIGHT=$(curl -s $STATE_SYNC_RPC/block | jq -r .result.block.header.height)
TRUST_HEIGHT=$(( (LATEST_HEIGHT - 2000) / 1000 * 1000 ))
TRUST_HASH=$(curl -s "$STATE_SYNC_RPC/block?height=$TRUST_HEIGHT" | jq -r .result.block_id.hash)

echo "Latest height: $LATEST_HEIGHT"
echo "Trust height:  $TRUST_HEIGHT"
echo "Trust hash:    $TRUST_HASH"
```

> The trust height is ~2,000 blocks behind the tip, rounded down to a multiple of 1,000, so it is older than both snapshots the RPC node keeps. `TRUST_HASH` must be a 64-character hex string; if it prints `null`, run the commands again.

Apply the state sync config:

```bash
sed -i -e "/^\[statesync\]/,/^\[/{s|^enable *=.*|enable = true|;
s|^rpc_servers *=.*|rpc_servers = \"$STATE_SYNC_RPC,$STATE_SYNC_RPC\"|;
s|^trust_height *=.*|trust_height = $TRUST_HEIGHT|;
s|^trust_hash *=.*|trust_hash = \"$TRUST_HASH\"|;
s|^trust_period *=.*|trust_period = \"168h0m0s\"|;}" $HOME/.atomone/config/config.toml
```

The snapshot chunks are served over P2P by the HazenNetworkSolutions RPC node, so its peer (`477865a63ed04b5afed717b48a08501da6609a6c@atomone-mainnet-peer.hazennetworksolutions.com:27656`) must be in `persistent_peers`. It is already included in Step 10; check it:

```bash
grep -q "477865a63ed04b5afed717b48a08501da6609a6c" $HOME/.atomone/config/config.toml && echo "Hazen peer OK" || echo "Hazen peer missing: re-run Step 10"
```

Clear the old data and keep `priv_validator_state.json`:

```bash
sudo systemctl stop atomoned
cp $HOME/.atomone/data/priv_validator_state.json $HOME/.atomone/priv_validator_state.json.backup
rm -rf $HOME/.atomone/data
mkdir -p $HOME/.atomone/data
mv $HOME/.atomone/priv_validator_state.json.backup $HOME/.atomone/data/priv_validator_state.json
```

Then start the node in Step 12. The log shows `Discovered new snapshot` and `Applied snapshot chunk` lines while state sync runs, and normal block commits after it finishes.

> Right after the snapshot is restored, the node can report `catching_up: false` while it is still a few hundred blocks behind. Compare your height with the public RPC until they match (usually a few minutes):
> ```bash
> echo "local:  $(curl -s localhost:${ATOMONE_PORT}657/status | jq -r .result.sync_info.latest_block_height)"
> echo "public: $(curl -s https://atomone-mainnet-rpc.hazennetworksolutions.com/status | jq -r .result.sync_info.latest_block_height)"
> ```

> If no snapshot is found within a few minutes, stop the service, run the trust height and hash commands again (the RPC node keeps only its 2 latest snapshots), re-apply the config and start again.

---

## Step 12 — Start the Node

```bash
sudo systemctl start atomoned
sudo journalctl -u atomoned -f --no-pager -o cat
```

Verify the service is running:

```bash
sudo systemctl status atomoned --no-pager
```

The service should show `active (running)`.

Check sync status:

```bash
atomoned status 2>&1 | jq .sync_info
```

Wait until `catching_up` is `false` before proceeding to validator registration.

---

## Step 13 — Create a Wallet

```bash
atomoned keys add wallet
```

> ⚠️ **CRITICAL:** Save your mnemonic phrase in a secure location. Without it, you cannot recover your wallet.

To recover an existing wallet:

```bash
atomoned keys add wallet --recover
```

Check your balance:

```bash
atomoned query bank balances $(atomoned keys show wallet -a)
```

### Mint PHOTON for transaction fees

Every transaction except `MsgMintPhoton` pays its fee in PHOTON. If the wallet only holds ATONE, mint a small amount of PHOTON first. ⚠️ **Minting burns the ATONE permanently.** Check the current rate before minting:

```bash
atomoned query photon conversion-rate

atomoned tx photon mint wallet 1000000uatone \
  --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.01uatone -y
```

---

## Step 14 — Register as a Validator

> ⚠️ The node must be **fully synced** and you must have **ATONE** (self-delegation) and **PHOTON** (fees) before creating a validator.

### Get your pubkey:

```bash
atomoned comet show-validator
```

### Create validator JSON:

```bash
cat > $HOME/validator.json << EOF
{
  "pubkey": $(atomoned comet show-validator),
  "amount": "1000000uatone",
  "moniker": "YOUR_MONIKER",
  "identity": "",
  "website": "",
  "security": "",
  "details": "",
  "commission-rate": "0.05",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}
EOF
```

> AtomOne enforces a chain-wide commission of exactly **5%** (`min_commission_rate` = `max_commission_rate` = `0.05`), so keep `commission-rate` at `0.05`.

### Submit the transaction:

```bash
atomoned tx staking create-validator $HOME/validator.json \
  --from wallet \
  --chain-id atomone-1 \
  --gas auto \
  --gas-adjustment 1.5 \
  --gas-prices 0.02uphoton \
  -y
```

> `0.02uphoton` is twice the current on-chain base gas price. If the network is busy, check the required price with `atomoned query dynamicfee gas-price uphoton` and raise `--gas-prices` accordingly.

### Verify your validator:

```bash
atomoned query staking validator $(atomoned keys show wallet --bech val -a)
```

---

## Monitoring the Node

### Watch live block commits:

```bash
sudo journalctl -u atomoned -f --no-pager | grep "committed state"
```

### Full logs:

```bash
sudo journalctl -u atomoned -f --no-pager
```

### Sync status:

```bash
atomoned status 2>&1 | jq .sync_info
```

### Service management:

```bash
# Restart service
sudo systemctl restart atomoned

# Stop service
sudo systemctl stop atomoned

# Check status
sudo systemctl status atomoned
```

---

## Useful Commands

### Wallet

```bash
# List wallets
atomoned keys list

# Show wallet address
atomoned keys show wallet -a

# Check balance
atomoned query bank balances $(atomoned keys show wallet -a)

# Current on-chain gas price for fees
atomoned query dynamicfee gas-price uphoton
```

### Staking

```bash
# Delegate tokens
atomoned tx staking delegate $(atomoned keys show wallet --bech val -a) 1000000uatone \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Redelegate tokens
atomoned tx staking redelegate $(atomoned keys show wallet --bech val -a) <NEW_VALOPER> 1000000uatone \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Undelegate tokens
atomoned tx staking unbond $(atomoned keys show wallet --bech val -a) 1000000uatone \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y
```

### Rewards

```bash
# Withdraw all rewards
atomoned tx distribution withdraw-all-rewards \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Withdraw commission
atomoned tx distribution withdraw-rewards $(atomoned keys show wallet --bech val -a) --commission \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y
```

### Governance

```bash
# List proposals
atomoned query gov proposals

# Vote on a proposal (options: yes, no, abstain)
atomoned tx gov vote 1 yes \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y
```

### Validator Operations

```bash
# Edit validator
atomoned tx staking edit-validator \
  --new-moniker "NEW_MONIKER" \
  --identity "" \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Unjail validator
atomoned tx slashing unjail \
  --from wallet --chain-id atomone-1 --gas auto --gas-adjustment 1.5 --gas-prices 0.02uphoton -y

# Check validator signing info
atomoned query slashing signing-info $(atomoned comet show-validator)
```

---

## Staying Updated

Follow these channels to stay informed about upgrades and announcements:

- Discord: [AtomOne Discord](https://discord.com/invite/atomone)
- GitHub Releases: [atomone-hub/atomone Releases](https://github.com/atomone-hub/atomone/releases)
- Official Docs: [docs.atom.one](https://docs.atom.one/guides/node-guide/)
- Network info and upgrade history: [atomone-hub/networks](https://github.com/atomone-hub/networks/tree/master/atomone-1)

### Latest Upgrade: v4.0.x → v4.1.0

v4.1.0 is a drop-in patch release of the `v4` upgrade (block 9,550,000). There is no governance proposal or halt height: build the new binary, replace it and restart. Go 1.26.4 is required (Step 3).

```bash
cd $HOME
rm -rf atomone
git clone https://github.com/atomone-hub/atomone
cd atomone
git checkout v4.1.0
make build

readlink -f $HOME/.atomone/cosmovisor/current   # should end with /upgrades/v4

sudo systemctl stop atomoned
mv build/atomoned $HOME/.atomone/cosmovisor/upgrades/v4/bin/atomoned
rm -rf build
sudo systemctl start atomoned

atomoned version   # v4.1.0
sudo journalctl -u atomoned -f --no-pager -o cat
```

### Future Upgrades with Cosmovisor

Take the upgrade name from the on-chain plan and the release tag from the proposal, then prepare the binary before the upgrade height:

```bash
atomoned query upgrade plan

PLAN_NAME="<plan name>"     # e.g. the "name" field of the plan above
RELEASE="<release tag>"     # e.g. the tag announced in the proposal

cd $HOME/atomone
git fetch --tags
git checkout $RELEASE
make build

mkdir -p $HOME/.atomone/cosmovisor/upgrades/$PLAN_NAME/bin
mv build/atomoned $HOME/.atomone/cosmovisor/upgrades/$PLAN_NAME/bin/
$HOME/.atomone/cosmovisor/upgrades/$PLAN_NAME/bin/atomoned version
```

Cosmovisor will automatically switch to the new binary at the upgrade block height.

---

*Guide maintained by [HazenNetworkSolutions](https://hazennetworksolutions.com)*
