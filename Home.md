## Results for validation of ns-3 TCP New Reno with Linux Reno

**Following toplogy was used for the validation:**

![](images/dumbbell.png)


**Configuration:**

|  Parameter                           |  Value                              |
| ------------------------------------ | ----------------------------------- |
| Application                          | Bulk Send (Unlimited Traffic)       |
| Transport Protocol                   | TCP New Reno                        |
| Queue Disc                           | FIFO                                |
| Packet Size                          | 524 bytes payload (578 bytes total) |
| Simulation Time                      | 10 to 300 seconds                   |
| SACK                                 | Enable                              |
| Window Scaling                       | Enable                              |
| FACK (For Linux stack)               | Disable                             |
| DSACK (For Linux stack)              | Disable                             |
| Delay Ack Count                      | 1                                   |
| Initial Congestion Window            | 10                                  |
| Receive Buffer Size (For ns-3 stack) | 1MB                                 |
| Send Buffer Size (For ns-3 stack)    | 1MB                                 |

**Congestion Window Graph for Sender:**

![](images/CwndA.png)


**Queue Length Graph for Outgoing Link of Router 1:**

![](images/queueSize.png)
