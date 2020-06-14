## This Wiki page explains the testbed setup for the 10Gbps tests

 - The setup includes two Virtual Machines(Generator and SUT) with two 10Gbps ports each.
 - The VMs directly access the NICs on the physical machine using PCI passthrough which ensures there is no overhead caused due to the virtualization.
 - The NICs on both machines are connected end-to-end.
 - The Generator is used as the sender and SUT is where ns3-dpdk is running.

 - Here is a pictorial representation of the topology.

                                  Topology
                  _________________________________________
                 |                                         |
                 |                  Host                   |
                 |     _____________     _____________     |
                 |    |             |   |             |    |
                 |    |             |   |             |    |
                 |    |             |   |             |    |
                 |    |  Generator  |   |     SUT     |    |
                 |    |             |   |             |    |
                 |    |             |   |             |    |
                 |    |_____________|   |_____________|    |
                 |         1   3             4   2         |
                 |         |   |             |   |         |
                 |_________|___|_____________|___|_________|
                           |   |             |   |
                           |   |_____________|   |
                           |          A          |
                           |_____________________|
                                      B