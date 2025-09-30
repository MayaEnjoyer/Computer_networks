<h1 align="center">
 <img src="images/intro1.png">
  <br />
Exploring Networking with Cisco Packet Tracer
</h1>

#### In this work, we will do laboratory work on computer networks. This work was created for the purpose of educational content, as an assignment for the discipline "Cloud Technologies" of the Kyiv College of Communications.

>The work was performed by: Bilous Maya, Hubar Maksym, Slyusarchuk Anton, Mykhalyov Vladislav

---

![Computer networks](images/Cloud_Computing1.gif)

#### Before we begin working on the lab assignment, let's compile a glossary of terms.

>Performed by Mykhalyov Vladislav:

<h1 align="center">

    Glossary of terms:

</h1>

| Term (EN)                    | Термін (укр.)                       | Definition (EN)                                                                                                                                             |
|------------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Simulation Mode              | Режим симуляції                     | Packet Tracer mode that slows network time so you can step through events, visualize packet paths, and inspect PDUs at each OSI/TCP-IP layer.               |
| Realtime Mode                | Режим реального часу                | The default continuous-run mode where configurations take effect immediately and metrics reflect near real-time behavior.                                   |
| Protocol Data Unit (PDU)     | Протокольна одиниця даних (PDU)     | A layer-specific unit of data (bit/frame/packet/segment) representing headers and payload as processed by that layer.                                       |
| Physical Mode (View)         | Фізичний режим                      | A physical-topology view (racks, rooms, buildings, cabling) used to model wiring and placement beyond the logical diagram.                                  |
| Activity Wizard              | Майстер завдань                     | Authoring tool for graded labs with instructions, initial/answer networks, variables, and automated scoring/assessment.                                     |
| Multiuser Mode               | Багатокористувацький режим          | Feature that connects multiple Packet Tracer instances so separate topologies can exchange traffic and be worked on collaboratively.                        |
| VLAN                         | Віртуальна локальна мережа (VLAN)   | Logical segmentation of a switched L2 network into separate broadcast domains independent of physical location.                                             |
| Trunk (802.1Q)               | Транк (802.1Q)                      | A tagged point-to-point link that carries traffic for multiple VLANs over a single physical interface using IEEE 802.1Q.                                    |
| Inter-VLAN Routing           | МіжVLAN-маршрутизація               | L3 forwarding between VLANs using a router-on-a-stick or switch virtual interfaces (SVIs) on a multilayer switch.                                           |
| DHCP                         | DHCP (динамічна конфігурація хоста) | Client–server protocol that automatically leases IP configuration (address, mask, gateway, DNS) with time-bounded leases.                                   |
| DNS                          | Система доменних імен (DNS)         | Hierarchical distributed naming system that resolves domain names to IP addresses via recursive/iterative queries and caching.                              |
| ARP                          | Протокол визначення адрес (ARP)     | Protocol that maps an IPv4 address to a MAC address using broadcasts and maintains an ARP cache for subsequent frames.                                      |
| NAT                          | Трансляція мережевих адрес (NAT)    | Translation of internal private IPs to external public IPs at a boundary device; includes static and dynamic variants.                                      |
| PAT (NAT Overload)           | Трансляція адрес і портів (PAT)     | Many-to-one NAT that multiplexes multiple internal hosts behind a single public IP by rewriting source transport ports.                                     |
| ACL                          | Список контролю доступу (ACL)       | Ordered permit/deny statements evaluated top-down to match packet fields and enforce security or traffic policy.                                            |
| MAC Address Table            | Таблиця MAC-адрес                   | The switch’s learned mapping of MAC addresses to ports with aging; enables precise unicast forwarding and limits floods.                                    |
| Spanning Tree Protocol (STP) | Протокол остовного дерева (STP)     | L2 loop-prevention protocol that elects a root bridge and blocks redundant paths, forming a loop-free tree via BPDUs.                                       |
| EtherChannel (LACP/PAgP)     | Агрегування каналів (EtherChannel)  | Link aggregation that bundles multiple parallel links into one logical port-channel for higher throughput and resiliency; LACP is IEEE 802.3ad.             |
| Default Gateway              | Типовий шлюз                        | The next-hop router a host uses to reach nonlocal subnets when no more specific route exists.                                                               |
| Administrative Distance (AD) | Адміністративна відстань            | Numeric preference of a routing source—lower AD is more trusted—used to choose among competing routes in the routing table.                                 |
| Packet Tracer                | Packet Tracer                       | A Cisco network simulation environment used to model, test, visualize, and learn networking technologies.                                                   |
| Network topology             | Мережева топологія                  | The logical/physical arrangement of devices and links in a network (e.g., star, ring, bus, mesh) and how they interconnect.                                 |
| IP Address                   | IP-адреса                           | A unique numerical identifier assigned to a device on an IP network, used for addressing and routing packets.                                               |
| Subnet mask                  | Маска підмережі                     | A bit mask that, combined with an IP address, defines the network and host portions of the address space.                                                   |
| Default gateway              | Шлюз за замовчуванням               | The device (typically a router) that forwards traffic from a local network to external networks when no more specific route exists.                         |
| Switch                       | Комутатор                           | A Layer-2 device that connects multiple hosts within a LAN and forwards Ethernet frames based on learned MAC addresses.                                     |
| Router                       | Маршрутизатор                       | A Layer-3 device that interconnects different IP networks and forwards packets according to routing tables and policies.                                    |
| MAC Address                  | MAC-адреса                          | A globally unique hardware identifier (typically 48-bit) assigned to a network interface for link-layer communication.                                      |
| Simulation mode              | Режим симуляції                     | Packet Tracer feature that slows and visualizes traffic, allowing step-by-step inspection of PDUs across OSI layers.                                        |
| Ping                         | Ping                                | A reachability and latency test that sends ICMP Echo Requests and measures the Echo Replies (loss and round-trip time).                                     |


