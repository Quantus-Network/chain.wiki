## System Requirements

### Minimum Requirements
- **CPU**: 2+ cores
- **RAM**: 4GB
- **Storage**: 100GB available space
- **Network**: Stable internet connection
- **OS**: Linux (Ubuntu 20.04+), macOS (10.15+), or Windows WSL2

### Recommended Requirements
- **CPU**: 4+ cores (higher core count improves mining performance - coming soon)
- **RAM**: 8GB+
- **Storage**: 500GB+ SSD
- **Network**: Broadband connection (10+ Mbps)

## Introduction:
This guide will walk you through setting up the necessary software to begin mining on the Quantus network. The node connects you to the Quantus network, and the miner performs the work to help secure it and earn you rewards.

View the video walkthrough of this guide [here](https://www.loom.com/share/f39d2cbaf0e646048ac6c81d415d389e).

Before you start, make sure you've downloaded the Quantus mobile wallet and created an address. You'll need this address to receive your testnet tokens as you mine them.

- **Mobile Wallet Download**: [https://linktr.ee/quantusnetwork](https://linktr.ee/quantusnetwork)


Note: If Quantus testnet was upgraded since the last time you used the app, you may be prompted to migrate your wallet. After migration, your wallet will display "0" token balance. Don't worry, you will get credit for all previously mined testnet tokens. Going forward, make sure to reference your new address as your "rewards-address" when mining. 

## Guide:

### Setup:
First, open the **Terminal** (or equivalent) app. We'll create a dedicated folder for all the Quantus files.

1. **Create a folder named `quantus`**:
```bash
mkdir quantus
```
2. **Move into that new folder**:
```bash
cd quantus
```

You will run all subsequent commands from inside this `quantus` folder.

### Downloads:
There are two required pieces of software: the **node** and the **miner**.

1. **Download Quantus Node**: Go to the link below and download the latest release file that matches your operating system (e.g. select the one with "apple" in the name if on mac).

    - https://github.com/Quantus-Network/chain/releases/latest

![alt text](images/releasesLatest.png)

Double click to extract the file (now named "**quantus-node**") and make sure it is in the quantus folder we made earlier.

2. **Download Quantus Miner**: Download the miner software that matches your OS from the below link. 

    - https://github.com/Quantus-Network/quantus-miner/releases/latest

![alt text](images/minerReleases.png)

Drag the miner file you downloaded (e.g. “**quantus-miner-macos-aarch64**”) into the “quantus” directory we created above.

Now, both the extracted "quantus-node" file and the “quantus-miner-macos-aarch64” should be in your quantus folder.

You can check the two files are in the correct directory by navigating to the folder within your terminal (which we did during setup) and using the below command.

```bash
ls
```

If done correctly it should list out the files "quantus-node" and “quantus-miner-macos-aarch64”.

### Running Node and Miner:


##### [MacOS Only] Modifying file permissions:
The below commands will make the files we downloaded/extracted executable. Copy paste the below commands into your terminal window while in the quantus directory and hit enter:

```bash
xattr -d com.apple.quarantine quantus-node
chmod u+x quantus-node
xattr -d com.apple.quarantine quantus-miner-macos-aarch64
chmod u+x quantus-miner-macos-aarch64
```
##### Running the Miner:
Now **open a new terminal window** (cmd + T on MacOS) and run the miner process by typing the below command and hitting enter:

```bash
./quantus-miner-macos-aarch64 serve --cpu-workers 4 --gpu-devices 1
```

You can replace the number "4" with the amount of CPU cores you want to dedicate to this process.

**--cpu-workers N** specifies the number of worker threads, putting one on each CPU core you would like to use is most efficient. 

**--gpu-devices N** specifies the number of graphics cards to use - it can be from 0 (do not use GPU) to the number of GPUs installed in the system. 


![alt text](images/minerStart.png)

We will leave the terminal window running the miner open in the background.

##### Generating Node Identity:
Now go to the terminal window that isn't running the miner. 

Generate a node identity for your node by running the below command, which will create a new file in the same directory titled “node-key”:

```bash
./quantus-node key generate-node-key --file node-key
```

##### Running the Node:
In your terminal, run the below command and change the following variables:
* MYNAME -> Your name (this will be publicly viewable)
* rewards-address -> Your address

```bash
./quantus-node \
    --max-blocks-per-request 64 \
    --validator \
    --chain dirac \
    --sync full \
    --node-key-file node-key \
    --external-miner-url http://localhost:9833 \
    --rewards-address <YOUR REWARDS ADDRESS> \
    --name MYNAME \
    --base-path chain_data_dir
```

You should now be syncing, once up-to-date, you will be mining.
## Monitoring 
If this is your first time running a Quantus node it will take some time to sync to the most current block.

Watch progress here [https://telemetry.quantus.cat/](https://telemetry.quantus.cat/)

