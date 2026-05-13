# Configuration réseau 

<img width="800" alt="schema_reseau" src="https://github.com/user-attachments/assets/bff75aa0-473f-4610-b92a-30803d62f864" />


## rt-01

enable  
conf t  
!internet  
interface FastEthernet0/0  
!description WAN  
ip address dhcp  
ip nat outside  
no shutdown  
 
interface FastEthernet0/1  
!description INTRANET  
ip address 192.168.0.254 255.255.255.252  
ip nat inside  
no shutdown  
 
! ROUTE DEFAULT  
ip route 0.0.0.0 0.0.0.0 dhcp  
 
! RIP  
router rip  
version 2  
no auto-summary  
network 192.168.0.0  
 
! NAT  
access-list 1 permit 192.168.0.0 0.0.255.255  
 
ip nat inside source list 1 interface FastEthernet0/0 overload  
 
line console 0  
loggin  
synchronous  
 
## csw-01  
 
en  
conf t  
hostname csw-01  

no ip domain-lookup  

line console 0  

loggin synchronous  
 
ip routing  
 
!vers RT-01  

interface GigabitEthernet1/0/1  

no switchport  

ip address 192.168.0.253 255.255.255.252  
 
! ROUTE DEFAULT  

ip route 0.0.0.0 0.0.0.0 192.168.0.254  
 
! RIP  

router rip  

version 2  

network 192.168.0.0  
 
! VLANs  

vlan 10  

name RD  

vlan 20  

name IT  

vlan 30  

name PROD  

vlan 40  

name GUEST  

! SVI  

interface Vlan10  

ip address 192.168.10.1 255.255.255.0  
 
interface Vlan20  

ip address 192.168.20.1 255.255.255.0  
 
interface Vlan30  

ip address 192.168.30.1 255.255.255.0  
 
interface Vlan40  

ip address 192.168.40.1 255.255.255.0  
 
interface GigabitEthernet1/0/7   
description HOTSPOT-WIFI  
switchport mode access  
switchport access vlan 40  

spanning-tree mode rapid-pvst  
spanning-tree etherchannel guard misconfig  
spanning-tree extend system-id  
spanning-tree vlan 10,20,30,40 priority 24576  
 
## SW-02  
enable  
conf t  

vtp mode transparent  
spanning-tree mode pvst  
spanning-tree extend system-id  

vlan 10  
name R&D  

vlan 20  
name IT  

vlan 30  
name PROD  

vlan 40  
name GUEST   

vlan 50  
name DMZ  

interface Port-channel1  
switchport mode trunk  

interface FastEthernet0/1  
switchport mode trunk  
channel-group 1 mode active  

interface FastEthernet0/2  
 switchport mode trunk  
 channel-group 1 mode active  

interface range FastEthernet0/3 - 10  
 switchport access vlan 10  
 switchport mode access  
 spanning-tree portfast  

interface range FastEthernet0/11 - 20  
 switchport access vlan 30  
 switchport mode access  
 spanning-tree portfast  

interface range FastEthernet0/21 - 24  
 shutdown  

ip http server  
ip http secure-server  
logging esm config  
line con 0  
line vty 5 15  
end  

## SW-03  

enable  
conf t  
hostname SW-03  
no ip domain-lookup  
spanning-tree mode pvst  
spanning-tree extend system-id 
 
interface FastEthernet0/1  
switchport mode trunk 
 
interface FastEthernet 0/2  
switchport access vlan 20  
switchport mode access 

interface FastEthernet 0/4  
switchport access vlan 20  
switchport mode access  

interface FastEthernet 0/24
switchport access vlan 50  
switchport mode access 

line con 0  
logging synchronous 
line vty 0 4  
login  
line vty 5 15  
login  



