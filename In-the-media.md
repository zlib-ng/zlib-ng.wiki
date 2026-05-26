## Benchmarks
8 May 2026 - Python - https://www.man.com/technology/faster-python
```
Overall, zlib-ng compression is twice as fast as zlib at each level, or approximately 3 times as fast when comparing equivalent output size.
zlib-ng decompresses about twice as fast as zlib at each level.
CRC performance is orders of magnitude faster with zlib-ng.
I hope this encourages Linux distributions (RHEL, Debian, Ubuntu) to switch to zlib-ng.
```

3 Jun 2025 - Red Hat - https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/considerations_in_adopting_rhel_10/compilers-and-development-tools
```
The zlib-ng library provides substantial performance improvements and, therefore, RHEL 10 replaces the traditional zlib implementation with zlib-ng.

Result of benchmarks with zlib-ng 2.2.3 :
Decompression is 378% faster than with zlib.
Compression is 423% faster than with zlib.
```

11 Jan 2021 - Amazon - [Improving zlib cloudflare and comparing performance with other zlib forks](https://aws.amazon.com/blogs/opensource/improving-zlib-cloudflare-and-comparing-performance-with-other-zlib-forks/)
 <sup><br> * Focuses on zlib-cloudflare and zlib-madler only.</sup>
 <sup><br> * Includes zlib-ng in benchmarks, where zlib-ng beats everyone in most of shown compression speed tests.</sup><BR><BR>

27 May 2016 - Cbloom Rants - [PS4 Battle : MiniZ vs Zlib-NG vs ZStd vs Brotli vs Oodle](http://cbloomrants.blogspot.com/2016/05/ps4-battle-miniz-vs-zlib-ng-vs-zstd-vs.html)
  <sup><br> * Only known benchmark against zstd.</sup><BR><BR>

18 Sep 2015 - Squash Compression Benchmark - https://quixdb.github.io/squash-benchmark/
 <sup><br> * Benchmarks of a very old zlib-ng, ignored our advice, so runs with all optimizations disabled, resulting in speeds nearly equal to zlib.</sup>

## Detailed articles / papers
- None yet

## Short articles
27 Nov 2025 - Phoronix - [Zlib-ng 2.3.1 Released With More CPU Performance Optimizations](https://www.phoronix.com/news/zlib-ng-2.3.1-Released)<BR>
&nbsp; 1 Jan 2025 - Phoronix - [Zlib-ng 2.2.3 Rings In The New Year With ~17.8% Faster Inflate For AVX2](https://www.phoronix.com/news/zlib-ng-2.2.3-Released)<BR>
19 Jun 2024 - Phoronix - [Zlib-ng 2.2 Speeds Up Compression By ~12% On x86_64 CPUs](https://www.phoronix.com/news/zlib-2.2-RC1)<BR>
22 Oct 2023 - Phoronix - [Zlib-ng 2.1.4 Brings LoongArch Port, New RISC-V & ARM Optimizations](https://www.phoronix.com/news/zlib-ng-2.1.4)<BR>
28 Apr 2023 - Phoronix - [Zlib "Next Generation" Preparing Massive Decompression Speed-Up](https://www.phoronix.com/news/Zlib-ng-2.1-Beta)<BR>
16 Mar 2021 - Phoronix - [Zlib-ng 2.0 Released As More Performant + Modern Zlib Fork](https://www.phoronix.com/scan.php?page=news_item&px=zlib-ng-2.0)

## Forum posts
14 Nov 2023 - Hacker News - [Fedora 40: Transition to Zlib-ng as compatible replacement for Zlib](https://news.ycombinator.com/item?id=38257860)<BR>
17 Mar 2021 - OpenNET - [First stable release of zlib-ng, a high-performance fork of zlib](http://opennet.ru/opennews/art.shtml?num=54775)<BR>
05 Jun 2015 - OpenNET - [The zlib-ng project develops a high-performance fork of zlib](https://www.opennet.ru/opennews/art.shtml?num=42374)<BR>
05 Jun 2015 - Hacker News - [Zlib-ng: a performance-oriented fork of zlib](https://news.ycombinator.com/item?id=9664655)

