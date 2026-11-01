# Rede do Campus – Notas de Configuração (GNS3)

## Índice

1. Endereçamento e ligações WAN
2. VLANs
3. Segurança base e SSH
4. Routers
5. Rotas estáticas e redundância L3
6. Switches
7. STP
8. DHCP e relay
9. Servidores HTTP/HTTPS e FTP
10. Testes no Alpine
11. ACLs
12. NAT/PAT e acesso externo
13. LACP
14. Private VLANs
15. Notas para o relatório
16. Pontos a verificar

---

## 1. Endereçamento e ligações WAN

Ligações entre routers: redes /30 dentro de 10.0.1.0/24.

| Ligação | Rede | Lado A | Lado B |
| --- | --- | --- | --- |
| Central ↔ DC | 10.0.1.0/30 | Central e1/3 = 10.0.1.2 | DC e1/3 = 10.0.1.1 |
| Central ↔ EdA | 10.0.1.4/30 | Central e0/0 = 10.0.1.5 | EdA e0/0 = 10.0.1.6 |
| Central ↔ EdB | 10.0.1.8/30 | Central e0/1 = 10.0.1.9 | EdB e0/1 = 10.0.1.10 |
| Central ↔ ISP | 10.0.1.12/30 | Central e1/2 = 10.0.1.13 | ISP e1/2 = 10.0.1.14 |
| EdA ↔ EdB (backup L3) | 10.0.1.16/30 | EdA e0/1 = 10.0.1.17 | EdB e0/0 = 10.0.1.18 |

### Redes por zona

| Zona | Rede |
| --- | --- |
| Servidores (DC) | 10.0.100.0/29 |
| Gestão (DC) | 10.0.80.0/29 (rota no Central: 10.0.80.0/30) |
| Edifício A | 10.1.0.0/16 |
| Edifício B | 10.2.0.0/16 |
| Internet (ISP) | 192.168.122.0/24, IP público do ISP 192.168.122.10 |

### Sub-redes dos terminais

| VLAN | Nome | Edifício A | Edifício B |
| --- | --- | --- | --- |
| 10 | Alunos | 10.1.10.0/25 | 10.2.10.0/24 |
| 20 | Professores | 10.1.20.0/28 | 10.2.20.0/26 |
| 30 | Serv. Financeiros | — | 10.2.30.0/28 |
| 40 | Serv. Académicos | — | 10.2.40.0/27 |
| 50 | Serv. Informática | 10.1.50.0/28 | — |
| 60 | Telefones | 10.1.60.0/27 | 10.2.60.0/27 |
| 70 | Impressoras | 10.1.70.0/28 | 10.2.70.0/28 |
| 80 | Gestão | 10.1.80.0/28 | 10.2.80.0/28 |
| 99 | Convidados (native) | 10.1.99.0/30 | 10.2.99.0/29 |

O gateway de cada VLAN é o `.1` da respetiva sub-rede. Terminais por DHCP; servidores do DC com IP manual.

### Servidores do DC (IP manual)

| Servidor | IP | Máscara | Gateway |
| --- | --- | --- | --- |
| Server-HTTP-Acad | 10.0.100.2 | /29 | 10.0.0.1 |
| Server-HTTP-Inst | 10.0.100.3 | /29 | 10.0.0.1 |
| Server-FTP | 10.0.100.4 | /29 | 10.0.0.1 |

---

## 2. VLANs

### Edifício A

Prof, aluno, telefones, convidado (native), impressoras, PC serviços informática, gestão.

```
config t
hostname SW5-BA2
vlan 10
 name Alunos
vlan 20
 name Professores
vlan 50
 name Serv_Informatica
vlan 60
 name Telefones
vlan 70
 name Impressoras
vlan 80
 name Gestao
vlan 99
 name Convidados(Native)
vlan 999
 name ParkingLot
exit
```

### Edifício B

Prof, aluno, telefones, convidado (native), impressoras, PC finanças, PC académicos, gestão.

```
config t
vlan 10
 name Alunos
vlan 20
 name Professores
vlan 30
 name Serv_Financeiros
vlan 40
 name Serv_Academicos
vlan 60
 name Telefones
vlan 70
 name Impressoras
vlan 80
 name Gestao
vlan 99
 name Convidados(Native)
vlan 999
 name ParkingLot
exit
```

### Datacenter

```
vlan 80
 name Gestao
vlan 100
 name Servidores
vlan 999
 name ParkingLot
```

---

## 3. Segurança base e SSH

Em todos os routers e switches:

```
hostname [nome]
enable secret cisco123
no ip domain-lookup
service password-encryption
banner motd ^ Acesso Restrito - Campus Universidade ^

line console 0
 password cisco
 login
 exec-timeout 5 0

line vty 0 4
 password cisco
 login
 transport input ssh
 exec-timeout 5 0
```

SSH (rede de gestão):

```
ip domain-name universidade-maia.pt
crypto key generate rsa modulus 1024
ip ssh version 2
line vty 0 4
 transport input ssh
```

Desativar SNMP: `no snmp-server`

---

## 4. Routers

### Router-ISP

```
interface e1/2
 ip address 10.0.1.14 255.255.255.252
 no shutdown

ip route 10.0.0.0 255.0.0.0 10.0.1.13
```

### Router-Central

```
interface e1/3
 ip address 10.0.1.2 255.255.255.252
 no shutdown
interface e0/0
 ip address 10.0.1.5 255.255.255.252
 no shutdown
interface e0/1
 ip address 10.0.1.9 255.255.255.252
 no shutdown
interface e1/2
 ip address 10.0.1.13 255.255.255.252
 no shutdown
```

### Router-DC

```
interface e1/2
 ip address 10.0.0.1 255.255.255.248
 no shutdown
interface e1/3
 ip address 10.0.1.1 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 10.0.1.2
```

### Router-EdA (router-on-a-stick, e0/2)

