![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi7iloFcv599s2Xspd3I7OiPZHHkGwNwml5MHxA8d3iYJbhGSwfcDlSyut1VSVCDmaRnvGA7uLumQsYG8f0i71p8M9hEvpyJ4CExXRlO09kHfLi6Cc3lrWXH5SevSdgPzFeZcLBTxmtH5BBFSdE3YRvA37O4ZFXz42TO7kfi-VY_ZvW0mZx8Ne3ICL7pLU/s320/Captura%20de%20tela%20de%202024-12-10%2008-08-44.png)

**Como entrego um /30 ou /29 para meu Cliente?**

Você sabia que é possível entregar um bloco roteável para um cliente? Isso é particularmente comum quando utilizamos sessões com IPs públicos, como /30 ou /29. Nessas situações, é comum utilizar os primeiros prefixos. Por exemplo, em uma rede /30, podemos usar 100.100.208.1/30 para a operadora e 100.100.208.2/30 para o cliente. Isso acaba inutilizando os IPs 100.100.208.0 e 100.100.208.3, que poderiam ser utilizados.

O mesmo ocorre quando fornecemos um bloco /29. Utilizamos os primeiros prefixos, como 100.100.208.1/29 para a operadora e 100.100.208.2/29 para o cliente, inutilizando, assim, os IPs 100.100.208.0 e 100.100.208.9/29, que poderiam ser aproveitados.

Neste artigo, vamos demonstrar como configurar isso no Mikrotik. Vale lembrar que essa configuração pode ser aplicada tanto para clientes que utilizam IPs públicos quanto aqueles que estão atrás de CGNAT.

Você pode realizar esse “roteamento” utilizando PPPoE, IP estático ou DHCP, desde que o IP do gateway do cliente seja fixo no concentrador, garantindo que ele não se desconecte e receba outro range de IPs.

A seguir, vamos mostrar as configurações tanto via Terminal/CLI quanto pela interface gráfica do Mikrotik.

Exemplo 1: IP /32 de CGNAT

Neste primeiro exemplo, vamos configurar um cliente autenticando via PPPoE, recebendo o IP 100.64.15.15. O objetivo é fixar esse IP no cliente e configurar o roteamento.

***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEj_i290n60llgXvEmqHfFZ_y32Iey9acNQpj3ixqI3-69qnkBrG8FRyllndJI-pAtP-1ygd0BhfPRI3v2yXodKu4Kl4M9Dogth8pmg_nAfmTj2aLT2gxPSATzsYs7EkcvWnQgZ8LrZfrWUz4hyphenhyphenWm59pRDEMy4XITutzenVE2liN61g6TyU114qoIagPBEM/s320/Captura%20de%20tela%20de%202024-12-10%2008-49-31.png)

**1. Acesse o Mikrotik via Terminal (CLI)**

Comandos para adicionar a rota estática:

` /ip routes add dst-address=100.100.208.0/30 gateway=100.64.15.15 check-gateway=ping comment="Rota Estatica - SACJ"`

Neste caso, estamos configurando uma rota estática para o bloco /30, direcionando para o gateway 100.64.15.15, o IP do cliente no CGNAT.

***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhT6TbXf9JperEnnwK7p4JQxhjjEsh_mi5xwIMufBQzqn_8LPLow9Zdcf9L0-PF886J59oqUC6YxraVKBQ9Y7IN6JSd6mVFCC4U5LJ_CGpWUGhyQxcHe-kI4rXLbjqAaXxPHh8TAeBrQGk0_t5Jw0egDB3lQ5xA1YylGGt6QCAY5sOFvRdXVx8ei4A7Tds/s320/Captura%20de%20tela%20de%202024-12-10%2008-49-49.png)

**2. Configuração para um bloco /29**

Comandos:

`/ip routes add dst-address=100.100.208.0/29 gateway=100.64.15.15 check-gateway=ping comment="Rota Estatica - SACJ"`

Aqui, a configuração é similar, mas agora aplicamos o roteamento para um bloco /29.

Exemplo 2: IP /32 Público

***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjZKcFLYuDIhU9U5zGCjluvsmTXcWPMFwd4Jiy966m5wxldWJA9jqgDzkHh-KqDrZBm_ZzZO7Ko10OzJrv9DnpRRymonEKXrgv7VgHJ03hVba7_aH8KTzLxXhgEBuoJcn4nbWGLO4EpDzn_rbA1YVjKshEmGcGtsBEtbSn3jdoQYs-pS29rddR-lxXFlng/s320/Captura%20de%20tela%20de%202024-12-10%2008-54-19.png)

