**This guide assumes that you are plotting and mining in Windows.**

# Overview
Burstcoin mining consists of two parts:
1. Plotting
2. Mining

**Plotting** is the process of creating plot files which are composed of pre-calculated solutions to the blocks, with varying **deadlines**.

**Mining** is the process of receiving block information from the blockchain, and then hunting through all avaiable plot files to find solutions. Each solution has a **deadline**, and the shortest **deadline** found by all miners is the one which wins the block.

# Plotting
## Numeric Account ID
In order to associate the plot files with your Burst account, you will need to obtain your numeric burst address. (This is simply a numeric representation of your Burst account). You can get is by left-clicking your Burst account number in your wallet, and choosing the "Copy Numeric Account ID" option. It will then be copied to the clipboard.

You can also go to [http://explore.burstcoin.ro/](http://explore.burstcoin.ro/) and search for your BURST-XXXX-XXXX-XXXX-XXXXX address, or even go directly to http://explore.burstcoin.ro/address/BURST-XXXX-XXXX-XXXX-XXXXX

## Nonces
Each plot file consists of many "nonces". Each nonce is 262144 bytes long. By multiplying this with the number of nonces you get the plot file size. Or, if you know what size you wish the file to be you can divide that by this, to get the number of nonces. What nonces actually are is beyond the scope if this guide (See: [Technical and Reference Documents](https://github.com/BurstRO/pool.burstcoin.ro/wiki/Technical-and-Reference-Documents) for more information), however it is important that no two files contain the same nonces. This is very wasteful.

## Using XPlotter
[https://github.com/Blagodarenko/XPlotter](https://github.com/Blagodarenko/XPlotter)

XPlotter is a Windows command line application which generates fully optimised (efficiently read) plot files. Unlike GPU mining, XPlotter uses your CPU to calculate the nonces, which are then written to the plot file.

> Because the resulting cryptographic hashes are calculated using your individual account id's, they're unique per account.

For general usage, refer to the README.md at the above link. Pay attention to the section on Threads, as it also contains information about the various CPU instruction sets (SSE, AVX, AVX2 etc) which can be used with corresponding XPlotter.exe, XPlotter_avx, XPlotter_avx2 applications. AVX2 is generally faster than AVX, which is generally faster than SSE.

### Non overlapping plot files
As stated earlier, having the same nonces in multiple files is extremely wasteful, but it can be avoided by choosing the appropriate **staring nonce** (-sn) and **number of nonces** (-n) when executing the plotter.

**Example: continuous plot files**

Suppose you wish to create a number of ~500GB plotfiles, you can use XPlotter as follows
```
Plot file #1: XPlotter_avx 16534876576354187354 -sn 0 -n 2000000 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 2000000 -n 2000000 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 4000000 -n 2000000 -t 8 -p D:\plots
etc.
```

``Note that there is no need to add 1 to the next starting nonce. This is because 2000000 nonces starting from 0, is 0 to 1999999, so the next starting nonce is 2000000.``

This will prevent any overlaps between the plotfiles.

**Example: disjoint plot files**

This example illustrates one possible strategy for more easily managing plot files with less regular sizes. This uses the fact that "gaps" between plots are fine.
Suppose you have 500GB hard disks. As we all know you cannot actually fit 500GB into them because of the way the sizes are calculated. So what we can do is omit the -n from the command, which allows XPlotter to use all of the available space on the disk (which we know is less than 2000000, actually something like 1773834). We *could* set the next -sn to be continuous, but if we do a 2000000 increment as we did in the previous example, it becomes much easier to manage:
```
Plot file #1: XPlotter_avx 16534876576354187354 -sn 0 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 2000000 -t 8 -p D:\plots
Plot file #2: XPlotter_avx 16534876576354187354 -sn 4000000 -t 8 -p D:\plots
etc.
```

# Mining
Now that we have some plots, we need to begin mining!

## Using Blago miner
[https://github.com/Blagodarenko/miner-burst](https://github.com/Blagodarenko/miner-burst)

### Configuring the miner to mine for the pool
Even though our account has the reward recipient set for the pool, we need to make sure that the miner is sending the deadlines to the correct place, and is also able to find the plot files.

Here is an example of what the **miner.conf** file should look like:
```
{
   "Mode" : "pool",
   "Server" : "pool.burstcoin.ro",
   "Port": 8080,

   "UpdaterAddr" : "pool.burstcoin.ro",
   "UpdaterPort": "8080",

   "InfoAddr" : "pool.burstcoin.ro",
   "InfoPort": "8080",

   "EnableProxy": false,
   "ProxyPort": 8126,

   "Paths":["P:\\plots","D:\\plots","F:\\plots"],
   "CacheSize" : 10000,

   "Debug": true,
   "UseHDDWakeUp": true,

   "TargetDeadline": 7889231,

   "SendInterval": 100,
   "UpdateInterval": 950,

   "UseLog" : true,
   "ShowWinner" : true,
   "UseBoost" : true,

   "WinSizeX": 76,
   "WinSizeY": 60
}
```
Pay attention to the hostnames (pool.burstcoin.ro) and ports (8080), and also note that your Windows paths require double \\ (\ is an escape character). 

Once this is configured, you can start the miner.

You should see the correct pool address in light blue, and also a listing of the plot file directories:
![https://i.imgur.com/MJlUAeD.png](https://i.imgur.com/MJlUAeD.png)

When you get new blocks and the miner mines them, you should check for some text like this:
![https://i.imgur.com/APhzvFT.png](https://i.imgur.com/APhzvFT.png)

Here the dark green means the miner has found a deadline.
Blue means it has sent the deadline to the pool.
Light green means that the deadline has been confirmed by the pool.

If you see all of these things, you have successfully set up Blago Miner!

# Using CreepMiner
[https://github.com/Creepsky/creepMiner](https://github.com/Creepsky/creepMiner)

### Configuring the miner to mine for the pool
Even though our account has the reward recipient set for the pool, we need to make sure that the miner is sending the deadlines to the correct place, and is also able to find the plot files.

Here is an example of what the **mining.conf** file should look like:
```
{
    "logging" : {
        "config" : "information",
        "general" : "information",
        "logfile" : false,
        "miner" : "information",
        "nonceSubmitter" : "information",
        "output" : {
            "dirDone" : true,
            "lastWinner" : true,
            "nonceConfirmed" : true,
            "nonceFound" : true,
            "nonceFoundTooHigh" : false,
            "nonceSent" : true,
            "plotDone" : false
        },
        "outputType" : "terminal",
        "path" : "",
        "plotReader" : "information",
        "plotVerifier" : "information",
        "progressBar" : {
            "fancy" : true,
            "steady" : true
        },
        "server" : "fatal",
        "session" : "error",
        "socket" : "off",
        "useColors" : true,
        "wallet" : "fatal"
    },
    "mining" : {
        "benchmark" : {
            "active" : false,
            "interval" : 60
        },
        "bufferChunkCount" : 8,
        "cpuInstructionSet" : "SSE2",
        "getMiningInfoInterval" : 3,
        "gpuDevice" : 0,
        "gpuPlatform" : 0,
        "intensity" : 1,
        "maxBufferSizeMB" : 0,
        "maxPlotReaders" : 0,
        "passphrase" : {
            "algorithm" : "aes-256-cbc",
            "decrypted" : "",
            "deleteKey" : false,
            "encrypted" : "",
            "iterations" : 1000,
            "key" : "",
            "salt" : ""
        },
        "plots" : [
            "D:\\plots",
            "P:\\plots",
            "F:\\plots"
        ],
        "processorType" : "CPU",
        "rescanEveryBlock" : true,
        "submissionMaxRetry" : 300,
        "targetDeadline" : "3m 0d 00:00:00",
        "timeout" : 3,
        "urls" : {
            "miningInfo" : "http://pool.burstcoin.ro:8080",
            "submission" : "http://pool.burstcoin.ro:8080",
            "wallet" : "https://wallet.burstcoin.ro"
        },
        "useInsecurePlotfiles" : false,
        "wakeUpTime" : 60,
        "walletRequestRetryWaitTime" : 3,
        "walletRequestTries" : 5
    },
    "webserver" : {
        "activeConnections" : 8,
        "calculateEveryDeadline" : false,
        "connectionQueue" : 64,
        "credentials" : {
            "pass" : "",
            "user" : ""
        },
        "cumulatePlotsizes" : true,
        "forwardMinerNames" : true,
        "forwardUrls" : [

        ],
        "start" : true,
        "url" : "http://localhost:8080"
    }
}
```
Here care must be taken to ensure that the URLs are correct (**http://pool.burstcoin.ro:8080**) for **miningInfo** and **submission**, and also note that your Windows paths require double \\ (\ is an escape character).

Once this is configured, you can start the miner.

You should check that the submission URL and mininginfo URL are correct, and that it has found your plot files:

![https://i.imgur.com/wkKl1O5.png](https://i.imgur.com/wkKl1O5.png)

When you get new blocks and the miner mines them, you should check for some text like this:
![https://i.imgur.com/QfXipTn.png](https://i.imgur.com/QfXipTn.png)

Here the grey means the miner has found a deadline.
Dark green means it has sent the deadline to the pool.
Light green means that the deadline has been confirmed by the pool.

If you see all of these things, you have successfully set up CreepMiner!