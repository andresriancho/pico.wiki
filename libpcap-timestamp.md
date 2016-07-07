## Introduction
Since [measuring the CPU ticks](https://github.com/andresriancho/pico/wiki/mona-timing-lib) seems to have low precision I want to measure packet timestamps as they arrive.

## Documentation
[Wireshark documentation says](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTimestamps.html)

> The common libpcap capture file format that is used by Wireshark (and a lot of other tools) supports a fixed microsecond resolution “0.123456” only.

A great documentation explaining all the issues with PCAP timestamping is [here](http://www.tcpdump.org/manpages/pcap-tstamp.7.html)

## Warning when using PCAP!

> By default, when performing a live capture or reading from a savefile, time stamps are supplied as seconds since January 1, 1970, 00:00:00 UTC, and microseconds since that seconds value, even if higher-resolution time stamps are available from the capture device or in the savefile. If, when reading a savefile, the time stamps in the file have a higher resolution than one microsecond, the additional digits of resolution are discarded.

> When opening a savefile, the pcap_open_offline_with_tstamp_precision(3PCAP) and pcap_fopen_offline_with_tstamp_precision(3PCAP) routines can be used to specify the resolution of time stamps to be read from the file; if the time stamps in the file have a lower resolution, the fraction-of-a-second portion of the time stamps will be scaled to the specified resolution.

## Where are packets timestamped?

If packets are timestamped at kernel level and that info is propagated to userland, then there is no difference between writing a minimalistic C sniffer with libpcap and/or using scapy.

Note that [this](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvTimestamps.html) is not specific enough:

> So where do these time stamps come from? While capturing, Wireshark gets the time stamps from the libpcap (WinPcap) library, which in turn gets them from the operating system kernel. If the capture data is loaded from a capture file, Wireshark obviously gets the data from that file.

Since it could be like this (good):

```python
packet = kernel.get_packet()
packet.timestamp
```

Or like this (bad):

```python
packet = kernel.get_packet()
timestamp = kernel.get_time()
```

After talking with `jason.fr` it seems that libpcap uses the kernel's SO_TIMESTAMPNS, so it's all good, I should be able to capture my packets using scapy.