### Now after the dictionary we can move on to doing the laboratory work:

>Performed by Bilous Maya:

<h1 align="center">

    Laboratory work #1:

</h1>

#### Topic: Packet Tracer - Examine Packets in the Small Office

#### Objectives:
1) Create a Simple PDU in Simulation Mode.
2)  View Contents of PDUs.
3)  Create a Complex PDU in Simulation Mode.

### In this lab, we will use simulation mode to create PDUs to investigate network functionality.

---

### The first thing we will need to do is Create a Simple PDU in Simulation Mode.

#### What is Simple PDU in Packet Trace anyway?
Simple PDU in Packet Tracer is a ready-made “simplified telegram” of the ICMP Echo (ping) type, which we “click” from the source to the destination. Then in Simulation mode we step by step run through the events and see how ARP resolution of MAC addresses occurs first, and then ICMP Echo/Reply.
This way we learn to read events in the Event List, understand why the first ping often waits for ARP, and how packets move port-by-port.

#### Before starting work, it is imperative to configure the correct view of the working field, namely, launch Cisco Packet Tracer and open the activity file and in the upper left corner make sure that the Logical tab (not Physical) is selected.

![Computer networks](images/Computer_networks1.png)

#### Then we need to double-click on the Office block (or once and click the “Go to…” button in the upper right corner of the container). After that, we should see the local office diagram with devices like Office-Admin PC, Printer0, switch, etc.:

![Computer networks](images/Computer_networks2.png)

#### Next we need to switch to Simulation mode, to do this we need to click the Simulation switch in the lower right corner of the Packet Tracer window. After that, the Simulation Panel will open. At the top of the panel is the Event List, below are the Play Controls (control buttons: Play, Auto Capture/Play, Capture/Forward, Reset Simulation, etc.).

>Switching to Simulation pauses all traffic in Realtime, and events now move only according to our command.

![Computer networks](images/Computer_networks3.png)

#### Then we need to create a Simple PDU, to do this in the top toolbar we need to click Add Simple PDU (the icon of a closed envelope with a plus). After that we need to first click on Office-Admin, then on Printer0. After that, envelopes will appear near the source - this is the “outgoing telegram”. And in the Event List we will see the first records (events).

![Computer networks](images/Computer_networks4.png)

