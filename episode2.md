Full Aware - AI Homelab

# Hardware Overview:
## Dell R740 NAS Server

  Model: Dell PowerEdge R740
  Processors: 2 x Intel Xeon Gold 6132
  Cores per Processor: 14
  Total Cores: 28
  Threads per Processor: 28
  Total Threads: 56
  RAM: 256 GB
  Storage: 2TB NVME
  Hypervisor: Proxmox 9.x

## NETGEAR 8-Port Gigabit Ethernet Unmanaged PoE Switch (GS108PP)

https://www.amazon.com/dp/B07788WK5V?th=1

# Network Storage Testing

We will establish baseline network storage performance metrics for future S3 object storage integration and AI memory management architectural decisions.

## Testing Tools

- iperf3 - Network throughput testing
- dd - Disk I/O testing
- rsync - Real-world transfer speeds
- Python scripts - Custom AI-specific scenarios

## Metrics to Measure

- Network throughput (Gbps)
- Storage I/O (MB/s, IOPS)
- Latency
- Real-world transfer speeds

## Test Scenarios

- Large file transfers (simulating AI model weights, datasets)
- Small file transfers (simulating memory chunks, embeddings)
- Sequential vs. random I/O
- Read/write speeds from MacBook to NAS

