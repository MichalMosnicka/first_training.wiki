# Základní linuxové příkazy

## Souborový systém a adresářová struktura

## Uživatelé a přístupová práva

## Procesy

## Networking

**ip a**
Výpis konfigurace sítě

```text
michal@debian:~/data/first_training.wiki$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute
       valid_lft forever preferred_lft forever
2: wlp0s20f3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether b0:dc:ef:c4:f4:23 brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.89/24 brd 10.0.0.255 scope global dynamic noprefixroute wlp0s20f3
       valid_lft 85002sec preferred_lft 85002sec
    inet6 fe80::b2dc:efff:fec4:f423/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

## Instalace a správa balíků


