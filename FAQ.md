## Why is `pico` not detecting a timing side channel I know exists?

The most common answers (ordered by likelihood):

 * The time difference between the two test cases is too short and the network + OS [jitter](https://en.wikipedia.org/wiki/Jitter#Packet_jitter_in_computer_networks) is too high.
 * The statistical models implemented by `pico` are not good enough to detect the time difference
 * You're not properly configuring `pico`. Read the `--help` again
 * A programming bug which should be reported [here](https://github.com/andresriancho/pico/issues)

## How do I reduce `jitter`?

When running from your local Internet connection:

 * Use a cable to connect to your cable-modem. Avoid WiFi connections.
 * Make sure no other computer is sharing your internet connection
 * Use a fast internet connection
 * Stop *all processes* (yes, even the browser) and crontabs in the computer running `pico`
 * Add `idle=poll` to the kernel parameters

Advanced users:

 * Spawn an EC2 instance (medium size or greater have better network connections) and run your tests from there. If the target doesn't use Amazon, try to find out if it's possible to get access to an instance in the same data center and then run your tests from there.

Internet of Things:

 * IoT devices use very slow CPUs. Try to reduce the number of HTTP requests per second sent by `pico`.
