# This is not needed as Speedtest is already set as a symbolic. 

## Conducting a Speedtest
Sometimes a speed test is needed to be performed as close to the ISP modem/router as possible.

Firewalla Gold has `speedtest-cli` pre-installed.

To run a speedtest `ssh` into the Gold and run

```
sudo python ~/firewalla/extension/speedtest/speedtest-cli
```

The result will be something similar to this.

```
Retrieving speedtest.net configuration...
Testing from Global One Russia (195.114.1.45)...
Retrieving speedtest.net server list...
Selecting best server based on ping...
Hosted by DediPath (Moscow, Russia) [7,437.13 km]: 25.921 ms
Testing download speed................................................................................
Download: 194.12 Mbit/s
Testing upload speed................................................................................................
Upload: 37.07 Mbit/s
```