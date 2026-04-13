### **🔴 SEMESTER 2**

##### Static Routing

adalah metode routing dengan menambahkan satu persatu route oleh administrator

sintaks:

- "enable"
- "conf t" untuk config terminal
- "ip route [network destination] [subnet] [gateway]" untuk menambah route pada tabel routing
  Wild card bits = subnet mask(/32) - current subnet
  **IP Routing Through Public IP**

```bash
   ena
   conf
   int g0/0
   no shut
   ip add <ip address>
   ip route 0.0.0.0 0.0.0.0 202.200.1
   int g0/0
   ip nat outside
   int g1/0
   ip nat inside
   access-list 1 permit <Ip Private> <wild card bits>
   ip nat inside source list 1 interface g0/0 overload
```
