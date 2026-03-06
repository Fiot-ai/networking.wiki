# NAT & PAT
## Intro to NAT
* Router in the middle 'hides' the real address/port info of the user reaching out to the public internet by taking it's IP address and/or port information and 'translating' it to be referenced by the public.
<img width="2000" height="350" alt="image" src="https://github.com/user-attachments/assets/9f0d182e-fab2-4938-ae81-c67432a39ea3" />

***

### Configuration Steps:
<img width="1500" height="200" alt="image" src="https://github.com/user-attachments/assets/9a571ad1-c6d8-4f4c-9794-4fd51b2a99f8" />

1. Identify inside (internal network) and outside (public network) NAT-ing interface
   - <img width="500" height="150" alt="image" src="https://github.com/user-attachments/assets/fde4e639-157d-4a5a-8ba8-99071764bea8" />
2. Create IP NAT pool to be used for outside access
   - The address pool should account for the number of devices on your internal network that would need to communicate with the public internet. If the address pool is too small, then only some devices will be translated and reachable across the public internet. The rest will not be translated to a public IP and their will be unreachable to/from the outside network.
   - In the example below, only 10 addresses (.100-109) are avaiable so only 10 internal devices will be able to be translated out to the outside network. If an 11th device were to come online, then it would be unreachable to/from the outside network. 
   - NOTE: The prefix length must match the prefix-length of the outside interface. 
   - <img width="1369" height="50" alt="image" src="https://github.com/user-attachments/assets/6a6c635f-0bb9-4c8e-a2bd-a12cd9f584af" />
3. Create an ACL that will define the IP addresses that will be allowed through this NAT translation
   - In the example below, the internal host space is 192.168.10.0/24 and so a standard ACL has been created to allow that subnet and implicitly deny all other subnets from NAT-ing. 
   - NOTE: A standard ACL is sufficient for this scenario since we are only filtering on the source address
   - <img width="993" height="50" alt="image" src="https://github.com/user-attachments/assets/c52e584b-7719-4492-933d-c00d71531f8a" />
4. Tie the NAT pool to the ACL
   - <img width="961" height="50" alt="image" src="https://github.com/user-attachments/assets/574f60ff-7637-4d68-912d-81183bc370b7" />
5. Verify translations are working
   - `show ip nat translations`
   - <img width="1544" height="172" alt="image" src="https://github.com/user-attachments/assets/4b43a096-007e-4281-b120-4a535dfac662" />

***

## NAT Overload:
- NAT Overload allows all internal hosts to use a single outside IP address
### Configuration Steps
1. Configure inside & outside interfaces
2. Create an ACL that will define the IP addresses that will be allowed through this NAT translation
3. Although you can create a NAT pool with just a single IP address for all internal hosts to use, however, an alternative method would be to point all hosts to use the desired outside interface's IP address
   - The command below uses the outside interface 'G2' as the IP address that all internal hosts will be NAT'ed to
   - <img width="700" height="40" alt="image" src="https://github.com/user-attachments/assets/0ecefcd5-f040-40d6-8d0d-fea8ffe5e621" />
4. Verify NAT overload using `show ip nat translations`
   - The output below shows the same outside IP address being used by two internal hosts. Notice that the IPs remain the same for both hosts, but each host is using a different Port ID on the outside interface
   - <img width="1200" height="150" alt="image" src="https://github.com/user-attachments/assets/3b8c7251-5b1b-4f59-8447-d06c1a0e82db" />
- NOTE: 
   - Inside vs Outside
     - Inside = your network
     - Outside = external network
   - Local vs Global
     - Local = original/private address
     - Global = translated/public address

- <img width="700" height="250" alt="image" src="https://github.com/user-attachments/assets/b0560db6-e1ad-4466-9ad2-d97ff4b91371" />

| NAT Address Types | Local | Global|
|----------|----------|----------|
| Inside | Real Private Host | NAT Public IP |
| Outside | External Host as seen internally | Real External Host |

***

## NAT Port Forwarding aka Static PAT
- Allows you to map a specific port on a public IP address to a specific port on an internal host. NAT port forwarding is commmnly used to publish internal services to the internet. For example, it allows internet users to reach internal web servers or forward different ports to different internal devices. 
- Public IP + Port -> Private IP + Port i.e, 203.0.113.5:80 -> 192.168.1.10:80
  - So when someone on the internet goes to http://203.0.113.5, the router forwards the traffic to 192.168.1.10
### Configuration Steps
1. Define inside & outside interfaces
2. Configure port forwarding: `ip nat inside source static tcp 192.168.1.10 22 203.0.113.5 2222`
   - tcp = protocol
   - 192.168.1.10 = inside host
   - 22 = inside port
   - 203.0.113.5 = public IP
   - 2222 = outside port