```
interface e0/2
 no shutdown
interface e0/2.10
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.128
interface e0/2.20
 encapsulation dot1Q 20
 ip address 10.1.20.1 255.255.255.240
interface e0/2.50
 encapsulation dot1Q 50
 ip address 10.1.50.1 255.255.255.240
interface e0/2.60
 encapsulation dot1Q 60
 ip address 10.1.60.1 255.255.255.224
interface e0/2.70
 encapsulation dot1Q 70
 ip address 10.1.70.1 255.255.255.240
interface e0/2.80
 encapsulation dot1Q 80
 ip address 10.1.80.1 255.255.255.240
interface e0/2.99
 encapsulation dot1Q 99 native
 ip address 10.1.99.1 255.255.255.252

interface e0/0
 ip address 10.0.1.6 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 10.0.1.5
```

(Todas as subinterfaces com `no shutdown`.)

### Router-EdB (legacy inter-VLAN, uma interface por VLAN)

| VLAN | Interface | IP |
| --- | --- | --- |
| 10 Alunos | e0/2 | 10.2.10.1 255.255.255.0 |
| 20 Professores | e0/3 | 10.2.20.1 255.255.255.192 |
| 30 Financeiros | e1/0 | 10.2.30.1 255.255.255.240 |
| 40 Académicos | e1/1 | 10.2.40.1 255.255.255.224 |
| 60 Telefones | e1/2 | 10.2.60.1 255.255.255.224 |
| 70 Impressoras | e1/3 | 10.2.70.1 255.255.255.240 |
| 80 Gestão | e2/0 | 10.2.80.1 255.255.255.240 |
| 99 Convidados | e2/1 | 10.2.99.1 255.255.255.248 |
| WAN → Central | e0/1 | 10.0.1.10 255.255.255.252 |

```
interface e0/1
 ip address 10.0.1.10 255.255.255.252
 no shutdown

ip route 0.0.0.0 0.0.0.0 10.0.1.9
```

---

## 5. Rotas estáticas e redundância L3

### Rotas base

| Router | Rotas |
| --- | --- |
| ISP | `ip route 10.0.0.0 255.0.0.0 10.0.1.13` |
| Central | ver bloco abaixo |
| DC | `ip route 0.0.0.0 0.0.0.0 10.0.1.2` |
| EdA | `ip route 0.0.0.0 0.0.0.0 10.0.1.5` (tudo o que não é local vai para o Central) |
| EdB | `ip route 0.0.0.0 0.0.0.0 10.0.1.9` (tudo o que não é local vai para o Central) |

```
! Router-Central
ip route 10.0.100.0 255.255.255.248 10.0.1.1
ip route 10.0.80.0  255.255.255.252 10.0.1.1
ip route 10.1.0.0 255.255.0.0 10.0.1.6
ip route 10.2.0.0 255.255.0.0 10.0.1.10
ip route 0.0.0.0 0.0.0.0 10.0.1.14
```

### Redundância L3 (link EdA ↔ EdB)

```
! Router-EdA
interface e0/1
 ip address 10.0.1.17 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.0.1.5
ip route 0.0.0.0 0.0.0.0 10.0.1.18 10
ip route 10.2.0.0 255.255.0.0 10.0.1.18

! Router-EdB
interface e0/0
 ip address 10.0.1.18 255.255.255.252
 no shutdown
ip route 0.0.0.0 0.0.0.0 10.0.1.9
ip route 0.0.0.0 0.0.0.0 10.0.1.17 10
ip route 10.1.0.0 255.255.0.0 10.0.1.17
```

Backup no Central (se o link a um edifício falhar, vai pelo outro):

```
ip route 10.1.0.0 255.255.0.0 10.0.1.10 10
ip route 10.2.0.0 255.255.0.0 10.0.1.6 10

! Comunicação do Central para a rede inter-router
ip route 10.0.1.17 255.255.255.255 10.0.1.6
ip route 10.0.1.17 255.255.255.255 10.0.1.10 10
ip route 10.0.1.18 255.255.255.255 10.0.1.10
ip route 10.0.1.18 255.255.255.255 10.0.1.6 10
```

---

## 6. Switches

### IPs de gestão (VLAN 80)

Em cada switch:

```
interface vlan 80
 ip address [IP] 255.255.255.240
 no shutdown
exit
ip default-gateway [gw]
```

| Edifício A (gw 10.1.80.1) | IP | Edifício B (gw 10.2.80.1) | IP |
| --- | --- | --- | --- |
| SW-Bastidores-A | 10.1.80.2 | SW-Bastidores-B | 10.2.80.2 |
| SW1-BA1 | 10.1.80.3 | SW1-BB1 | 10.2.80.3 |
| SW2-BA2 | 10.1.80.4 | SW2-BB1 | 10.2.80.4 |
| SW3-BA1 | 10.1.80.5 | SW3-BB1 | 10.2.80.5 |
| SW4-BA1 | 10.1.80.6 | SW4-BB2 | 10.2.80.6 |
| SW5-BA2 | 10.1.80.7 | SW5-BB1 | 10.2.80.7 |
| | | SW6-BB2 | 10.2.80.8 |
| | | SW7-BB1 | 10.2.80.9 |
| | | SW8-BB2 | 10.2.80.10 |
| | | SW9-BB2 | 10.2.80.11 |
| | | SW10-BB2 | 10.2.80.12 |
| | | SW11-BB2 | 10.2.80.13 |

SW-DC: gestão em 10.0.80.2 /29, `ip default-gateway 10.0.80.1`.

### SW-DC

```
interface [porta para Router-DC]
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 80,100
 switchport trunk native vlan 999
 switchport nonegotiate
 no shutdown
```

### Trunk (Edifício A)

```
interface [interface]
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,50,60,70,80,99
 switchport nonegotiate
 no shutdown
```

### Trunk (Edifício B)

```
interface [interface]
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,30,40,60,70,80,99
 switchport nonegotiate
 no shutdown
```

### Portas de acesso

```
interface [interface]
 switchport mode access
 switchport access vlan [vlan_id]
 switchport nonegotiate
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 switchport port-security
 no shutdown
```

### Portas não usadas (ParkingLot)

```
interface range [range]
 description ParkingLot
 switchport mode access
 switchport access vlan 999
 switchport nonegotiate
 shutdown
```

### Mapa de portas – Edifício A

