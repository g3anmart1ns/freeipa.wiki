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

```console
foo@bar:~$ whoami
foo
```