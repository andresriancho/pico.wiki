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