| Switch | Trunk | ParkingLot |
| --- | --- | --- |
| SW-Bastidores-A | e0/2 (Router-EdA); e3/2-3 (SW1-BA1, SW2-BA2) | e0/1, e0/3, e1/0-3, e2/0-3, e3/0-1 |
| SW1-BA1 | e3/0-3 (Bastidores-A, SW3-BA1, SW2-BA2, SW5-BA2) | e1/2-3, e2/0-3 |
| SW2-BA2 | e3/0-3 (Bastidores-A, SW4-BA1, SW1-BA1, SW5-BA2) | e0/3, e1/0-3, e2/0-3 |
| SW3-BA1 | e3/0 (SW1-BA1), e3/3 (SW4-BA1) | e0/3, e1/0-3, e2/0-3, e3/1-2 |
| SW4-BA1 | e3/1 (SW2-BA2), e3/3 (SW3-BA1) | e0/1-3, e1/0-3, e2/0-3, e3/0, e3/2 |
| SW5-BA2 | e3/0 (SW2-BA2), e3/1 (SW1-BA1) | e0/3, e1/0-3, e2/0-3, e3/2-3 |

### Edifício B

SW-Bastidores-B: uma porta de acesso por VLAN (uma por cabo para o Router-EdB legacy).

| Porta | VLAN |
| --- | --- |
| e0/2 | 10 |
| e0/3 | 20 |
| e1/0 | 30 |
| e1/1 | 40 |
| e1/2 | 60 |
| e1/3 | 70 |
| e2/0 | 80 |
| e2/1 | 99 |

Porta de acesso para o legacy:

```
interface [...]
 switchport mode access
 switchport access vlan [id]
 switchport nonegotiate
 description Vlan[N] - [NOME]
 no shutdown
```

ParkingLot por switch (Edifício B):

| Switch | Portas |
| --- | --- |
| SW-Bastidores-B | e0/1, e2/2, e2/3, e3/0, e3/1 |
| SW1-BB1 | e0/3, e1/0-3, e2/0-3 |
| SW2 | e0/1-3, e1/0-3, e2/0-3, e3/1-2 |
| SW3, SW4, SW5 | e0/1-3, e1/0-3, e2/0-3, e3/0-1 |
| SW6 | e0/3, e1/0-3, e2/0-3, e3/0, e3/3 |
| SW7 | e1/1-3, e2/0-3, e3/0, e3/2 |
| SW8, SW9 | e0/3, e1/0-3, e2/0-3, e3/0-1 |
| SW10 | e0/3, e1/0-3, e2/0-3, e3/1-2 |
| SW11 | e0/2-3, e1/0-3, e2/0-3 |

---

## 7. STP

### Prioridades (Edifício B, VLANs 10,20,30,40,60,70,80,99)

| Prioridade | Uso |
| --- | --- |
| 0 | Root Bridge (SW-Bastidores A/B) |
| 4096 | Root secundário |
| 8192 → 61440 | Restantes switches, por camadas (de baixo para cima) |
| 32768 | Valor por defeito |

```
spanning-tree vlan 10,20,30,40,60,70,80,99 priority 0
spanning-tree vlan 10,20,30,40,60,70,80,99 priority 4096
```

### Root Guard (nas portas descendentes)

```
! Edifício A – SW-Bastidores-A
interface range e2/2, e3/2
 spanning-tree guard root
interface port-channel 2
 spanning-tree guard root

! Edifício A – SW1-BA1 (secondary)
interface range e2/2, e3/0-2
 spanning-tree guard root
interface port-channel 2
 spanning-tree guard root

! Edifício B – SW-Bastidores-B (primary)
interface range e2/3, e3/3
 spanning-tree guard root
interface port-channel 1
 spanning-tree guard root

! Edifício B – SW11-BB2 (secondary)
interface range e2/3, e3/0-2
 spanning-tree guard root
interface port-channel 2
 spanning-tree guard root
```

### Loop Guard

Em todos os switches com redundância física, exceto nos Root Bridge:

```
spanning-tree loopguard default
```

---

## 8. DHCP e relay

O servidor DHCP é o Router-DC.

### Endereços excluídos

```
ip dhcp excluded-address 10.1.10.1
ip dhcp excluded-address 10.1.20.1
ip dhcp excluded-address 10.1.50.1
ip dhcp excluded-address 10.1.60.1
ip dhcp excluded-address 10.1.70.1
ip dhcp excluded-address 10.1.80.1 10.1.80.7
ip dhcp excluded-address 10.1.99.1

ip dhcp excluded-address 10.2.10.1
ip dhcp excluded-address 10.2.20.1
ip dhcp excluded-address 10.2.30.1
ip dhcp excluded-address 10.2.40.1
ip dhcp excluded-address 10.2.60.1
ip dhcp excluded-address 10.2.70.1
ip dhcp excluded-address 10.2.80.1 10.2.80.13
ip dhcp excluded-address 10.2.99.1
```

### Pools

Todos com `dns-server 8.8.8.8` e `lease 1`, exceto os de Convidados (`lease 0 4`).

| Pool | Network | Default-router |
| --- | --- | --- |
| VLAN10-EdA | 10.1.10.0 255.255.255.128 | 10.1.10.1 |
| VLAN20-EdA | 10.1.20.0 255.255.255.240 | 10.1.20.1 |
| VLAN50-EdA | 10.1.50.0 255.255.255.240 | 10.1.50.1 |
| VLAN60-EdA | 10.1.60.0 255.255.255.224 | 10.1.60.1 |
| VLAN70-EdA | 10.1.70.0 255.255.255.240 | 10.1.70.1 |
| VLAN80-EdA | 10.1.80.0 255.255.255.240 | 10.1.80.1 |
| VLAN99-EdA | 10.1.99.0 255.255.255.252 | 10.1.99.1 |
| VLAN10-EdB | 10.2.10.0 255.255.255.0 | 10.2.10.1 |
| VLAN20-EdB | 10.2.20.0 255.255.255.192 | 10.2.20.1 |
| VLAN30-EdB | 10.2.30.0 255.255.255.240 | 10.2.30.1 |
| VLAN40-EdB | 10.2.40.0 255.255.255.224 | 10.2.40.1 |
| VLAN60-EdB | 10.2.60.0 255.255.255.224 | 10.2.60.1 |
| VLAN70-EdB | 10.2.70.0 255.255.255.240 | 10.2.70.1 |
| VLAN80-EdB | 10.2.80.0 255.255.255.240 | 10.2.80.1 |
| VLAN99-EdB | 10.2.99.0 255.255.255.248 | 10.2.99.1 |

