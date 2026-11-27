# Server Tuning Baseline (Ubuntu + XFCE4)

- **Hardware:** 12 GB RAM / 500 GB Storage
- **Updates:** Kept Wazuh APT repository enabled to run latest releases and practice live upgrade troubleshooting.
- **Indexer Heap:** Tuned `/etc/wazuh-indexer/jvm.options` to `-Xms4g` / `-Xmx4g` to balance OpenSearch performance with XFCE4 overhead.
- **Uptime:** Configured host power settings to disable sleep and suspend for continuous log ingestion.
- **Log Retention:** Applied 60-day ISM deletion policy (`configs/ism-retention-60d.json`) to `wazuh-alerts-*`.
