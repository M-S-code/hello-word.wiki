R1:
system-view
sysname R1
interface g 0/0/1
ip address 10.1.12.1 24
quit
interface g 0/0/0
ip address 10.1.14.1 24
quit
interface LoopBack 0
ip address 1.1.1.1 32

R2
system-view
sysname R2
interface g 0/0/0
ip address 10.1.12.2 24
quit
interface g 0/0/1
ip address 10.1.23.2 24
quit
interface LoopBack 0
ip address 2.2.2.2 32

R3:
system-view
sysname R3
interface g 0/0/1
ip address 10.1.23.1 24
quit
interface g 0/0/0
ip address 10.1.35.1 24
quit
interface LoopBack 0
ip address 3.3.3.3 32

R4:
system-view
sysname R4
interface g 0/0/0
ip address 10.1.14.2 24
quit
interface LoopBack 0
ip address 192.168.1.1 24

R5:
system-view
sysname R5
interface g 0/0/0
ip address 10.1.35.2 24
quit
interface LoopBack 0
ip address 192.168.2.1 24
q