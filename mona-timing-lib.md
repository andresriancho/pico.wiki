## Intro

[mona-timing-lib](https://github.com/seecurity/mona-timing-lib) is a simple tool to send HTTP requests and measure the CPU ticks spent between sending the last byte of the HTTP request and getting the first bytes of the response.

## The good
 * ASM code to get CPU ticks
 * Minimalistic C code which can be consumed from Python

## The bad
 * Slow to send HTTP requests
 * Doesn't support HTTPS

## Sample output

```
Request 510: CPU Ticks: 32140028
Request 511: CPU Ticks: 32609339
Request 512: CPU Ticks: 33445876
Request 513: CPU Ticks: 31445355
Request 514: CPU Ticks: 31438999
```

Note that the precision is 8 digits.

Compared with `X-Runtime: 0.0259759426117` (which is the best we can hope for), we're loosing a lot of precision. Should check against other _real_ methods such as PCAP to see what's their precision!

Not sure what's the noise in this measurement.
