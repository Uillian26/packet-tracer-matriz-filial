# Packet Tracer — Matriz ↔ Filial (OSPF + DHCP Relay)

Laboratório de redes feito no Cisco Packet Tracer simulando a interligação entre uma matriz e uma filial, com roteamento dinâmico OSPF e distribuição de IPs via DHCP centralizado.

## Topologia

- **Matriz:** Router0 (LAN 192.168.10.0/24) → Switch0 → Server0 (DHCP), PC0, PC1
- **Filial:** Router1 (LAN 192.168.11.0/24) → Switch1 → PC2, PC3, Laptop0
- **Enlace entre roteadores:** 10.0.10.0/24

## O que foi configurado

- Endereçamento IP das interfaces LAN e do enlace
- **OSPF área 0** nos dois roteadores, anunciando as redes LAN e o enlace (adjacência FULL)
- **Servidor DHCP** na matriz distribuindo IPs para as duas redes
- **DHCP Relay** (`ip helper-address`) no Router1, para os PCs da filial receberem IP do servidor da matriz

## Testes realizados

- `show ip ospf` — adjacência estabelecida entre os roteadores
- PC da filial obteve IP via DHCP (192.168.11.50, gateway 192.168.11.1, DNS 8.8.8.8)
- Ping da filial (192.168.11.50) para a matriz (192.168.10.50) com sucesso

## Tecnologias

Cisco Packet Tracer · OSPF · DHCP · DHCP Relay · Roteamento IPv4

---

Projeto de estudo em transição para a área de TI — foco em Help Desk / Suporte N1, redes e cibersegurança.

## Prints

![Topologia Packet Tracer — Router1 (filial)](prints/bb4d6bfc-4b07-4e32-b55b-61f5849d280c_5_roan.jpg)

![Topologia Packet Tracer — Router0 (matriz)](prints/93d72a5f-246e-478e-8304-98c451181b53_6_tnna.jpg)

![Configuração OSPF no CLI](prints/fefa9d10-ad51-4fee-bab1-5f5167bfada5_7_32rs.jpg)

![Adjacência OSPF — show ip ospf](prints/a91a41a0-ee52-42b9-882d-06c8cee811f8_8_rehj.jpg)

![Pools DHCP do Server0](prints/4b17213f-7be4-413e-b871-886eb5427e12_12_rl2f.jpg)

![DHCP request successful no PC2](prints/7acbffa8-a1ea-4140-8ff7-2bfcbc3e65f9_9_leug.jpg)

![Ping da filial para a matriz](prints/397f9138-0eec-44b1-9daa-4674e88f3f01_11_btey.jpg)
