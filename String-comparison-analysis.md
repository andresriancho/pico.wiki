## Introduction
This page holds the results of the [string comparison](https://github.com/andresriancho/pico/issues/47) tests which were run to understand the potential limitations of byte-per-byte timing side channels.

## Pico data

All numbers are in nanoseconds

| Language | Function        | AMD Phenom(tm) II X4 945 Processor - 3.00GHz |
|----------|-----------------|----------------------------------------------|
| C        | memcmp          |                                              |
| C        | strcmp          |                                              |
| Ruby     | str ==          |                                              |
| Python 2.7.6   | str ==          | 0.505 [*](https://github.com/andresriancho/pico-string-compare-local/tree/master/python2.7#analysis)                                    |
| Python 3.4.3   | unicode ==          |                                     |
| Java     | String.equals   |                                              |

## Lawson data

All numbers are in nanoseconds

| Language | Function        | Lawson (2010)           |
|----------|-----------------|-------------------------|
|          |                 | _per byte_              |
| C        | memcmp          | 0.719                   |
| C        | strcmp          | -                       |
| Ruby     | str ==          | 0.840                   |
| Python   | str ==          | 1.400                   |
| Java     | String.equals   | 40.594                  |


## Time Trial data

All numbers are in nanoseconds

| Language | Function        | i5-3210M - 2.50GHz | [Cortex-A8 - 1GHz](https://en.wikipedia.org/wiki/ARM_Cortex-A8) |
|----------|-----------------|--------------------|------------------|
|          |                 | _per word_         | _per byte_       |
| C        | memcmp          | 0.243              | 1.37             |
| C        | strcmp          | 0.41               | 4.04             |
| Ruby     | str ==          | 0.36               | 1.75             |
| Python   | str ==          | 0.224              | 1.48             |
| Java     | String.equals   | 7.65               | 18.91            |

## Analysis
 * [CPython 2.7](https://github.com/andresriancho/pico-string-compare-local/tree/master/python2.7)

## Repository
Code used to generate this data can be found at [pico-string-compare-local](https://github.com/andresriancho/pico-string-compare-local/tree/master)
