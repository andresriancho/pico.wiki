## Precision

There are multiple ways to measure time in timing attacks:
 * Naive: `time.time()` before and after sending HTTP request
 * [fau_timer.c](https://github.com/seecurity/mona-timing-lib/blob/master/fau_timer.c) style: Measuring the CPU ticks between the last TCP packet in the HTTP request and the HTTP response.
 * [nanown](https://github.com/ecbftw/nanown) style: Analyze TCP/IP timestamps captured with libpcap. This uses [SO_TIMESTAMPNS](https://www.kernel.org/doc/Documentation/networking/timestamping.txt) using kernel nanosecond timestamps.
 * [skb_hwtstamps](http://lxr.free-electrons.com/ident?i=skb_hwtstamps): Some ethernet cards timestamp packets at the hardware level and expose that field to the kernel->user.
 * [X-Runtime](https://github.com/rack/rack/blob/master/lib/rack/runtime.rb) HTTP response header (or similar): Added by the target application developer, usually to analyze performance.

Ordered by precision:
 * `X-Runtime`: no network nor pico-host jitter
 * `skb_hwtstamps`: no jitter at pico-host userland nor kernel
 * `SO_TIMESTAMPNS`: no jitter at pico-host userland
 * `fau_timer.c`: precise because it uses CPU ticks, but measurement is made in userland
 * `naive`: doesn't reduce any jitter

## Jitter and Noise

When measuring time we want to reduce jitter / noise introduced by:
 * Host running pico
  * Only run pico in the OS
  * CPU affinity
  * Power save

 * Local Network
  * Reduce network usage in the source network
  * Use a cable (no wifi)

 * Remote Network
  * If possible move the host running pico closer to the remote network
  * In EC2 it seems to be possible to [be on the same hardware computer](https://github.com/andresriancho/pico/issues/16)