#### Next we need to play the packet traffic, to do this we need to click Capture/Forward in the Play Controls block
#### Each click will make one simulation step. After clicking, we need to observe. In the first steps we will see ARP Request (broadcast) from PC, ARP Reply from target/switch/other host — in the Event List these are separate lines, and in the diagram the “envelope” jumps port-by-port.

![Computer networks](images/Computer_networks5.png)

#### After ARP we will see ICMP Echo (ping) from Office-Admin to Printer0 and ICMP Echo Reply in response. Each jump adds a line to the Event List (protocol type, time, source, destination).

![Computer networks](images/Computer_networks6.png)

#### Next, we just need to keep pressing Capture/Forward until the ICMP Echo Reply returns to Office-Admin (which means the ping is successful).

![Computer networks](images/Computer_networks7.png)

![Computer networks](images/Computer_networks8.png)

#### After that, we will need to quickly press Capture/Forward a few more times until the window appears: `Buffer Full — Cisco Packet Tracer`. After that, in the pop-up window, we need to click View Previous Events — after which we will be able to view what has already been accumulated in the Event List.

![Computer networks](images/Computer_networks9.png)

![Computer networks](images/Computer_networks10.png)

### Next, we move on to viewing information about PDUs in the Event List.

#### In order to do this, we need to open the event with the first ICMP packet. To do this, in the Simulation Panel, in the Event List table, in the Type column, click on the first ICMP type event (this will be the first ICMP Echo created by a simple PDU).

![Computer networks](images/Computer_networks11.png)

#### Next, we need to make sure that the OSI Model tab is active. To do this, in Outbound PDU at Layer 3, we need to see that this is an outgoing L3 PDU. We need to pay attention to:

- Source IPv4 Address: IP address of Office-Admin (sender).

- Destination IPv4 Address: IP address of Printer0 (recipient).

![Computer networks](images/Computer_networks12.png)

Then after that we need to go to the Outbound PDU Details tab - here you will see the protocol header fields. It is on this tab that it is easy to track how only the link headers (MAC) change on different nodes, while the IP addresses remain constant throughout the path.

![Computer networks](images/Computer_networks13.png)

> After viewing, we simply close this window and view other events in the list. To do this, simply click on the other Event List rows in sequence and view their PDU Information.

#### After we have looked at everything, all that remains for us is to delete the simple PDU. To do this, we need to click Delete twice at the bottom of the Simulation Panel (where the Play Controls are) - this will delete the Simple PDU and clear the Event List. If necessary, you can click Reset Simulation to completely return to the original state and repeat the steps.

![Computer networks](images/Computer_networks14.png)

![Computer networks](images/Computer_networks15.png)

####  Next we need to add Complex PDU (pings from PC to target node). To do this we first need to make sure that we are in Simulation Mode. Then in the top toolbar we need to click on the open envelope icon — Add Complex PDU, and click on Office-Admin — this will be the source after which the Create Complex PDU window will appear, do not close it.
####  Next we need to click on the destination node, I generally recommended LAP (Laptop), but in our task it is Printer0 so we click on it.
####  After that in the Create Complex PDU window the Destination IP Address field will automatically be filled with the IP address of the selected node.

![Computer networks](images/Computer_networks17.png)

#### Next we need to configure Complex PDU: ping every 5 seconds, to do this we need to see in the Create Complex PDU window that PING is selected in the Application field, then enter: 1234 in the Sequence Number field, in the Simulation Settings section we need to check the Periodic checkbox. And in the Interval field set 5 (seconds).

![Computer networks](images/Computer_networks18.png)

#### Next, we need to click Create PDU, after which the first ICMP packet will appear in the Event List, and above Office-Admin we will be able to see a small envelope icon (indicator of the Complex PDU source).

![Computer networks](images/Computer_networks19.png)

#### But at the end, all we have to do is click the Play button in the Simulation Panel and watch the packets pass through the network.
#### New ICMP lines (new pings) will appear in the Event List every 5 seconds. And to stop this, we need to click the Play button again.

![Computer networks](images/Computer_networks20.gif)

![Computer networks](images/Computer_networks21.png)

---

>Performed by Slyusarchuk Anton: 

<h1 align="center">

    Laboratory work #2:

</h1>

#### Topic: Packet Tracer - Edit Topologies 

#### Objectives:
1)  Add an Additional Switch to the Rack in the Office Network.
2)  Connect a PC to the Office Network.
3)  Work with Clusters.
4) Add a Second Home Cluster to the Network.

### In this lab, we will set up a patch panel and wall mount. We will then use them to connect network devices in the office to equipment in the switch cabinet.

---

#### The first thing you need to do is add an additional switch to the rack, in order to do this we need to drag Office-SW2 to the rack. To do this, in the Wiring Closet, find the Office-SW2 device on the right Shelf. After that, we need to Drag & drop it to an empty spot in the Rack on the left (the empty U-position will be highlighted) and release the mouse — after which the switch will be fixed in the rack.

![Computer networks](images/Computer_networks22.png)

#### Next we need to select copper straight-through, to do this we need to right-click Copper Straight-Through on the Cable Pegboard.

![Computer networks](images/Computer_networks23.png)

#### Next we need to connect Office-SW2 FastEthernet0/1 → Patch Panel Jack , to do this we need to click on Office-SW2, namely, point to the FastEthernet 0/1 port and click. Then click on Patch Panel and select Jack 1 (the first port). As a result, we will get a physical patch cord from the switch to the patch panel.

![Computer networks](images/Computer_networks24.png)

#### Next we need to take another copper straight-through, to do this we need to select Copper Straight-Through on the Cable Pegboard again (the second cable). Then connect Office-SW2 GigabitEthernet0/1 → Office-SW1 GigabitEthernet1/1/1.

![Computer networks](images/Computer_networks25.png)

#### Next we need to return to the office, to do this we need to use the key combination `Alt-Left Arrow`.

![Computer networks](images/Computer_networks26.png)

#### Next, we need to run a cable from the PC to the wall outlet, to do this, we need to click Connections in the bottom panel, then select Copper Straight-Through and click on the Office-User PC and select FastEthernet0. Then click on Copper Wall Mount1 (wall outlet) and select Jack1.

![Computer networks](images/Computer_networks27.png)

#### Next we need to run the cable from the outlet (PunchDown) to the Patch Panel in the cabinet, to do this we need to select Copper Straight-Through again and click Copper Wall Mount1 → PunchDown1. Then go to the cabinet (Equipment Cabinet) and click on the Equipment Cabinet inscription in the lower right corner of the office plan and then click Rack click on Patch Panel and select PunchDown1.

![Computer networks](images/Computer_networks28.png)

#### Next we need to check the ping on Office-Admin, to do this we need to open Office-User → Desktop tab → Command Prompt. And execute:
```
C:\> ping 192.168.20.5
```
There should be Reply from… (successful replies).

![Computer networks](images/Computer_networks29.png)

![Computer networks](images/Computer_networks30.png)

#### Next, we close the Command Prompt and go to the Web Browser and in the address bar enter office.srv and click Go. After that, the page should open (successful HTTP response).

![Computer networks](images/Computer_networks31.png)

#### Next, we need to view the city in Logical mode. To do this, we need to click Back Level in the upper right corner of the scene to go up from the Office to the City level.

![Computer networks](images/Computer_networks32.png)

#### Then after that we need to uncluster the existing Library cluster, we can do this by activating the Select tool, then dragging the mouse "selection frame" around the Library cluster (or just clicking on its frame/name) to select it, and pressing the Delete key. And in the Confirm Delete dialog you need to select Uncluster (not Delete!).

![Computer networks](images/Computer_networks33.png)

![Computer networks](images/Computer_networks34.png)

#### Next, we just need to recluster the library devices, to do this we need to circle all the devices that belonged to the Library again, then in the upper right corner of the working field we need to click Create New Cluster (the icon with a dotted frame and "+") or press `Shift + U`. After that, a new cluster will appear with a name like Cluster1, after that we only need to rename the cluster back to Library.

![Computer networks](images/Computer_networks35.png)

#### Then we need to add devices to the workspace, to do this we need to click End Devices in the lower left panel of devices and then drag PC (PC-PT) to an empty space in the workspace (not in the middle of existing clusters). Then go to Network Devices → Wireless Devices → and drag Home Gateway. In the same panel Network Devices → WAN Emulation → you need to drag Cable Modem.

