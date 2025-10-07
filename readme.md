## OS & basic dependencies
os info: Ubuntu 22.04.5 LTS: 
![os-info.png](./pic/os-info.png)

then install `git`, `docker`.

## Setup Mina Node by Docker

### Generate wallet keypairs 
Tips: this is required only for block producer mode. Within the context of Nori-aligned-bridge, no need to start up as block producer, but I suggest to generate it here.

```bash
cd ~
docker run -it --rm --entrypoint "" \
       --volume $(pwd)/keys:/keys \
       gcr.io/o1labs-192920/mina-daemon:3.1.0-alpha1-56cdb61-bullseye-devnet \
       mina advanced generate-keypair --privkey-path /keys/my-wallet
```
When prompted, type in the password(I set `1234rewq` here) you intend to use to secure this key. Do NOT forget this password.

![gen-wallet-keypair.png](./pic/gen-wallet-keypair.png)

Finally, ensure the permissions are set properly for the private key file to prevent unwanted processes from accessing it.

```bash
chmod 700 .mina-config/keys
chmod 600 .mina-config/keys/my-wallet
```

### Generate Libp2p keypairs
```bash
cd ~
docker run -it --rm --entrypoint "" \
       --volume $(pwd)/keys:/keys \
       gcr.io/o1labs-192920/mina-daemon:3.1.0-alpha1-56cdb61-bullseye-devnet \
       mina libp2p generate-keypair --privkey-path /keys/libp2p-keys
```
When prompted, type in the password(I set `1234rewq` here) you intend to use to secure this key. Do NOT forget this password.

![gen-libp2p-key.png](./pic/gen-libp2p-key.png)

Finally, ensure the permissions are set properly for the private key file to prevent unwanted processes from accessing it.
```bash
chmod 700 .mina-config/keys
chmod 600 .mina-config/keys/libp2p-key
```

Till now, key layout like this:

![keys-layout.png](./pic/keys-layout.png)

### config `~/.mina-env` file
tips: `.mina-env` file would be read by mina node within docker.

here, we will start up mina node as non- block producer mode.

```bash
export MINA_PRIVKEY_PASS="1234rewq"
export MINA_LIBP2P_PASS="1234rewq"
LOG_LEVEL=Info
FILE_LOG_LEVEL=Debug
# if you start Mina Daemon as block producer, then should uncomment and choose this line.
# EXTRA_FLAGS=" --block-producer-key /data/.mina-config/keys/my-wallet --libp2p-keypair /data/.mina-config/keys/libp2p-key"

# if you start Mina Daemon as block producer, then should comment this line.
EXTRA_FLAGS=" --libp2p-keypair /data/.mina-config/keys/libp2p-key"
PEER_LIST_URL=https://bootnodes.minaprotocol.com/networks/devnet.txt
```

### run a new container
now start the mina daemon node as non-block-producer.

```bash
docker run --name mina -d \
       -p 8302:8302 \
       -p 3085:3085 \
       --restart=always \
       -v $(pwd)/.mina-config:/data/.mina-config \
       -v $(pwd)/.mina-env:/entrypoint.d/mina-env \
       gcr.io/o1labs-192920/mina-daemon:3.1.0-alpha1-56cdb61-bullseye-devnet \
       daemon
```

At the early stage, this local node will keep synced with peer nodes to the latest blocks in DevNet.


### Check your connectivity

Follow the logs:
```bash
docker logs -f mina
```

If the node crashes, save the log output to a file:
```bash
docker logs mina > mina-log.txt
```

Monitor connectivity to the network:
```bash
docker exec -it mina mina client status
```
when it sync completely, then this command echo like this:
![devnet-node-synced.png](./pic/devnet-node-synced.png) 



## Setup AlignedLayer

### install dependencies
```bash
sudo apt update

# install pkg-config, libssl-dev, g++
sudo apt install pkg-config libssl-dev g++

# install jq
sudo apt install yq

# install gvm, and go1.22.12 by gvm
bash < <(curl -s -S -L https://raw.githubusercontent.com/moovweb/gvm/master/binscripts/gvm-installer)
gvm install go1.22.12

# clone lambdaclass/aligned_layer
git clone https://github.com/lambdaclass/aligned_layer.git
cd aligned_layer
git checkout mina
```

then, exec download dependencies & compiling
```bash
make deps
```
successful result like these pic:
![make-deps2.png](./pic/make-deps2.png)


```bash
# !MUST! re-install Foundry@v1.1.0 
foundryup -i v1.1.0
```


### start components

During below steps, I would suggest you to utilize `screen` to open several virtual screens for different running components as below.

#### Start anvil 
```bash
screen -S anvil
make anvil_start_with_block_time
```

then hit `ctrl+a`, then `d` to temporarily leave the virtual screen.


#### Start the aggregator
```bash
screen -S anvil
make aggregator_start ENVIRONMENT=devnet
```
then hit `ctrl+a`, then `d` to temporarily leave the virtual screen.

#### Start the batcher
```bash
screen -S anvil
make batcher_start_local ENVIRONMENT=devnet
```
then hit `ctrl+a`, then `d` to temporarily leave the virtual screen.

#### Start an operator
```bash
screen -S anvil
make operator_register_and_start ENVIRONMENT=devnet
```
I meet ERROR here:
![operator_register_and_start.png](./pic/operator_register_and_start.png)



then hit `ctrl+a`, then `d` to temporarily leave the virtual screen.

