## Introduction
This page holds the results of the [string comparison](https://github.com/andresriancho/pico/issues/47) tests which were run to understand the potential limitations of byte-per-byte timing side channels.

## Environment
 * Ubuntu 14.04
 * Linux 3.13.0-91-generic #138-Ubuntu SMP Fri Jun 24 17:00:34 UTC 2016 x86_64
 * Quad Core / 64-bit CPU / AMD Phenom(tm) II X4 945 Processor
 * CPU MHz: 800.000
 * `ldd --version`: (Ubuntu EGLIBC 2.19-0ubuntu6.9) 2.19

## String compare

## CPython2.7 Summary
 * Used `Python 2.7.6 (default, Jun 22 2015, 17:58:13)`
 * CPython implements strcmp using [string_richcompare](https://hg.python.org/cpython/file/2.7/Objects/stringobject.c#l1192)

## CPython3 Summary

## Repository
Code used to generate this data can be found at [https://github.com/andresriancho/pico-string-compare-local/tree/master](https://github.com/andresriancho/pico-string-compare-local/tree/master)

## Time Trial data

All numbers are in nanoseconds

| Language | Function        | Lawson (2010)           | i5-3210M - 2.50GHz | Cortex-A8 - 1GHz |
|----------|-----------------|-------------------------|--------------------|------------------|
|          |                 | _per byte_              | _per word_         | _per byte_       |
| C        | memcmp          | 0.719                   | 0.243              | 1.37             |
| C        | strcmp          | -                       | 0.41               | 4.04             |
| Ruby     | str ==          | 0.840                   | 0.36               | 1.75             |
| Python   | str ==          | 1.400                   | 0.224              | 1.48             |
| Java     | String.equals   | 40.594                  | 7.65               | 18.91            |
