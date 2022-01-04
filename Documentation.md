# Documentation in WORK
# XMRig for Android Documentation

> **Audience:** All XMRig for Android users
>
> **Content Summary:** This page introduces all users to XMRig for Android, broadly describing XMRig for Android's configuration options, setting up pools, algorithms customization, statistics, troubleshooting & etc.
>
> Use the menu on the right to navigate to tutorials and detailed discussions of major features and concepts.

## About
XMRig for Android act as User Interface & Management application for XMRig. To understand how the mining works please read [XMRig's Documentation](https://xmrig.com/docs/miner)

### About: XMRig
XMRig is a high performance, open source, cross platform RandomX, KawPow, CryptoNight and AstroBWT unified CPU/GPU miner and RandomX benchmark. Available for Windows, Linux, macOS and FreeBSD.

https://github.com/xmrig/xmrig

### About: XMRig for Android
XMRig for Android provides rich user interface for command line XMRig miner. XMRig for Android makes complicated miner configurations accessible for beginner users while provides advanced mode for pro users. XMRig for Android manage unlimited number of separated  configuration profiles, XMRig forks (original & monerocean fork), benchmark results & set of enabled/disabled algorithms.

## How to start

### Prerequisite
* Monero Wallet
* Android 10+ (Q)

#### Monero Wallet
Quick tutorial how to install wallet on PC/Mobile and how to get the wallet address
[MyMonero](https://mymonero.com/) is the easiest solution for desktop, mobile & web wallet.

#### Android
React Native requires minimal version of Android 10 (Q) to work with native modules. Sorry but this limitation is permanent.

### Install XMRig for Android
There are few ways to install XMRig for Android, the most easy way is using Google Play.

https://play.google.com/store/apps/details?id=com.xmrigforandroid

Another option is installing the APK using developer tools like ADB. The APKs can be downloads from Releases page in our[GitHub](https://github.com/XMRig-for-Android/xmrig-for-android/releases).

Our GitHub contains the latest version because its releases automatically by our CI, from here we deploy the assets to Google Play or any other source.

## Quick Overview

### Miner Screen

#### Dashboard Tab
* Explain about the stats, charts.
* Explain how to star mining - select the configuration profile from the dropbox and click "Start" and "Stop"

#### Log Tab
Explain about the log tab, its an direct output of XMRig process. 

### Settings Screen

#### Configurations Tab
* Configurations list docs
* Add Configuration modal docs
More about configuration in configurations section

## Configurations 
Exmplan that there is 2 types of configs, few words about each type

### Simple Mode
More details explain about simple mode

### General Section
* Select the XMRig fork (original or moneroocean), what is the difference...

### Pool Section
* Explain what is mining pool.
* Explain how to use the presets or fill the pool details manually

### CPU Section
* The CPU section is for advance users, this section already contains the default settings.

### Algorithms Section
* Option to enable/disable algos. Sometime, some devices can stuck on some algos or some algos are too heavy for the device. here you can disable or enable specific algorithms without mess with config.json. his section already contains the default settings.

### Advanced Mode
More details explain about advanced mode.
* Select the XMRig fork (original or moneroocean), what is the difference...
* This is direct edit of config.json.

## Advance Topics

### Algo Switching
Ability to switch PoW algorithms (algo) improves profitability since you can mine the most profitable coin at any given moment of time and get more mining profits in XMR on mining pool.

> Currently MoneroOcean support algo switching using the XMRig MoneroOcean fork (Must be selected in Configuration profile).

#### How its works?
* The miner should report array of compatible algorithms ("algo" key).
* The Miner should report set of hashrates for each algorithm ("algo-perf" key).

After that pool will know that it can supply this miner jobs from this array of algorithms making sure that coin with that algo is the most profitable at this given moment of time (hashrate in algo-perf for that algo multiplied by current profitability of coin algo should be maximal).
