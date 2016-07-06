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

## Test script

```python
import fau_timer

# The request we send to the server
host = "127.0.0.1"
port = 8080
request_fmt = "GET /users/ HTTP/1.1\r\nAuthorization: %s\r\nHost: %s\r\n\r\n"

token_a = '224a93060c0dd4fb931d05083b4cb7b6a8000000'
token_b = '224a93060c0dd4fb931d05083b4cb7b6a0000000'

request_a = request_fmt % (token_a, host)
request_b = request_fmt % (token_b, host)

# Warmup to fill caches etc...
print "Warmup: send 10 requests\r"
for i in range(10):
        fau_timer.init()
        fau_timer.send_request(host, port, request_a, len(request_a))

times = 10000 # number of request send to the server

# Open file for output
f = open('output.csv', 'w')

# Do the request "times" times
print("Getting samples")

for i in range(times):
        # initialize fau_timer
        fau_timer.init()

        # Send the request and measure the response time
        if i%2 == 0:
                fau_timer.send_request(host, port, request_a, len(request_a))
        else:
                fau_timer.send_request(host, port, request_b, len(request_b))

        # Now get the ticks and the time from fau_timer
        fau_timer.calculate_time()

        # Get the time the request has taken in cpu ticks
        cpu_ticks = fau_timer.get_cpu_ticks()
        print "Request %i: CPU Ticks: %s" % (i, cpu_ticks)

        # Get the response from the server, ignore it, we don't care.
        fau_timer.cdata(fau_timer.get_response(), fau_timer.get_len_read())

        # Write to output file (number_of_request, secret, number_of_ticks)
        if i%2 == 0:
                f.write("%i;%s;%s\n" % (i, token_a, cpu_ticks)) 
        else:
                f.write("%i;%s;%s\n" % (i, token_b, cpu_ticks))

# Close output file       
f.close()
```