Exemplo:

```
ip dhcp pool VLAN10-EdA
 network 10.1.10.0 255.255.255.128
 default-router 10.1.10.1
 dns-server 8.8.8.8
 lease 1
exit
```

### Relay (ip helper-address 10.0.1.1)

- Router-EdA: subinterfaces e0/2.10, .20, .50, .60, .70, .80, .99
- Router-EdB: e0/2, e0/3, e1/0, e1/1, e1/2, e1/3, e2/0, e2/1

```
interface e0/2.10
 ip helper-address 10.0.1.1
```

---

## 9. Servidores HTTP/HTTPS e FTP

### Server-HTTP-Inst (10.0.100.3)

Netplan (`/etc/netplan/50-cloud-init.yaml`):

```yaml
network:
 ethernets:
   ens3:
     dhcp4: false
     match:
       macaddress: 0c:03:99:55:00:00
     set-name: ens3
     addresses:
       - 10.0.100.3/29
     routes:
       - to: default
         via: 10.0.0.1
     nameservers:
       addresses: [8.8.8.8]
 version: 2
```

```bash
sudo mkdir -p /etc/cloud/cloud.cfg.d/ && echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
sudo netplan apply
sudo chmod 600 /etc/netplan/50-cloud-init.yaml

sudo apt update && sudo apt install -y apache2
sudo systemctl enable apache2
```

Página `/var/www/html/index.html`:

```html
<!DOCTYPE html>
<html lang="pt">
<head>
   <meta charset="UTF-8">
   <title>Universidade da Maia - ISMAI</title>
</head>
<body>
   <h1>Bem-vindo à Universidade da Maia</h1>
   <p>Website Institucional</p>
</body>
</html>
```

```bash
echo "ServerName 10.0.100.3" | sudo tee -a /etc/apache2/apache2.conf
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### Server-HTTP-Acad (10.0.100.2)

Mesmo procedimento, com MAC `0c:02:0b:1e:00:00`, endereço `10.0.100.2/29`, `ServerName 10.0.100.2` e página:

```html
<!DOCTYPE html>
<html lang="pt">
<head>
   <meta charset="UTF-8">
   <title>Servidor Académico - UMaia</title>
</head>
<body>
   <h1>Servidor Académico</h1>
   <p>Acesso restrito a Professores e Serviços Académicos</p>
</body>
</html>
```

### HTTPS (443) nos dois servidores web

```bash
sudo a2enmod ssl
sudo a2ensite default-ssl
sudo systemctl restart apache2
sudo ss -tlnp | grep 443    # verificar
```

### Server-FTP (10.0.100.4)

Utilizador `ftp-user`, password `!ftpUS3R#`.

Netplan: MAC `0c:c9:65:bc:00:00`, `10.0.100.4/29`, default via `10.0.0.1`, DNS 8.8.8.8 (igual ao acima).

```bash
sudo apt update && sudo apt install -y vsftpd
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.bak
```

`/etc/vsftpd.conf`:

```
listen=YES
listen_ipv6=NO
anonymous_enable=NO
local_enable=YES
write_enable=YES
local_umask=022
chroot_local_user=YES
allow_writeable_chroot=YES
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
dirmessage_enable=YES
use_localtime=YES
xferlog_enable=YES
connect_from_port_20=YES
secure_chroot_dir=/var/run/vsftpd/empty
pam_service_name=vsftpd
```

```bash
sudo adduser ftp-user
sudo mkdir -p /home/ftp-user/files
sudo chown nobody:nogroup /home/ftp-user
sudo chmod 755 /home/ftp-user
sudo chown ftp-user:ftp-user /home/ftp-user/files

sudo systemctl restart vsftpd
sudo systemctl enable vsftpd
sudo systemctl status vsftpd     # active (running)

sudo passwd ftp-user             # mudar password
```

Teste:

```
ftp 10.0.100.4
ftp> cd files
ftp> put /etc/hostname teste.txt
ftp> ls
ftp> bye
```

---

## 10. Testes no Alpine

### IP por DHCP

```sh
udhcpc -i eth0              # pedir IP
ip addr show eth0           # ver IP
ip addr flush dev eth0      # apagar IP
udhcpc -i eth0 -n -q        # renovar
```

No VPCS: `ip dhcp`, `ip dhcp -d` (detalhado), `ip dhcp -r` (libertar).

### IP manual

```sh
ip addr add 192.168.122.12/24 dev eth0
ip link set eth0 up
ip route add default via 192.168.122.10
ip route show
```

Atenção: o default gateway da rede externa (e1/3 do Router-ISP) usa DHCP.

### Ferramentas

```sh
apk add curl iputils bind-tools nmap-nping lftp
```

### HTTP/HTTPS e Internet

```sh
curl http://10.0.100.2
curl http://10.0.100.3
curl -k https://10.0.100.2      # -k ignora erros de certificado
curl -k https://10.0.100.3
curl -k https://192.168.122.10  # de fora
curl http://google.com
```

### FTP

```sh
lftp 10.0.100.4
login ftp-user                  # password: !ftpUS3R#
ls
cd files
bye

nc -vz 10.0.100.4 21            # só testar a porta
```

### Mensagens ICMP (parameter-problem, packet-too-big, source-quench)

```sh
nping --icmp --icmp-type 12 --icmp-code 0 -c 3 <IP_destino>
nping --icmp --icmp-type 3  --icmp-code 4 -c 3 <IP_destino>
nping --icmp --icmp-type 4  --icmp-code 0 -c 3 <IP_destino>
```

---

## 11. ACLs

Estas mensagens ICMP chegam ao aluno vindas de fora: echo-reply (permite ping para fora), source-quench (pede para reduzir o tráfego) e unreachable (gerada para pacotes negados por ACL).

Aplicação: `ip access-group <ACL> in` na subinterface/interface de cada VLAN. Verificação: `show ip interface | include line protocol|access list`.

### Router-EdA