![Computer networks](images/Computer_networks36.png)

#### Next we need to connect the devices of the second home, to do this we need to select the Connections tool, then select Copper Straight-Through and click PC0 → FastEthernet0, then Home Gateway1 → Ethernet 1 (any of the LAN ports 1–4). After that we need to take another straight cable, and click Home Gateway1 → Internet (WAN port), then Cable Modem0 → Port 1 (RJ-45).

![Computer networks](images/Computer_networks37.png)

#### After that, we need to combine all this into a cluster, to do this we need to select all three new devices (PC, Home Gateway, Cable Modem) with the cursor, and in the upper right corner of the canvas, click Create New Cluster (or `Shift + U`), then click on the Cluster1 label and change the name to Second Home.

![Computer networks](images/Computer_networks38.png)

#### Then we need to connect Second Home to ISP, to do this we need to take Blue Coaxial in Connections, and click Second Home (the cluster itself) then in the list of devices select Cable Modem0 → Port 0 (coaxial port). Then click ISP (cluster) and in the list of devices select Cloud0 → Coaxial9. After that, a blue coaxial connection from our cluster to ISP should appear.

![Computer networks](images/Computer_networks39.png)

#### Next, we just need to add a note, to do this we need to click Place Note in the top toolbar, then click next to the Second Home cluster and enter the following text:
```
Second Home:
- PC0 (LAN)
- Home Gateway1 (LAN: Ethernet1, WAN: Internet)
- Cable Modem0 (Port 1 RJ-45 to Gateway, Port 0 Coax to ISP Cloud0 Coaxial9)
```

![Computer networks](images/Computer_networks40.png)

---

>Performed by Hubar Maksym:

<h1 align="center">

    Laboratory work #3:

</h1>

#### Topic: Packet Tracer - Monitor Your Network Using a Network Controller

#### Objectives:
1) Implement a Network Controller.
2) Monitor the Network.

### In this lab, we will configure a network controller to monitor a configured network using a graphical user interface.

---

#### The first thing we need to do is open the Wiring Closet and place the controller, to do this we need to go to Physical and select Wiring Closet. After that on the Shelf we need to find the Network Controller device, then drag it to any free space in the Rack.

![Computer networks](images/Computer_networks41.png)

#### Then we need to find the port for the uplink, to do this we need to Right-click on Network Controller → Inspect Rear.

![Computer networks](images/Computer_networks42.png)

#### Next we need to run a patch cord to Office-SW1, to do this we need to select Copper Straight-Through (green RJ-45) on the Cable Pegboard, then click Network Controller on GigabitEthernet0. Then click Office-SW1 and select GigabitEthernet1/0/19. Then wait until the green indicator lights up on both ports.

![Computer networks](images/Computer_networks43.png)

#### Next, we need to go to Office, to do this we need to use the key combination ` Alt+Left` or press Back Level until we find ourselves in the logical topology of Office. 

![Computer networks](images/Computer_networks44.png)

#### After that, we need to check the IP on Office-Admin, to do this we need to open Office-Admin go to the Desktop tab and select Command Prompt. After that we need to execute the following command: `ipconfig`.

After that we expect to see this:
```
Connection-specific DNS Suffix..:

   Link-local IPv6 Address.........: FE80::20C:CFFF:FE46:E938

   IPv6 Address....................: ::

   IPv4 Address....................: 192.168.20.10

   Subnet Mask.....................: 255.255.255.128

   Default Gateway.................: ::

                                     192.168.20.1
```


![Computer networks](images/Computer_networks45.png)