Agora, vamos considerar um cenário onde o cliente possui um IP público, autenticando via PPPoE. O cliente "samuelcorrea" está recebendo o IP 100.100.209.15. O procedimento é similar ao do exemplo anterior.

**1. Acesse o Mikrotik via Terminal (CLI)**

Comandos para adicionar a rota estática:

` /ip routes add dst-address=100.100.208.0/30 gateway=100.100.209.15 check-gateway=ping comment="Rota Estatica - SACJ"`

Neste caso, estamos configurando o roteamento para um bloco /30, utilizando o gateway 100.100.209.15, o IP público do cliente.

***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjG1UDEDWCg-4AYpYSK2-61n9XzQA5f0YAR-5Jm4sUhTSh_v8rSFx_dSKdJhU7fdzznnfGs_hOH8-2cJIGBCWB5z9cvj8kztsYu-UzMEhL5LCk4kRnr_ixdPHHporGKZ9cjohRhrwoJAyDhfBb_JU5br6s5e56vHOs31DzkDzh-DYJ5V2hOwN3KNuJOoio/s320/Captura%20de%20tela%20de%202024-12-10%2008-54-29.png)

**2. Configuração para um bloco /29**

Comandos:

` /ip routes add dst-address=100.100.208.0/29 gateway=100.100.209.15 check-gateway=ping comment="Rota Estatica - SACJ"`

A configuração é análoga, mas agora direcionamos o tráfego para o bloco /29.

***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg7mdKBTbtXioHstyIGIHRaH0ToBuNepdJf72-JUsFFSSTV2hlJHR6cqysW8-6TBC53TN8KYOKtVNIdpb0BlilOtJg46B2ripeBl-ghR1o9ngYYbKGz2Y3yOZJnyhv806h7VaOIEXPTeadiDoTg-xaEFJrjrTNtBQ6aH991Oe2Ox1M_GbT8w3B8lbbXy1g/s320/Captura%20de%20tela%20de%202024-12-10%2009-00-02.png)

**Roteamento com IP Privado**

Se o cliente se autentica via IP privado, conforme comum em redes internas, o processo é um pouco diferente, mas segue a mesma lógica. Normalmente, utilizamos IPs como 192.168.x.x ou 172.16.x.x. Ao fechar a sessão /30, temos algo como:

a. Lado da operadora: 172.16.1.1/30
b. Lado do cliente: 172.16.1.2/30

Nesse caso, vamos também configurar o roteamento em IP Routes, mas com o gateway apontando para o IP do cliente, ou seja, 172.16.1.2. Abaixo estão os exemplos de configuração:

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjYRbPrqBThSl1zpS6bD4WPT4OBepXe93xQweouF9Jzzjm7oLpj4DBkcOEoPaA7tT507xKhkjQhQub4IYfVuSFI_9TVZbrharVwe-VheygcQXx5THdvk9g0FBU2SRydwLhSWoDQ0-BHYq3Fb3V_DOThozrLNIP07BxnC4eyO0OlV_h06xsACn9eCg4gEGI/s320/Captura%20de%20tela%20de%202024-12-10%2009-00-24.png)

**1. Comandos para o bloco /30**

Comandos:

` /ip routes add dst-address=100.100.208.0/30 gateway=172.16.1.2 check-gateway=ping comment="Rota Estatica - SACJ"`

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh5kvF5XK7jwS1yD_jBlkFgskObZH72DBOy0W0mj_Yq95P4YtowbgQXmUTpSoa-0Eu7mibT5MhKshrRbw59GJepzpTf8JsNRLRy8iLFE9wEX0rk-51X5GllIc7Sh5dHn1LFwPB1dCGSSAsYblN2nCoKY8dHu288n0O0NBmuHi_sMU4Oe0LZwAocPTgsuas/s320/Captura%20de%20tela%20de%202024-12-10%2009-00-32.png)

**2. Comandos para o bloco /29**

Comandos:

`  /ip routes add dst-address=100.100.208.0/29 gateway=172.16.1.2 check-gateway=ping comment="Rota Estatica - SACJ"`

Considerações Finais

Como vimos, o processo de roteamento para entrega de um bloco IP para um cliente, seja via PPPoE, IP estático ou DHCP, pode ser configurado de maneira simples no Mikrotik, garantindo que o cliente utilize os IPs de maneira eficiente. Ao fixar o gateway do cliente no concentrador, garantimos que a sessão seja mantida estável e sem desconexões.

Aproveite as opções de configuração via CLI ou interface gráfica para atender às necessidades do seu ambiente de rede!