```
! ---- Alunos (VLAN 10) ----
ip access-list extended ACL_EdA_ALUNOS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.1.10.0 0.0.0.127 host 10.0.1.1 eq 67
 permit ip 10.1.10.0 0.0.0.127 10.1.70.0 0.0.0.15
 permit ip 10.1.10.0 0.0.0.127 10.2.10.0 0.0.0.255
 permit tcp 10.1.10.0 0.0.0.127 host 10.0.100.3 eq 80
 permit tcp 10.1.10.0 0.0.0.127 host 10.0.100.3 eq 443
 permit icmp 10.1.10.0 0.0.0.127 10.2.10.0 0.0.0.255 echo
 permit icmp 10.1.10.0 0.0.0.127 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.1.10.0 0.0.0.127 any parameter-problem
 permit icmp 10.1.10.0 0.0.0.127 any packet-too-big
 permit icmp 10.1.10.0 0.0.0.127 any source-quench
 deny icmp any any
 deny ip 10.1.10.0 0.0.0.127 10.0.0.0 0.255.255.255
 permit ip 10.1.10.0 0.0.0.127 any
 deny ip any any

! ---- Professores (VLAN 20) ----
ip access-list extended ACL_EdA_PROFESSORES
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.1.20.0 0.0.0.15 host 10.0.1.1 eq 67
 permit ip 10.1.20.0 0.0.0.15 10.1.70.0 0.0.0.15
 permit ip 10.1.20.0 0.0.0.15 10.2.20.0 0.0.0.63
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.3 eq 80
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.3 eq 443
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.2 eq 80
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.2 eq 443
 permit icmp 10.1.20.0 0.0.0.15 10.2.20.0 0.0.0.63 echo
 permit icmp 10.1.20.0 0.0.0.15 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.1.20.0 0.0.0.15 any parameter-problem
 permit icmp 10.1.20.0 0.0.0.15 any packet-too-big
 permit icmp 10.1.20.0 0.0.0.15 any source-quench
 deny icmp any any
 deny ip 10.1.20.0 0.0.0.15 10.0.0.0 0.255.255.255
 permit ip 10.1.20.0 0.0.0.15 any
 deny ip any any

! ---- Serv. Informática (VLAN 50): acesso total ----
ip access-list extended ACL_EdA_INFORMATICA
 permit ip 10.1.50.0 0.0.0.15 any

! ---- Telefones (VLAN 60) ----
ip access-list extended ACL_EdA_TELEFONES
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.1.60.0 0.0.0.31 host 10.0.1.1 eq 67
 permit ip 10.1.60.0 0.0.0.31 10.2.60.0 0.0.0.31
 permit icmp 10.1.60.0 0.0.0.31 10.1.50.0 0.0.0.15 echo-reply
 deny ip any any

! ---- Impressoras (VLAN 70) ----
ip access-list extended ACL_EdA_IMPRESSORAS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.1.70.0 0.0.0.15 host 10.0.1.1 eq 67
 permit icmp 10.1.70.0 0.0.0.15 10.1.10.0 0.0.0.127 echo-reply
 permit icmp 10.1.70.0 0.0.0.15 10.1.20.0 0.0.0.15 echo-reply
 permit icmp 10.1.70.0 0.0.0.15 10.1.50.0 0.0.0.15 echo-reply
 deny ip any any

! ---- Gestão (VLAN 80) ----
ip access-list extended ACL_EdA_GESTAO
 permit udp host 0.0.0.0 host 255.255.255.255 eq bootps
 permit udp 10.1.80.0 0.0.0.15 host 10.0.1.1 eq bootps
 permit tcp 10.1.50.0 0.0.0.15 10.1.80.0 0.0.0.15 eq 22
 permit tcp 10.1.80.0 0.0.0.15 10.1.50.0 0.0.0.15 established
 permit icmp 10.1.50.0 0.0.0.15 10.1.80.0 0.0.0.15 echo
 permit icmp 10.1.80.0 0.0.0.15 10.1.50.0 0.0.0.15 echo-reply
 permit ip 10.1.80.0 0.0.0.15 10.2.80.0 0.0.0.15
 deny ip any any

! ---- Convidados (VLAN 99) ----
ip access-list extended ACL_EdA_CONVIDADOS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.1.99.0 0.0.0.3 host 10.0.1.1 eq 67
 permit ip 10.1.99.0 0.0.0.3 host 10.1.99.1
 deny ip 10.1.99.0 0.0.0.3 10.0.0.0 0.255.255.255
 permit icmp 10.1.99.0 0.0.0.3 any echo
 permit icmp 10.1.99.0 0.0.0.3 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.1.99.0 0.0.0.3 any parameter-problem
 permit icmp 10.1.99.0 0.0.0.3 any packet-too-big
 permit icmp 10.1.99.0 0.0.0.3 any source-quench
 deny icmp any any
 permit ip 10.1.99.0 0.0.0.3 any
 deny ip any any

! ---- Aplicar ----
interface e0/2.10
 ip access-group ACL_EdA_ALUNOS in
interface e0/2.20
 ip access-group ACL_EdA_PROFESSORES in
interface e0/2.50
 ip access-group ACL_EdA_INFORMATICA in
interface e0/2.60
 ip access-group ACL_EdA_TELEFONES in
interface e0/2.70
 ip access-group ACL_EdA_IMPRESSORAS in
interface e0/2.80
 ip access-group ACL_EdA_GESTAO in
interface e0/2.99
 ip access-group ACL_EdA_CONVIDADOS in
```

### Router-EdB

