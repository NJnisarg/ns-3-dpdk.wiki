# Flow Control - Design 1

## Why it is required
If in possible future DpdkNetDevice could pump packets with more than 10Gbps capacity it can overrun NIC buffers and packets can get dropped. To overcome this, there should exist a Flow Control mechanism between the DpdkNetDevice and NIC buffer so that packets arriving at the NIC buffer are not dropped.

## Implementation

### Terms
* **m_txBuffer** → The buffer of dpdk where the packets are written to before they are written to the actual NIC
* **MAX_PKT_BURST** → (Currently set to 64) → Number of packets that can be held in the m_txBuffer (and also the m_rxBuffer)
* **Write function** → The actual function that writes a buffer of a given length to the m_txBuffer as a single packet.
* **NetDeviceQueueInteface (m_queueInterface)** → The Interface object that manages the NetDeviceQueue for the given netdevice
* **NetDeviceQueue (m_queue)** → The Actual NetDeviceQueue object that holds information about the txQueues(transmission Queues). We can get the i-th txQueue by calling m_queueInterface.GetTxQueue(i)
* **HandleTx** → The function that bursts all the packets in the m_txBuffer to the NIC. This function is scheduled to run after a period of m_txTimeout(=2 ms) since the first packet is queued to the m_txBuffer.

### Current implementation
* Currently, the DpdkNetDevice has overwritten the Write function of the FdNetDevice to write the packet buffer to the m_txBuffer of Dpdk.
* The Write function is called by the Send function of the FdNetDevice which in turn is called by the TrafficControlLayer Send function. The TrafficControlLayer Send function is called by the upper layer(L3 → IPv{4,6}). The Send function behaves in the following way:
  * If there is no qDisc attached to the NetDevice, then it directly calls the Send function of the NetDevice
  * If there is a qDisc, then it enqueues the packet and calls the Run function of the qDisc to run it. Running is equivalent to dequeuing packets. Run function at the end calls the Transmit function.
    * The Transmit function calls the Send function of the NetDevice if the qDisc was not stopped by the NetDevice. (Stopping of the NetDevice qDisc is possible only when the Lower layer → L2(NetDevice) is aware of traffic control.)
    * If the qDisc is stopped then the packet it Requeued into the qDisc.
* Currently, the Write function simply drops the packet if the m_txBuffer has been filled up to MAX_PKT_BURST size. Instead, we want the Write function to stop the NetDeviceQueue from transmitting packets when the m_txBuffer is full and we will wake it up again(to send more packet) when we call the HandleTx function and empty our m_txBuffer.
* Also currently the HandleTx function simply writes to the NIC without checking if the write was successful. We will add code to handle re-queuing of dropped packets at m_txBuffer and also we will add code to notify the NetDeviceQueue and wake it up when there is space in the m_txBuffer after running HandleTx.

### Code
[Code Base](https://github.com/NJnisarg/ns-3-dpdk/tree/master)

### Addition of Flow Control

* To incorporate Flow Control, NetDevice Queue is made to utilization via NetDeviceQueueInterface. This NetDeviceQueue is managed by Traffic Control Qdisc.
* Whenever a Write call is made to the DpdkNetDevice, we check if the m_txBuffer is full (=MAX_PKT_BURST length) and if it is full, we do not allow it to write to the m_txBuffer. We also check if the NetDeviceQueue(m_queue) if stopped already, if yes then we don’t allow the Write to happen. If all these conditions pass, then after writing the buffer to the m_txBuffer, we again check if the m_txBuffer has become full, if yes then we stop the NetDeviceQueue(m_queue).
* The function HandleTx writes to the NIC in a burst from the m_txBuffer, it ensures that the m_txBuffer is emptied. Currently, it does not care how many packets were successfully written to the NIC, we have added functionality to check how many packets were successfully written to the NIC, the remaining packets are kept in the m_txBuffer. If the size of the m_txBuffer is less then MAX_PKT_BURST, then we wake up the NetDeviceQueue.

### Why this Approach Failed

* As soon as the m_txBuffer is full (=MAX_PKT_BURST length), the HandleTx() bursts all the packets to the NIC. As a result, the m_txBuffer never reaches its full capacity.
* Even when the size of the packet arriving at the m_txBuffer plus the m_txBuffer buffer exceeds the MAX_PKT_BURST length. The buffer size of MAX_PKT_BURST is burst by the HandleTx and the remaining buffer is enqueued to the m_txBuffer.

### Conclusion

* Flow Control needs to be implemented between the NetDeviceQueue(m_queue) and the NIC. 
* Implementing Flow Control between the m_queue and m_txBuffer does not help as m_txBuffer bursts the packets as soon as it's full.