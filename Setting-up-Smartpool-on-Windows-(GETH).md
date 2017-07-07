## What you need

First you need to setup Parity or Geth client on your local PC.

#### Parity client
[Ethereum Parity client](https://github.com/paritytech/parity/releases) version 1.5.9 or higher for windows.

#### Geth client
[Ethereum Geth client](https://geth.ethereum.org/downloads/) Geth 1.6.6 (or higher) for windows.


For this wiki I will use Geth client for setting up Smartpool. For this example Geth client is installed on "C:/Geth/Geth.exe".

#### Install SmartPool client

The precompiled binary can be download from [here](https://github.com/SmartPool/smartpool-client/raw/develop/build/bin/SmartPool-client-windows.zip). This binary runs on Windows 64 bit and was tested on Windows 10 by SmartPool team. For this example Smartpool client is extracted on "C:/Smartpool/smartpool-windows-amd64-0.4.0.exe" with some other folders. You may want to rename smartpool-windows-amd64-0.4.0.exe into smartpool.exe for the guide.

## Running SmartPool for your farm

Before running SmartPool-client on your local server, you need to start the Etherem client and get it to sync with the latest Ethereum blockchain. You also need to enable several apis in your client. Specifically, you need to run/create bat file with the following command: 

`geth --rpc --rpcapi "db,eth,net,web3,miner,personal"`


At your smartpool-client folder, run

```
smartpool.exe --keystore <keystore_dir> --gateway 0x09077D92F7a71Ae3C4EAc8dC9f35cE9aa5A06F7B --share-threshold 36000 --claim-threshold 2 --spcontract 0xfc668AE14b0F7702c04b105448fE733D96C558DF --gasprice 4
```

Code breakdown (which can be seen from smartpool.exe --help):
--keystore <keystore_dir> : The place where your private key is stored. File looks like this "UTC--YYYY-MM-DDandSOMEotherSTUFF". If you're lazy you can place it on your smartpool folder.

Example: --keystore "C:/Users/USERNAME/APPDATA/ROAMING/ETHEREUM/KEYSTORE/" or --keystore ./ (for keystore placed in smartpool folder)

--gateway 0x09077D92F7a71Ae3C4EAc8dC9f35cE9aa5A06F7B is where the smartpool gateway contract lies.

--share-threshold 36000 means the client will not send your shares until it reaches 36000 shares. You may want to lower this if your mining speed is low to 1500. Example below.

--claim-treshold 2 means after twice sending 36000 shares, you will receive your payment soon after.

--spcontract 0xfc668AE14b0F7702c04b105448fE733D96C558DF is where the smartpool shares received and mined blocks.

--gasprice is how much you're willing to pay for the gas price. 4 is the default and recommended value.

## Testing

I tested on 100MH/s with this setup.

```
smartpool.exe --keystore ./ --gateway 0x09077D92F7a71Ae3C4EAc8dC9f35cE9aa5A06F7B --share-threshold 1500 --claim-threshold 6 --spcontract 0xfc668AE14b0F7702c04b105448fE733D96C558DF --gasprice 4
```
it took 4 days to receive 0.174113493317013202ETH, with a tx fee of 0.00061897ETH, 0.00049939ETH, 0.00049939ETH, 0.00049914ETH, 0.00049939ETH, 0.00049961ETH, 0.00018844ETH and 0.01134893ETH for the payment. This is quite expensive if you put too low --share-treshold and/or --claim-treshold.

[TEST --share-tresthold 9000 --claim-treshold 4]