```
! ---- Alunos (VLAN 10) ----
ip access-list extended ACL_EdB_ALUNOS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.10.0 0.0.0.255 host 10.0.1.1 eq 67
 permit ip 10.2.10.0 0.0.0.255 10.2.70.0 0.0.0.15
 permit ip 10.2.10.0 0.0.0.255 10.1.10.0 0.0.0.127
 permit tcp 10.2.10.0 0.0.0.255 host 10.0.100.3 eq 80
 permit tcp 10.2.10.0 0.0.0.255 host 10.0.100.3 eq 443
 permit icmp 10.2.10.0 0.0.0.255 10.1.10.0 0.0.0.127 echo
 permit icmp 10.2.10.0 0.0.0.255 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.2.10.0 0.0.0.255 any parameter-problem
 permit icmp 10.2.10.0 0.0.0.255 any packet-too-big
 permit icmp 10.2.10.0 0.0.0.255 any source-quench
 deny icmp any any
 deny ip 10.2.10.0 0.0.0.255 10.0.0.0 0.255.255.255
 permit ip 10.2.10.0 0.0.0.255 any
 deny ip any any

! ---- Professores (VLAN 20) ----
ip access-list extended ACL_EdB_PROFESSORES
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.20.0 0.0.0.63 host 10.0.1.1 eq 67
 permit ip 10.2.20.0 0.0.0.63 10.2.70.0 0.0.0.15
 permit ip 10.2.20.0 0.0.0.63 10.1.20.0 0.0.0.15
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.3 eq 80
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.3 eq 443
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.2 eq 80
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.2 eq 443
 permit icmp 10.2.20.0 0.0.0.63 10.1.20.0 0.0.0.15 echo
 permit icmp 10.2.20.0 0.0.0.63 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.2.20.0 0.0.0.63 any parameter-problem
 permit icmp 10.2.20.0 0.0.0.63 any packet-too-big
 permit icmp 10.2.20.0 0.0.0.63 any source-quench
 deny icmp any any
 deny ip 10.2.20.0 0.0.0.63 10.0.0.0 0.255.255.255
 permit ip 10.2.20.0 0.0.0.63 any
 deny ip any any

! ---- Serv. Financeiros (VLAN 30) ----
ip access-list extended ACL_EdB_FINANCEIROS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.30.0 0.0.0.15 host 10.0.1.1 eq 67
 permit ip 10.2.30.0 0.0.0.15 10.2.70.0 0.0.0.15
 permit tcp 10.2.30.0 0.0.0.15 host 10.0.100.3 eq 80
 permit tcp 10.2.30.0 0.0.0.15 host 10.0.100.3 eq 443
 permit icmp 10.2.30.0 0.0.0.15 10.2.70.0 0.0.0.15 echo
 permit icmp 10.2.30.0 0.0.0.15 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.2.30.0 0.0.0.15 any parameter-problem
 permit icmp 10.2.30.0 0.0.0.15 any packet-too-big
 permit icmp 10.2.30.0 0.0.0.15 any source-quench
 deny icmp any any
 deny ip 10.2.30.0 0.0.0.15 10.0.0.0 0.255.255.255
 permit ip 10.2.30.0 0.0.0.15 any
 deny ip any any

! ---- Serv. Académicos (VLAN 40) ----
ip access-list extended ACL_EdB_ACADEMICOS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.40.0 0.0.0.31 host 10.0.1.1 eq 67
 permit ip 10.2.40.0 0.0.0.31 10.2.70.0 0.0.0.15
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.3 eq 80
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.3 eq 443
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.2 eq 80
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.2 eq 443
 permit icmp 10.2.40.0 0.0.0.31 10.2.70.0 0.0.0.15 echo
 permit icmp 10.2.40.0 0.0.0.31 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.2.40.0 0.0.0.31 any parameter-problem
 permit icmp 10.2.40.0 0.0.0.31 any packet-too-big
 permit icmp 10.2.40.0 0.0.0.31 any source-quench
 deny icmp any any
 deny ip 10.2.40.0 0.0.0.31 10.0.0.0 0.255.255.255
 permit ip 10.2.40.0 0.0.0.31 any
 deny ip any any

! ---- Telefones (VLAN 60) ----
ip access-list extended ACL_EdB_TELEFONES
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.60.0 0.0.0.31 host 10.0.1.1 eq 67
 permit ip 10.2.60.0 0.0.0.31 10.1.60.0 0.0.0.31
 permit icmp 10.2.60.0 0.0.0.31 10.1.50.0 0.0.0.15 echo-reply
 deny ip any any

! ---- Impressoras (VLAN 70) ----
ip access-list extended ACL_EdB_IMPRESSORAS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.70.0 0.0.0.15 host 10.0.1.1 eq 67
 permit icmp 10.2.70.0 0.0.0.15 10.2.10.0 0.0.0.255 echo-reply
 permit icmp 10.2.70.0 0.0.0.15 10.2.20.0 0.0.0.63 echo-reply
 permit icmp 10.2.70.0 0.0.0.15 10.2.30.0 0.0.0.15 echo-reply
 permit icmp 10.2.70.0 0.0.0.15 10.2.40.0 0.0.0.31 echo-reply
 permit icmp 10.2.70.0 0.0.0.15 10.1.50.0 0.0.0.15 echo-reply
 deny ip any any

! ---- Gestão (VLAN 80) ----
ip access-list extended ACL_EdB_GESTAO
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.80.0 0.0.0.15 host 10.0.1.1 eq 67
 permit tcp 10.1.50.0 0.0.0.15 10.2.80.0 0.0.0.15 eq 22
 permit tcp 10.2.80.0 0.0.0.15 10.1.50.0 0.0.0.15 established
 permit icmp 10.1.50.0 0.0.0.15 10.2.80.0 0.0.0.15 echo
 permit icmp 10.2.80.0 0.0.0.15 10.1.50.0 0.0.0.15 echo-reply
 permit ip 10.2.80.0 0.0.0.15 10.1.80.0 0.0.0.15
 deny ip any any

! ---- Convidados (VLAN 99) ----
ip access-list extended ACL_EdB_CONVIDADOS
 permit udp host 0.0.0.0 host 255.255.255.255 eq 67
 permit udp 10.2.99.0 0.0.0.7 host 10.0.1.1 eq 67
 permit ip 10.2.99.0 0.0.0.7 host 10.2.99.1
 deny ip 10.2.99.0 0.0.0.7 10.0.0.0 0.255.255.255
 permit icmp 10.2.99.0 0.0.0.7 any echo
 permit icmp 10.2.99.0 0.0.0.7 10.1.50.0 0.0.0.15 echo-reply
 permit icmp 10.2.99.0 0.0.0.7 any parameter-problem
 permit icmp 10.2.99.0 0.0.0.7 any packet-too-big
 permit icmp 10.2.99.0 0.0.0.7 any source-quench
 deny icmp any any
 permit ip 10.2.99.0 0.0.0.7 any
 deny ip any any
```

Aplicar cada ACL `in` na interface da respetiva VLAN (e0/2 = Alunos, e0/3 = Professores, e1/0 = Financeiros, e1/1 = Académicos, e1/2 = Telefones, e1/3 = Impressoras, e2/0 = Gestão, e2/1 = Convidados).

