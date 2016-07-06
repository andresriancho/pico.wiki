## Introduction
Since [measuring the CPU ticks](https://github.com/andresriancho/pico/wiki/mona-timing-lib) seems to have low precision I want to measure packet timestamps as they arrive.

## Documentation
[Wireshark documentation says](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTimestamps.html)

> The common libpcap capture file format that is used by Wireshark (and a lot of other tools) supports a fixed microsecond resolution “0.123456” only.

A great documentation explaining all the issues with PCAP timestamping is [here](http://www.tcpdump.org/manpages/pcap-tstamp.7.html)