#### Next we need to ping the Network Controller, to do this we need to execute the following command in the same console: `ping 192.168.20.5`.
The result should look something like this:
```
Pinging 192.168.20.5 with 32 bytes of data:

Reply from 192.168.20.5: bytes=32 time<1ms TTL=128

Reply from 192.168.20.5: bytes=32 time<1ms TTL=128

Reply from 192.168.20.5: bytes=32 time<1ms TTL=128

Reply from 192.168.20.5: bytes=32 time<1ms TTL=128



Ping statistics for 192.168.20.5:

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),

Approximate round trip times in milliseconds:

Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

![Computer networks](images/Computer_networks46.png)

#### Next we need to open the Network Controller GUI, to do this we need to select Desktop in Office-Admin and go to Web Browser. In the address bar you need to enter `http://192.168.20.5` and press Enter. After that in the login form you need to enter:
```
Username: admin
Password: Cisco123
```
#### After logging in we will see the Dashboard. On the left under the Cisco logo there is a menu where there should be: Dashboard, Provisioning, Assurance, Policy, API Docs.

![Computer networks](images/Computer_networks47.png)

![Computer networks](images/Computer_networks48.png)

![Computer networks](images/Computer_networks49.png)

#### After that, we need to document the office network devices via Note in PT, in order to do this we need to open in the controller: Dashboard then go to Provisioning and NETWORK DEVICE. This is where the list of managed devices with their IP will be.

![Computer networks](images/Computer_networks50.png)

#### After that, we need to return to the topology window (Logical), and click the Place Note icon (sticker icon on the top panel), then click in the white field near the Office background and paste the list of NETWORK DEVICE into the note.

![Computer networks](images/Computer_networks51.png)

#### Next, we just need to connect the Wi-Fi clients and see the opening in the controller. In order to do this, we need to record the current hosts. To do this, we need to go to Assurance HOSTS in the browser on Office-Admin and view the list.

![Computer networks](images/Computer_networks52.png)

####  After that, we need to enable the wireless interfaces on the tablet and smartphone, to do this, we need to open the device for each device (Office Tablet and Smartphone1) and go to the Config tab, then select Wireless0 on the left, and set Port Status = On. Next, we need to wait until DHCP issues an address. In order to check, we need to go to Desktop → IP Configuration or Command Prompt and use the `ipconfig` command. After that, it should issue an address in the format 192.168.2.x /24 (x in the range 11–254).

![Computer networks](images/Computer_networks53.png)

![Computer networks](images/Computer_networks54.png)

![Computer networks](images/Computer_networks55.png)

![Computer networks](images/Computer_networks56.png)

#### And we just have to run discovery on the controller, to do this we need to select DISCOVERY in the controller: Provisioning, and in the list of processes select Office LAN, then press START and wait for completion (status Complete / successful).

![Computer networks](images/Computer_networks57.png)

#### Next, we just need to go back to Assurance to the HOSTS tab, where the Office-Tablet and Smartphone with the issued IP should appear in the list.

![Computer networks](images/Computer_networks58.png)

---

#### Conclusions: In this work, we performed three labs in Cisco Packet Tracer and sequentially went through the path from traffic analysis to the installation of a physical topology and centralized network monitoring. In the first lab, we worked in Simulation Mode, created simple and complex PDUs (ICMP), managed Capture/Forward, read the Event List and detail on the OSI Model and Outbound PDU Details tabs, thanks to which we consolidated our understanding of ARP/ICMP, TTL, addressing, and packet path through the network. In the second lab, in Physical mode, we added a switch to the rack, installed a connection via Patch Panel and Wall Mount, connected a PC to the network, checked the connection using the ipconfig/ping commands, learned how to work with clusters (unclustering/clustering, renaming), and also added a second home cluster (PC + Home Gateway + Cable Modem), connecting it to the ISP via coaxial cable, and documented the equipment with notes. In the third LB, we deployed the Network Controller, connected it to Office-SW1, checked its availability (192.168.20.5), entered the web GUI and worked on the Dashboard, Provisioning, Assurance, Policy and API Docs sections; documented network devices, connected the Office-Tablet and Smartphone to Wi-Fi, launched Discovery and observed their appearance in HOSTS with subnet addresses 192.168.2.0/24, which confirmed the correctness of DHCP and data collection by the controller. As a result, we worked through the full cycle of working with networks: from understanding packet traffic and physical infrastructure assembly to centralized supervision of it, having developed practical skills in cabling, choosing connection types (FE/GE/Coax), working with addressing and gateways, PDU analysis and basic monitoring via the network controller.





















































































