### Router-DC (proteção dos servidores)

```
ip access-list extended ACL_DC_SERVIDORES
 ! Respostas DHCP do DC para os edifícios
 permit udp host 10.0.1.1 any eq 68

 ! Informática: acesso total aos servidores e à gestão
 permit ip 10.1.50.0 0.0.0.15 10.0.100.0 0.0.0.7
 permit ip 10.1.50.0 0.0.0.15 10.0.80.0 0.0.0.3

 ! Website institucional (10.0.100.3): redes internas autorizadas
 permit tcp 10.1.10.0 0.0.0.127 host 10.0.100.3 eq 80
 permit tcp 10.1.10.0 0.0.0.127 host 10.0.100.3 eq 443
 permit tcp 10.2.10.0 0.0.0.255 host 10.0.100.3 eq 80
 permit tcp 10.2.10.0 0.0.0.255 host 10.0.100.3 eq 443
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.3 eq 80
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.3 eq 443
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.3 eq 80
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.3 eq 443
 permit tcp 10.2.30.0 0.0.0.15 host 10.0.100.3 eq 80
 permit tcp 10.2.30.0 0.0.0.15 host 10.0.100.3 eq 443
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.3 eq 80
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.3 eq 443

 ! Website institucional: internet externa (IPs não privados)
 deny tcp 10.0.0.0 0.255.255.255 host 10.0.100.3 eq 80
 deny tcp 10.0.0.0 0.255.255.255 host 10.0.100.3 eq 443
 permit tcp any host 10.0.100.3 eq 80
 permit tcp any host 10.0.100.3 eq 443

 ! Gestão dos edifícios → gestão do DC
 permit ip 10.1.80.0 0.0.0.15 10.0.80.0 0.0.0.3
 permit ip 10.2.80.0 0.0.0.15 10.0.80.0 0.0.0.3

 ! Servidor académico (10.0.100.2): só professores, académicos e informática
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.2 eq 80
 permit tcp 10.1.20.0 0.0.0.15 host 10.0.100.2 eq 443
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.2 eq 80
 permit tcp 10.2.20.0 0.0.0.63 host 10.0.100.2 eq 443
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.2 eq 80
 permit tcp 10.2.40.0 0.0.0.31 host 10.0.100.2 eq 443

 ! FTP: só Informática Ed-A (21 = controlo, 20 = dados)
 permit tcp 10.1.50.0 0.0.0.15 host 10.0.100.4 eq 21
 permit tcp 10.1.50.0 0.0.0.15 host 10.0.100.4 eq 20

 ! Nega o resto para as redes do DC
 deny ip any 10.0.100.0 0.0.0.7
 deny ip any 10.0.80.0 0.0.0.3

 ! Tráfego de passagem
 permit ip any any

interface [WAN do Router-DC virada para o Central]
 ip access-group ACL_DC_SERVIDORES in
```

As linhas de HTTP/HTTPS repetem as ACLs dos edifícios de propósito: a ACL do DC é a proteção final dos servidores.

### Router-ISP (perímetro)

```
no ip access-list extended ACL_INTERNET_IN
ip access-list extended ACL_INTERNET_IN
 permit icmp any any echo-reply
 permit icmp any any unreachable
 permit icmp any any source-quench
 deny icmp any any
 permit tcp any host 192.168.122.10 eq 80
 permit tcp any host 192.168.122.10 eq 443
 permit tcp any any established
 permit udp any eq 53 any
 deny ip any any

interface Ethernet1/3
 ip access-group ACL_INTERNET_IN in
```

O destino é o IP público (192.168.122.10) e não o IP interno do servidor, porque a ACL é avaliada antes da tradução NAT.

---

## 12. NAT/PAT e acesso externo

### PAT no Router-ISP

```
interface Ethernet1/3
 ip address dhcp
 ip nat outside
 no shutdown

interface Ethernet1/2
 ip nat inside

ip access-list standard NAT-INSIDE
 permit 10.0.0.0 0.255.255.255

ip nat inside source list NAT-INSIDE interface Ethernet1/3 overload
```

### Website institucional acessível da Internet (NAT estático)

O PAT só permite tráfego de dentro para fora. Para o inverso, usa-se port forwarding do IP público para o servidor institucional:

```
ip nat inside source static tcp 10.0.100.3 80  192.168.122.10 80  extendable
ip nat inside source static tcp 10.0.100.3 443 192.168.122.10 443 extendable
```

Validação a partir de um host externo:

```sh
curl http://192.168.122.10
curl -k https://192.168.122.10
```

- O IP privado do servidor (10.0.100.3) continua inacessível do exterior.
- Ping de fora para dentro continua bloqueado.
- Servidor académico e FTP continuam inacessíveis da Internet.

---

## 13. LACP (EtherChannel)

Cabos duplos entre os switches principais, com `channel-group X mode active` dos dois lados.

### Edifício A

| Switch | Portas | Port-channel |
| --- | --- | --- |
| SW-Bastidores-A | e2/3 + e3/3 → SW1-BA1 | Po1 |
| SW-Bastidores-A | e2/2 + e3/2 → SW2-BA2 | Po2 |
| SW1-BA1 | e2/3 + e3/3 → Bastidores | Po1 |
| SW1-BA1 | e2/2 + e3/2 → SW2-BA2 | Po2 |
| SW2-BA2 | e2/2 + e3/2 → Bastidores | Po1 |
| SW2-BA2 | e2/3 + e3/3 → SW1-BA1 | Po2 |

### Edifício B

| Switch | Portas | Port-channel |
| --- | --- | --- |
| SW-Bastidores-B | e2/3 + e3/3 → SW1-BB1 | Po1 |
| SW-Bastidores-B | e2/2 + e3/2 → SW11-BB2 | Po2 |
| SW1-BB1 | e2/3 + e3/3 → Bastidores | Po1 |
| SW1-BB1 | e2/2 + e3/2 → SW11-BB2 | Po2 |
| SW11-BB2 | e2/2 + e3/2 → Bastidores | Po1 |
| SW11-BB2 | e2/3 + e3/3 → SW1-BB1 | Po2 |

