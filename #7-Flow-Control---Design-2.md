# Flow Control - Design 2

## Introduction
Learning from the limitations of the first approach. We have implemented Flow Control between NetDeviceQueue and NIC using Dpdk API and Threads.

## Implementation

### Terms
* **rte_eth_tx_descriptor_status()** - The Dpdk API which checks the status of a Tx descriptor in the queue.
* **txRing** - txRing is also referred to as **device queue**, is a ring buffer called transmit ring buffer.  The txRing has descriptors that are pointing to the memory location of a packet in OS. The ring buffer has a base, head, and tail. The descriptors from (head to tail -1) have been transferred to the NIC(hardware) buffer through DMA and also the corresponding packets pointed by those descriptors are also transferred by DMA.
Hence, packets of descriptors from head to tail-1 is under process and should not be altered. Packets can be written from the tail onwards up to the head descriptor.

### Addition of Flow Control
![Flow Diagram 1](https://github.com/NJnisarg/ns-3-dpdk/blob/master/assets/DpDkFlowChart1.png?raw=true)
![Flow Diagram 2](https://github.com/NJnisarg/ns-3-dpdk/blob/master/assets/DpdkFlowChart2.png?raw=true)
![Flow Diagram 3](https://github.com/NJnisarg/ns-3-dpdk/blob/master/assets/DpdkFlowChart3.png?raw=true)

