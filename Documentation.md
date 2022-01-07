# Documentation in WORK
# XMRig for Android Documentation

> **Audience:** All XMRig for Android users
>
> **Content Summary:** This page introduces all users to XMRig for Android, broadly describing XMRig for Android's configuration options, setting up pools, algorithms customization, statistics, troubleshooting &, etc.
>
> Use the menu on the right to navigate to tutorials and detailed discussions of major features and concepts.

## About
XMRig for Android acts as a User Interface & Management application for XMRig. To understand how the mining process works, please read [XMRig's Documentation](https://xmrig.com/docs/miner)

### About: XMRig
XMRig is a high-performance, open-source, cross-platform RandomX, KawPow, CryptoNight, and AstroBWT unified CPU/GPU miner and RandomX benchmark. Available for Windows, Linux, macOS, and FreeBSD.

https://github.com/xmrig/xmrig

### About: XMRig for Android
XMRig for Android provides a rich user interface for command-line XMRig miners. XMRig for Android makes complex miner configurations accessible for beginner users while also providing an advanced mode for pro users. XMRig for Android manages an unlimited number of separated configuration profiles, XMRig forks (original & MoneroOcean fork), benchmark results & a set of enabled/disabled algorithms.

## How to start

### Prerequisites
* Monero Wallet
* Android 10+ (Q)

#### Monero Wallet
A quick tutorial on how to install the wallet on PC/Mobile and how to get a wallet address
[MyMonero](https://mymonero.com/) is the easiest solution for desktop, mobile & web wallets.

#### Android
React Native requires a minimal version of Android 10 (Q) to work with native modules. This is a permanent limitation. 

### Install XMRig for Android
There are a few ways to install XMRig for Android, the easiest is using Google Play.

- [XMRig for Android](https://play.google.com/store/apps/details?id=com.xmrigforandroid)

- Installing the APK using developer tools like ADB. The APKs can be downloaded from the Releases page in our [GitHub](https://github.com/XMRig-for-Android/xmrig-for-android/releases).

Our GitHub contains the latest version as it's released automatically by our CI, assets are then deployed to Google Play and other sources.

## Quick Overview

### Miner Tab

#### Miner SubTab (Dashboard)
* Displays statistics, charts, algo, live hashrate, and job details. 
* Start and stop mining buttons- enabled after configuration profile has been set up from the dropbox menu.

#### Log Tab
* Real-time activity output displaying XMRig processes running. 

### Settings Tab

#### Configurations SubTab
* Configurations list docs
* Add Configuration modal docs
More about configuration in configurations section

## Configurations 
Configuration is easy with two options available, Simple and Advanced.

### Simple Mode
Simple mode allows for a quick start requiring inserting your desired values in the fields below.
### General Section
* Select the XMRig fork (original or MoneroOcean). We recommend MoneroOcean--

### Pool Section
A pool is the collective strength of resources from miners who share their processing power over a network to split the reward equally, according to the amount of work they contributed to the probability of finding a block.

We've included pooling preset options for users to select from along with their fees, payout, and reward method. 
+++++++++++++++
### CPU Section
* The CPU section is for advance users, this section already contains the default settings.

### Algorithms Section
* Option to enable/disable algos. Sometime, some devices can stuck on some algos or some algos are too heavy for the device. here you can disable or enable specific algorithms without mess with config.json. his section already contains the default settings.

### Advanced Mode
More details explain about advanced mode.
* Select the XMRig fork (original or MoneroOcean), what is the difference...
* This is direct edit of config.json.

## Advance Topics

### Algo Switching
Ability to switch PoW algorithms (algo) improves profitability since you can mine the most profitable coin at any given moment of time and get more mining profits in XMR on mining pool.

> Currently MoneroOcean support algo switching using the XMRig MoneroOcean fork (Must be selected in Configuration profile).

#### How its works?
* The miner should report array of compatible algorithms ("algo" key).
* The Miner should report set of hashrates for each algorithm ("algo-perf" key).

After that pool will know that it can supply this miner jobs from this array of algorithms making sure that coin with that algo is the most profitable at this given moment of time (hashrate in algo-perf for that algo multiplied by current profitability of coin algo should be maximal).

### P2Pool

#### What is P2Pool?
Describe p2pool

#### How to use P2P with XMRig for Android
[Mining Monero with Decentralized P2Pool on an Android device using XMRig-for-Android](https://www.youtube.com/watch?v=8L2-HvnJ6MU) - Video by @CryptoGrampy

