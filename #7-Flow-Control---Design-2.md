# Flow Control - Design 2

## Introduction
Learning from the limitations of the first approach. We have implemented Flow Control between NetDeviceQueue and NIC using Dpdk API and Threads.

## Implementation

### Terms
* **rte_eth_tx_descriptor_status()** - The Dpdk API which checks the status of a Tx descriptor in the queue.
* **txRing** - txRing is also referred to as **device queue**, is a ring buffer called transmit ring buffer.  The txRing has descriptors that are pointing to the memory location of a packet in OS. The ring buffer has a base, head, and tail. The descriptors from (head to tail -1) have been transferred to the NIC(hardware) buffer through DMA and also the corresponding packets pointed by those descriptors are also transferred by DMA.
Hence, packets of descriptors from head to tail-1 is under process and should not be altered. Packets can be written from the tail onwards up to the head descriptor.

### Code

[Code Base](https://github.com/NJnisarg/ns-3-dpdk/tree/new_design)

### Addition of Flow Control

* THe Dpdk API rte_eth_tx_descriptor_status takes offset value from the tail pointer as one of the parameters and returns an int value  RTE_ETH_TX_DESC_DONE => 1 if the slot is available at the tail pointer. Therefore, rte_eth_tx_descriptor_status can be used to check if the txRing buffer is empty or full.
* The Netdevice Queue can then be stopped and waked up using this API.
* Normal enqueueing of packets from m_txbuffer to txRing through bursts mechanism is allowed.
* As soon as, packet loss happens an error callback function RequeueErrCallback is called which re-queues the dropped packets, stops the m_queue (Qdisc), and starts a System Thread. 
* The thread checks for the availability of the empty slot in the txRing using rte_eth_tx_descriptor_status function. When rte_eth_tx_descriptor_status returns 1, the thread wakes up the m_queue (Qdisc) and gets terminated. 
* The working of the code is explained through the below diagram.
![Flow Diagram 1](https://github.com/NJnisarg/ns-3-dpdk/blob/master/assets/DpDkFlowChart1.png?raw=true "Figure 1")
* If Space is not available, Qdisc is stopped. The polling thread is started as depicted in the Figure 3.
![Flow Diagram 2](https://github.com/NJnisarg/ns-3-dpdk/blob/master/assets/DpdkFlowChart2.png?raw=true "Figure 2")
* The dropped packets are requeued if any as depicted in Figure 2.
![Flow Diagram 3](https://github.com/NJnisarg/ns-3-dpdk/blob/master/assets/DpdkFlowChart3.png?raw=true "Figure 3")

