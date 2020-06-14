## Writing programs to transmit packets from L2 and L3 for ns3 - Efforts and Results

### Reason why we took this step:
- We suspected that the ns3 stack could be a bottleneck to pump packets at rates close to 10Gbps. 
- Hence we thought that the we can start by pumping packets from L2 and then from L3 and observe the performance if there were any gains or not

### What we did(Efforts):
- First,  we wrote programs that use ns3 APIs directly at L2 and call the `Send` function of L2 directly with a packet in a continuous loop while measuring the throughput in between at every certain interval of time.
- We also modified the DpdkNetDevice to store some variables like packets lost etc. to get a count of packets dropped if any.
- After that, we collected the stats by running this program. The stats were a part of the program itself where we measured the throughput.
- We observed that the DpdkNetDevice was able to saturate the link with full utilization but also that close to 10 Gbps worth of packets were being dropped also. (Meaning it could, in theory, have saturated a 20 Gbps link)
- After this, we wrote program for pumping packets in a loop from L3 of ns3 by using the L3 `Send` function. Here again, we collected stats as a part of the program itself by measuring the throughput of the pumped packets.
- This time it gave us a throughput close to 6-7 Gbps. This might mean that adding a layer(going from L2 to L3) degraded the performance.
- The netmapNetDevice team had written similar programs with L2 and L3 pumping of packets which we used to compare with our results.

### Final Results (Packet Size: 1460B application rate: 10Gbps)
- DpdkNetDevice:
    - L2:9.7 Gbps
    - L3:
    - Application(on/off):

- NetmapNetDevice:
    - L2:8.7 Gbps
    - L3:
    - Application(on/off):
- FdNetDevice:
    - L2:6.7 Gbps
    - L3:
    - Application(on/off):