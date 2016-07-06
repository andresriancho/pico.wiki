## Introduction
Since [measuring the CPU ticks](https://github.com/andresriancho/pico/wiki/mona-timing-lib) seems to have low precision I want to measure packet timestamps as they arrive.

## Documentation
[Wireshark documentation says](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTimestamps.html)

> The common libpcap capture file format that is used by Wireshark (and a lot of other tools) supports a fixed microsecond resolution “0.123456” only.

A great documentation explaining all the issues with PCAP timestamping is [here](http://www.tcpdump.org/manpages/pcap-tstamp.7.html)

## Warning when saving to PCAP!

> By default, when performing a live capture or reading from a savefile, time stamps are supplied as seconds since January 1, 1970, 00:00:00 UTC, and microseconds since that seconds value, even if higher-resolution time stamps are available from the capture device or in the savefile. If, when reading a savefile, the time stamps in the file have a higher resolution than one microsecond, the additional digits of resolution are discarded.