### Configuração (exemplo SW-Bastidores-A)

```
config t
interface range e2/2-3
 no description ParkingLot
 no switchport access vlan 999
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,50,60,70,80,99
 no shutdown
exit

interface range e2/3, e3/3
 channel-group 1 mode active
 no shutdown
exit

interface range e2/2, e3/2
 channel-group 2 mode active
 no shutdown
exit

interface range port-channel 1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk native vlan 99
 switchport trunk allowed vlan 10,20,50,60,70,80,99
 no shutdown
exit
```

No Edifício B, o allowed vlan é `10,20,30,40,60,70,80,99`.

Correção para funcionar: o `switchport nonegotiate` tem de sair das portas físicas e dos port-channels.

```
interface range e2/2-3, e3/2-3
 no switchport nonegotiate
interface range port-channel 1 - 2
 no switchport nonegotiate
```

Troubleshooting:

```
show etherchannel summary
show etherchannel port-channel
show interfaces port-channel 1 trunk
```

---

## 14. Private VLANs

Em todos os switches:

```
vtp mode transparent
vlan 70
 private-vlan primary
 private-vlan association 170
vlan 170
 private-vlan isolated
```

Adicionar a VLAN 170 aos trunks.

### Impressoras (isolated VLAN 170)

Porta de host (switch da impressora, ex. SW7-BB2, SW-Bastidores-B, SW1-BA1):

```
interface e0/2
 switchport mode private-vlan host
 switchport private-vlan host-association 70 170
 switchport nonegotiate
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 switchport port-security
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
```

Porta promiscuous (switch que liga ao router):

```
interface Ethernet1/3
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 70 170
 no shutdown
```

### Convidados (SW8-BB2)

```
vlan 99
 private-vlan primary
 private-vlan association 199
vlan 199
 private-vlan isolated

interface e0/2
 switchport mode private-vlan host
 switchport private-vlan host-association 99 199
 spanning-tree portfast
 spanning-tree bpduguard enable
 no shutdown
```

Se a VLAN 99 tem de ser nativa e de convidados, a alternativa é abandonar a PVLAN neste segmento e isolar com ACLs no router.

### Datacenter (SW-DC)

```
vtp mode transparent
vlan 100
 private-vlan primary
vlan 110
 name SERVIDORES-ISOLATED
 private-vlan isolated
vlan 100
 private-vlan association 110

! Hosts
interface range et0/0-2
 switchport mode private-vlan host
 switchport private-vlan host-association 100 110

! Router (promiscuous)
interface et1/2
 switchport mode private-vlan promiscuous
 switchport private-vlan mapping 100 110
```

---

## 15. Notas para o relatório

- **ICMP nas ACLs de alunos/professores:** o ping a 8.8.8.8 pára no `deny icmp any any`, mas há Internet. O ICMP Echo foi restringido por ACL e o acesso à Internet foi validado por HTTP/HTTPS (`curl`), sem necessidade de permitir ICMP.
- **VLAN de Informática:** não foi necessário restringir, porque tem acesso total.
- **VLAN de Gestão:** só a rede de Informática pode iniciar comunicações com os equipamentos de gestão. Numa implementação real usar-se-ia SSH (TCP/22); neste projeto o ICMP foi usado para validar a conectividade. A ACL permite pedidos da VLAN de Informática e bloqueia tentativas iniciadas a partir da Gestão.
- **Convidados (Ed-A):** manteve-se o ping a 8.8.8.8 para não ser preciso outro PC Linux; no Ed-B só havia um convidado.
- **Router-ISP:** a ACL funciona como filtro de perímetro. Permite apenas HTTP/HTTPS ao servidor institucional, aceita respostas TCP a sessões internas (`established`) e restringe o ICMP aos tipos necessários, bloqueando todo o tráfego não identificado.
- **Significado do ICMP permitido:**
  - `echo-reply`: deixa voltar as respostas a pings feitos de dentro.
  - `unreachable`: mensagens de erro quando o destino não existe ou a porta está fechada; necessário para o TCP e diagnóstico.
  - `source-quench`: pede ao remetente para abrandar; obsoleto mas inofensivo.
- **Segurança de L2:** portas não usadas desativadas e na VLAN 999, DTP desligado nos trunks (`nonegotiate`) contra VLAN hopping, PortFast + BPDU Guard e Port Security (sticky, máximo 1, `violation restrict`) nas portas de acesso.

---

## 16. Pontos a verificar

Inconsistências que encontrei nas notas originais e que convém confirmar antes de entregar:

1. **IP dos servidores:** o endereçamento diz 10.0.100.x, mas os netplan do Inst e do Acad usam `10.0.0.3/29` e `10.0.0.2/29`, e o teste de FTP usa `10.0.0.4`. Neste ficheiro uniformizei para 10.0.100.x, mas a LAN do Router-DC (e1/2 = 10.0.0.1/29) está em 10.0.0.0/29, e não em 10.0.100.0/29. Os servidores e o gateway têm de estar na mesma sub-rede.
2. **Gateway do Acad:** o netplan usa `via: 10.0.100.1`, enquanto os outros dois usam `10.0.0.1`.
3. **Máscara dos servidores:** a tabela de IPs manuais indica 255.255.255.240 (/28), mas os netplan usam /29.
4. **Rota de gestão do DC:** o Central tinha `10.0.80.0/29` e foi corrigido para `/30`; a ACL do DC também usa `0.0.0.3` (/30), enquanto o SW-DC usa 10.0.80.2 com máscara /29.
5. **Página do Acad:** a tag `</title>` estava mal escrita (`UMaia/title>`); já está corrigida acima.
6. **Gateway do SW-DC:** a nota inicial diz que a gestão do DC é feita sem VLAN 80 e com gateway 10.0.0.1, e mais abaixo usa VLAN 80 com gateway 10.0.80.1. Ficou a versão da VLAN 80.
7. **ACL do DC:** o `permit ip any any` no fim vem depois dos `deny ... any 10.0.100.0` e `10.0.80.0`, portanto só afeta tráfego de passagem; confirmar que é isso que queres.
8. **DHCP excluded-address 10.1.80.1 – .7 e 10.2.80.1 – .13:** cobrem os IPs dos switches; garantir que o range corresponde à tabela de gestão.
