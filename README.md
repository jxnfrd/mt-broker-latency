# Measured MetaTrader Broker Latency Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25453843.svg)](https://doi.org/10.5281/zenodo.25453843)

Real TCP round-trip times from the nearest cloud region to **5,158 live MT4/MT5 broker servers**
across **2,522 brokers**, measured 2026-08-09 to 2026-09-01. Every row is dated.

Source and full method: **https://metatrader-vps.com/vps-hosting/latency-dataset/**

## File

`broker-latency.csv` (5,158 rows)

| column | meaning |
|---|---|
| `broker_server` | MT4/MT5 server name as shown in the terminal login dialog |
| `broker_company` | legal entity that operates the server |
| `platform` | `MT4` or `MT5` |
| `vps_city`, `vps_country` | the sellable region that was geographically closest to the server |
| `measured_tcp_ms` | TCP handshake RTT from a probe in that region to the server's published host:port |
| `measured_date` | date of the retained measurement |

## Method, in short

- TCP connect to the broker's own published host and port. Not ICMP, not a ping to our network.
- Three passes; the best-region figure per server is kept. The full 16,617-pairing region x
  server matrix is not published.
- Validated against MetaTrader's own reported round-trip on 10 live MT5 terminals running on the
  same machine as the probe: 8 of 10 within 10 ms, median difference +1.3 ms.
- **Known failure mode:** MT4/MT5 often connect to an *access* server that redirects to a
  different trade server. Where the access point is far from the matching engine the figure reads
  worse than the trader's real connection (observed: 162 ms measured, 8 ms real). Not corrected.
- **Error direction is consistent:** the TCP figure reads higher than terminal ping, effectively
  never meaningfully lower. Every number is a conservative upper bound.
- Excluded: servers whose published address is a private/reserved IP, and servers that stopped
  answering across all three passes.

## Distribution

| | |
|---|---|
| median best-region RTT | 2.0 ms |
| within 1 ms | 731 (14%) |
| within 2 ms | 2,697 (52%) |
| within 5 ms | 4,097 (79%) |
| within 10 ms | 4,423 (85%) |
| over 100 ms from the best region | 80 |

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution required. Suggested form:

> metatraderVPS (2026). Measured MetaTrader Broker Latency Dataset.
> Retrieved from https://metatrader-vps.com/vps-hosting/latency-dataset/

Corrections and re-measurement requests: open an issue.

Mirrors: [Zenodo (DOI)](https://doi.org/10.5281/zenodo.25453843) · [Kaggle](https://www.kaggle.com/datasets/metatradervpscom/measured-metatrader-broker-latency)

## Cite

metatraderVPS (2026). *Measured MetaTrader Broker Latency Dataset* (Version 2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25453843
