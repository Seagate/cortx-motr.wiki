
This page is created for the CORTX Open Source community. This page provides information for all the upcoming trainings. 
The CORTX-Community can join the upcoming training using the provided invite or view the recordings of previously recorded sessions. For preparation materials, see [CORTX Training](https://seagatetechnology.sharepoint.com/:f:/r/sites/gteamdrv1/tdrive1224/Training/CORTX%20Training?csf=1&web=1&e=5RaLve). 

|Date   |Training Agenda  |Presenter    |Invite    |Presentation Link    |Recording Link    |Prep Material       |
|-------|-----------------|-------------|----------|---------------------|------------------|--------------------|
|04-Feb-2021 |**Motr Libraries** |Nikita    |          |[Presentation](https://github.com/Seagate/cortx-motr/blob/documentation/doc/lib/index.rst)     |[Recording](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Training/CORTX%20Training/Motr%20Deep%20Dive%20Sessions%20-%20Feb%202021/Recording/Motr%20Deep%20Dive%20Session%20-%204-Feb-2021.mp4?csf=1&web=1&e=IH9tam)         |Motr libraris source code/headers|
|09-Feb-2021 |**DTM Design** |Anatoliy      |          |[Presentation](https://github.com/Seagate/cortx-motr/blob/documentation/doc/dev/dtm/dtm-hld.org)         |[Recording](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Training/CORTX%20Training/Motr%20Deep%20Dive%20Sessions%20-%20Feb%202021/Recording/Motr%20Deep%20Dive%20Sessions-9-Feb-2021.mp4?csf=1&web=1&e=u9MUqI)         |                    |
|       |Metadata DTM     |             |          |                     |                  |                    |
|       |Data DTM         |             |          |                     |                  |                    |
|       |Performance implication|             |          |                     |                  |                    |
|       |Using special hardware to speed-up performance|          |        |                     |            |            |
|16-Feb-2021  |**State machines, ASTs, and localities** |Nikita | |[Presentation](https://github.com/Seagate/cortx-motr/blob/documentation/doc/sm/index.rst)  |[Recording](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Training/CORTX%20Training/Motr%20Deep%20Dive%20Sessions%20-%20Feb%202021/Recording/Motr%20Deep%20Dive%20Sessions-16-Feb-2021.mp4?csf=1&web=1&e=W82wDm)  | |
|18-Feb-2021  |**RPC and FOPs** |Madhav    |           |[Presentation](https://seagatetechnology.sharepoint.com/sites/gteamdrv1/tdrive1224/Training/Forms/AllItems.aspx?id=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FTraining%2FCORTX%20Training%2FMotr%20Deep%20Dive%20Sessions%20%2D%20Feb%202021%2FRecording%2FRPC%2Ditem%2Dsession%20%2D%2018%2DFeb%2D21%2Etxt&parent=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FTraining%2FCORTX%20Training%2FMotr%20Deep%20Dive%20Sessions%20%2D%20Feb%202021%2FRecording&p=true&originalPath=aHR0cHM6Ly9zZWFnYXRldGVjaG5vbG9neS5zaGFyZXBvaW50LmNvbS86dDovcy9ndGVhbWRydjEvdGRyaXZlMTIyNC9FYU5Jb0hPaW5pSkVyMnBWeEMzWDdIb0JUMnhPWTdEbXh1bzZFZ3N5OVlOQmlnP3J0aW1lPTNHUGM5X3JoMkVn)         |[Recording](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Training/CORTX%20Training/Motr%20Deep%20Dive%20Sessions%20-%20Feb%202021/Recording/Motr%20Deep%20Dive%20Sessions-18-Feb-21.mp4?csf=1&web=1&e=uiGoWn)         |                    |
|       |Coalescing of RPC request|             |          |                     |                  |                    |
|       |Possible improvements|             |          |                     |                  |                    |
|       |Timeout and error handling|             |          |                     |                  |                    |
|       |Deadlock detection|             |          |                     |                  |                    |
|       |xcode| Nikita |             |          |                     |                  |                    |
|23-Feb-2021  |**Request handler, FOM** |Madhav, Nikita  | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics)|[Presentation](https://github.com/Seagate/cortx-motr/wiki/Motr-Deep-Dive-Sessions) | [Recording](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Training/CORTX%20Training/Motr%20Deep%20Dive%20Sessions%20-%20Feb%202021/Recording/Motr%20Deep%20Dive%20Sessions-23-Feb-21.mp4?csf=1&web=1&e=bpQuQK)  | [LNet, m0net, RPC, REQH flow training by Anatoliy](https://seagatetechnology.sharepoint.com/:v:/r/sites/gteamdrv1/tdrive1224/Shared%20Documents/Components/Motr/recordings%20of%20technical%20sessions%20by%20Anatoliy/lnet_m0net_rpc_reqhandler_flow-20200529%201105-1.mp4?csf=1&web=1&e=dzZ4jd)|
|       |Queuing of IOs in motr?|             |          |                     |                  |                    |
|       |Adding support to stop processing new IOs and keep adding them to queue. (queue non-volatile?)|    | |     ||   |
|       |Types of FOM |             |          |                     |                  |                    |
|       |1. Read FOM  |             |          |                     |                  |                    |
|       |2. Write FOM |             |          |                     |                  |                    |
|       |3. CAS FOM etc |             |          |                     |                  |                    |
|       |FOM Scheduling and AST |             |          |                     |                  |                    |
|       |Advantages and disadvantages of AST| Nikita    |       |     |                 |                    |
|       |Possible design alternatives to AST| Nikita    |       |     |                  |                   |
|25-Feb-2021  |  **Transaction** |Anatoliy     | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |[Presentation]() | [Recording](https://seagatetechnology.sharepoint.com/sites/gteamdrv1/tdrive1224/Training/Forms/AllItems.aspx?id=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FTraining%2FCORTX%20Training%2FMotr%20Deep%20Dive%20Sessions%20%2D%20Feb%202021%2FRecording%2FMotr%20Deep%20Dive%20Sessions%2D25%2DFeb%2D21%2Emp4&parent=%2Fsites%2Fgteamdrv1%2Ftdrive1224%2FTraining%2FCORTX%20Training%2FMotr%20Deep%20Dive%20Sessions%20%2D%20Feb%202021%2FRecording&p=true&originalPath=aHR0cHM6Ly9zZWFnYXRldGVjaG5vbG9neS5zaGFyZXBvaW50LmNvbS86djovcy9ndGVhbWRydjEvdGRyaXZlMTIyNC9FZGp0eXVPMUkzNUhyd09jcmltSnlxOEJCWlNiUk9LX0FrWkJvVkdoUG1iTmhBP3J0aW1lPXUyRkhkX3ZoMkVn)  |                    |
|       | Interface, high-level model of data flows inside BE        |         |     |            |       |                    |
|       | Why do we need BE         |         |     |            |       |                    |
|09-Mar-2021  |  **Transaction** |Anatoliy     | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                    |
|       | Write Log Ahead, FOL conceptual view  |          |          |                |              |                    |
|       | Logging Structure |             |          |                     |                  |                    |
|       | Group and its impact on performance |             |          |              |             |                    |
|       | Stob IO performance for transactions and how it can be speed up |             |          |            |              |                    |
|       | Use of SSDs for metadata |             |          |                     |                  |                    |
|       | Credit Calculations |             |          |                     |                  |                    |
|TBD    |**Layouts and Pool Versions** |Nikita  |           |         |         |                    |
|       | Formulaic Pool Versions Details  |          |          |                |              |                    |
|       | Switching Policy |             |          |                     |                  |                    |
|       | Write object flow end-to-end |             |          |                     |                  |                    |
|       |    Code flow and important data structure |             |          |            |              |                    |
|       | Read object flow end-to-end |             |          |                     |                  |                    |
|       |    Code flow and important data structure |             |          |            |              |                    |
|TBD    |**Metadata operation flow for following use case** |Nikita  |           |         |         |                    |
|       | Reads (lookup)  |          |          |                |              |                    |
|       | Write (lookup and update) |             |          |                     |                  |                    |
|       | DIX Put |             |          |                     |                  |                    |
|       | DIX Get |             |          |            |              |                    |
|       | DIX Delete |             |          |                     |                  |                    |
|TBD      |  **Resource Manager** |Nikita     | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                    |
|       | RM Selection if current one goes down  |          |          |                |              |                    |
|       | Use case for read and write |             |          |                     |                  |                    |
|       | Resource Locking and failure handling |             |          |              |             |                    |
| TBD      |  **Confd** |Nikita     | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                    |
|       | Topology and its mapping with motr data structure  |          |          |            |            |                |
|       | How the data structure gets update with HA events |           |          |            |            |                |
|       | Types of external Hare Event Motr process |             |          |              |             |                    |
| TBD     |  **Motr Client (Clovis) and its functionality** |Madhav   | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                 |
| TBD     |  **B-Tree in Motr** |Nikita     | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                    |
|       | Current structure  |          |          |            |            |                |
|       | Typical B-Tree node addition, removal and its add operation to transaction |           |          |            |            |                |
|       | Basic B-Tree operation standard can we separate them from motr action and database |             |          |              |             |                    |
|       | Can we get rid of volatile files from node? will help in Swap Space Task  |          |          |            |            |                |
|       | Credit calculations |           |          |            |            |                |
|       | New B-Tree Design |             |          |              |             |                    |
| TBD     |  **Balloc** |Huanghua, Shashank   | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                    |
|       | Current Algo  |          |          |            |            |                |
|       | Possible new algo and limitations |           |          |            |            |                |
|       | Best choice for our workload |             |          |              |             |                    |
| |         |          |          |            |              |                    |
|23-Mar-2021  |  **SNS Repair**  |Nikita   | [INVITE](https://github.com/Seagate/cortx/blob/main/doc/meetings/Motr%20Deep%20Dive%20Sessions.ics) |            |              |                    |
|       | Current Design  |          |          |            |            |                |
|       | Data Rebalance |           |          |            |            |                |
|       | Metadata Rebalance |             |          |              |             |                    |
|       | Sliding Window Protocol advantage/disadvantage  |          |          |            |            |                |
|       |  **Parity declustering** |Nikita   |          |            |              |                    |
|       |  **Debugging tools and techniques** |Anatoliy   |          |            |              |Hua has link to recording for debugging dix related issue by Anatoliy |


