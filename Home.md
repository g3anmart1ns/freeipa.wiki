# Instalação do FreeIPA no Oracle Linux 9

## Instalação dos pacotes necessário
```console
# dnf update
```

```console
# dnf provides ipa-server
Última verificação de expiração de metadados: 0:43:56 atrás em dom 12 fev 2023 17:51:43.
ipa-server-4.9.8-7.0.1.el9_0.x86_64 : The IPA authentication server
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server = 4.9.8-7.0.1.el9_0

ipa-server-4.10.0-6.0.1.el9.x86_64 : The IPA authentication server
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server = 4.10.0-6.0.1.el9

ipa-server-4.10.0-7.0.1.el9_1.x86_64 : The IPA authentication server
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server = 4.10.0-7.0.1.el9_1

ipa-server-4.10.0-8.0.1.el9_1.x86_64 : The IPA authentication server
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server = 4.10.0-8.0.1.el9_1
```

```console
# dnf provides ipa-server-dns
Última verificação de expiração de metadados: 0:44:59 atrás em dom 12 fev 2023 17:51:43.
ipa-server-dns-4.9.8-7.0.1.el9_0.noarch : IPA integrated DNS server with support for automatic DNSSEC signing
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server-dns = 4.9.8-7.0.1.el9_0

ipa-server-dns-4.10.0-6.0.1.el9.noarch : IPA integrated DNS server with support for automatic DNSSEC signing
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server-dns = 4.10.0-6.0.1.el9

ipa-server-dns-4.10.0-7.0.1.el9_1.noarch : IPA integrated DNS server with support for automatic DNSSEC signing
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server-dns = 4.10.0-7.0.1.el9_1

ipa-server-dns-4.10.0-8.0.1.el9_1.noarch : IPA integrated DNS server with support for automatic DNSSEC signing
Repositório: ol9_appstream
Resultado a partir de:
Fornece    : ipa-server-dns = 4.10.0-8.0.1.el9_1
```

```console 
# dnf install ipa-server-dns ipa-server
```

## Configurando a VM
```console 
# hostnamectl set-hostname ipa-01.example.com
```

```console 
# nmcli con mod eth0 ipv4.method manual ipv4.addresses 203.0.113.250/24 ipv4.gateway 203.0.113.1
# nmcli con mod eth0 ipv6.method manual ipv6.addresses 2001:db8:a:fff::af/64 ipv6.gateway 2001:db8:a:fff::1
# nmcli con mod eth0 ipv4.dns "203.0.113.250"
# nmcli con mod eth0 ipv6.dns "2001:db8:a:fff::af"
# nmcli connection down eth0 ; sudo nmcli c up eth0
```

```console 
# echo -e "$(hostname -I | cut -f1 -d' ')\t$(hostname -f)\t$(hostname -s)" | tee -a /etc/hosts
203.0.113.250   ipa-01.example.com      ipa-01
```

```console 
# echo -e "$(hostname -I | cut -f2 -d' ')\t$(hostname -f)\t$(hostname -s)" | tee -a /etc/hosts
2001:db8:a:fff::af      ipa-01.example.com      ipa-01
```