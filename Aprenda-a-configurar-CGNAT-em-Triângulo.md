![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi7iloFcv599s2Xspd3I7OiPZHHkGwNwml5MHxA8d3iYJbhGSwfcDlSyut1VSVCDmaRnvGA7uLumQsYG8f0i71p8M9hEvpyJ4CExXRlO09kHfLi6Cc3lrWXH5SevSdgPzFeZcLBTxmtH5BBFSdE3YRvA37O4ZFXz42TO7kfi-VY_ZvW0mZx8Ne3ICL7pLU/s320/Captura%20de%20tela%20de%202024-12-10%2008-08-44.png)

**Configuração de CGNAT no RouterOS da MikroTik**

Você sabe configurar um CGNAT (Carrier Grade Network Address Translation) no RouterOS da MikroTik?

Embora a configuração do CGNAT seja uma tarefa relativamente simples hoje em dia, devido à abundante de scripts disponíveis no mercado, muitas vezes as configurações básicas, como Rotas Estáticas, OSPF e outros elementos essenciais, ainda são negligenciadas.

Na figura abaixo, temos a configuração mais comum utilizada pelos Provedores de Internet, onde o Concentrador é configurado para forçar o tráfego de CGNAT a passar pelo CGNAT antes de chegar à Borda, com as informações do IP público usado. Já os clientes fora do tráfego CGNAT têm seus pacotes enviados diretamente à Borda com seus IPs públicos respectivos.


***


**1 - Laboratório**

Nosso laboratório está sendo executado em um ambiente VirtualBox, utilizando o RouterOS 6.46.8 como sistema base. Neste exemplo, configuraremos um CGNAT, atribuindo 1 IP público para até 32 IPs privados, disponibilizando 2.000 portas por cliente.

A configuração será feita de duas maneiras:

    a. Por rota estática
    b. Utilizando OSPF entre os três equipamentos do cenário

Além disso, realizaremos testes com um cliente utilizando IP público.

Observação: Testaremos também clientes com IP público "fictício" direto, sem passar pelo CGNAT, para mostrar o tráfego da rota. Utilizaremos VLANS nas configurações.


***
![](https://blogger.googleusercontent.com/img/a/AVvXsEiIJj9zruUAV5hZr2tpNWGw_SRGIiJuLHYJ6g7FjjJW-HMZCg06kMew0bG-YlQjYb06-2t1HkFtLdxpAZaKW8DUWklvzTNgLngf8GcUlSob6KeUupKksseqr6mZFR-65IIHRTyC9WYES2Ro1_SlxyvPmn_Ua0wTE6dtiGrYHVIuA4yFcwOR3wo8Us1ftNE=w640-h192)

Nessa configuração acima usando o PPPoE "samuelcorrea" que está com IP 100.64.0.31 ou seja ip de CGNAT, notamos que o nosso tráfego, vai para primeiro o Concentrador depois disso ele nos joga para o CGNAT após isso ele nos joga para a BORDA e depois para a nossa Operadora Venus até o Destino final 1.1.1.1.

***
![](https://blogger.googleusercontent.com/img/a/AVvXsEg_FCIabRZm4FSpx5Q-2P9_l1rWUywjg0RXNNGATJT5O0FBrUrD-16c-xYbWy84q7BFK_P8Oh5EusbptQ9i7vKo66btZ1ideE066i5G4QDr2ag33HCqV8lPihaR-NBjWEHqPkOy80zkGDEhk1yDM-f_edBFmS8G0u0xfvG_2iR-ueu7pE-QYXjyoJOqH14=w640-h178)

Nessa configuração notamos acima usando o PPPoE "brunasantos" que está com o IP 100.100.201.255 ou seja ip publico, notamos que o nosso tráfego, vai para primeiro o Concentrador depois disso ele joga direto para a Borda e após a nossa Operadora Venus até o Destino final 1.1.1.1
2 - Configurações

Abaixo, mostramos as configurações estáticas entre CGNAT, Borda e Concentrador, com OSPF inicialmente apenas entre Borda e Concentrador.
Configurações do lado do Concentrador


***
![](https://blogger.googleusercontent.com/img/a/AVvXsEiPIo8hUG972eSuCPwH3pqXWV09XdZbSVkk6B3ij0KckyrmOHEvXMkR9L-e8tn8xoFL8soJW7_nuqn7aoAosaDsz79BI8mIwwROtdiDO7weY2X3b9cC9kBu2R87oI-b-_QspeznBPhjvQVkm4fSAvDAYn-pnqyywTWGQHVN5p11h2Bd94rLPHQLSiRPjCM=w640-h342)

Configuração do Concentrador e CGNAT via OSPF

No exemplo acima, o nosso Concentrador se comunica com a Borda utilizando OSPF. Contudo, é necessário realizar algumas configurações adicionais, como filtros no OSPF do Concentrador e marcações de rota, para que o CGNAT funcione corretamente.

**Passo 1: Desabilitar o NAT no Concentrador**

Primeiramente, precisamos garantir que o Concentrador não tenha NAT habilitado. Para isso, devemos ajustar a configuração de Tracking de Conexões:

    Acesse o menu IP -> Firewall -> Connections -> Tracking.
    Alterar o campo Enabled de "auto" para "no".
    Clique em Apply.

Este ajuste é necessário porque o Concentrador não deve realizar NAT.
Configuração via CLI

Execute o seguinte comando no terminal:

`/ip firewall connection tracking set enabled=no`

**Passo 2: Criar a Marcação de Rota (Mangle)**

Agora, precisamos criar uma marcação (ou "etiqueta") para os clientes com IPs privados, conhecidos como IPs do CGNAT. No nosso exemplo, estamos utilizando um IP público fictício que corresponde a uma faixa de 32 IPs privados, totalizando 2.000 portas por cliente.

    Acesse IP -> Firewall -> Mangle.
    Crie uma regra prerouting para marcar o tráfego de entrada (antes do roteamento) com o endereço IP 100.64.0.0/27.

A configuração deve ter a seguinte ação: marcar a rota com a tag "ROTA-CGNAT". É importante manter o Passthrough habilitado para evitar problemas na filtragem de pacotes já abertos.
Configuração via CLI

Execute o comando abaixo para criar a regra de marcação:

`/ip firewall mangle add src-address=100.64.0.0/27 action=mark-routing new-routing-mark="ROTA-CGNAT" passthrough=yes`

**Passo 3: Criar a Rota Estática**

Por fim, precisamos criar uma rota estática para direcionar os pacotes dos clientes para o ROTEADOR de CGNAT. Para isso, adicione uma rota que aponte para o gateway do CGNAT, garantindo que a marcação "ROTA-CGNAT" seja aplicada corretamente.

    Acesse IP -> Routes.
    Crie uma nova rota com a seguinte configuração:

    Destinação: 0.0.0.0/0 (internet)
    Gateway: 192.168.180.5 (IP do CGNAT)
    Marca de Rota: "ROTA-CGNAT"

Configuração via CLI

Use o comando abaixo para adicionar a rota:

`/ip route add dst-address=0.0.0.0/0 gateway=192.168.180.5 routing-mark="ROTA-CGNAT"`

Conclusão

Com essas configurações, o lado do Concentrador estará devidamente ajustado para funcionar com o CGNAT. As etapas garantem que o tráfego dos clientes com IPs privados seja corretamente direcionado para o roteador de CGNAT, com a marcação de rota e filtragem apropriadas.


***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEia9x563LxRSWHpfhPGkQ7tZUAEcCOo_zrz2gOYqbNUetE_J4Lgj_v2OsUc9qV5P21y24ju88BqYlg7sUg7vXit1es-i6FetereTE0SE03cHHHlIh9L3QPpi31VLGLloxvyNw5rOH-DuwkhiSCzQteOMekh79tBKhy0q53aYsUeNk8BYoAOij0U-Er7MoM/w640-h355/CGNAT%20-%20GERAL1.png)

Configurações do CGNAT

Acima, apresento algumas informações sobre a configuração do CGNAT!

No treinamento/artigo, utilizamos configurações baseadas em roteamento estático e também dinâmico via OSPF. Na imagem acima, é possível visualizar todos os detalhes dessas configurações.

Vale destacar que, no menu IP > Firewall > NAT, onde o CGNAT é efetivamente configurado, não detalhamos as regras específicas, pois elas podem variar de acordo com as necessidades de cada provedor. No entanto, as maiores dificuldades geralmente estão relacionadas à configuração correta dos parâmetros de Uplink e Downlink.


***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEh21yem3oZs2dJ9fIzsza6Mxh9ljoqY74H1k8bgE2p6UpRrRmjXkOkTy0ePFHU0gl_aCVrA5ZytpwE18I5v77Rz3f8bJLtT2D0IXtwS99VttA_ync17_NtYtYANrZCIroWZabf7v9ib7vd8xC7kodG_WZaWV9z9UATM_PXiJhGZoRAjx5-9MZhFBo281tw/w640-h236/CGNAT%20BLOG.png)

Na imagem acima, podemos observar como estão configuradas as interfaces do nosso CGNAT, 
tanto para UPLINK quanto para DOWNLINK. Utilizamos a VLAN 500 para o UPLINK, 
que recebe o tráfego vindo da borda/BGP, e a VLAN 501 para o DOWNLINK, 
direcionado ao concentrador PPPoE.

***
![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEi5F-I0_8rZBqZasdZCKF1VkupcBXzwXRUztgoIuhtqpvKWIeDSh8LMzxjKuMCqVqa9UHatQ84-qehRMaiH6Uss9SxaZMo-1F-yG6LDoVxqHHyuifkjAiH2suxB0HVlfwxbC8mHZ7JVA476-QO7alnvlWpUS6lzoX7NKW5CFwx9csaeK7sJo7KFM-bpN6A/w640-h220/CGNAT%20-%20BLOG3.png)

Na imagem acima, estão as configurações de IPs utilizadas no nosso exemplo. 
Observe que, como utilizamos OSPF, seguimos a boa prática de configurar um IPv4 exclusivo para o Router ID. 
Além disso, note que os IPs de ponto a ponto, tanto da borda para o CGNAT quanto do CGNAT para o concentrador, 
estão atribuídos às VLANs e não diretamente às interfaces físicas.

***

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjmxVXUxM_teIaXj_dH6jYptbYC7J3lW4rsEjnJqJDU9kHnNu5Szcesbxb7LGpGABh2E-j9AkEQcWfKZHXBI6yadieatv_ksIqPDscTwxOmtsWuaQZipMJRs4RyBEOqBHXCjptCUredurcDYHiB1GvrSzkgiFLoEOLUcox9cAHR2_hcN6BA4z3Pl9gj2OQ/w640-h268/CGNAT%20-%20BLOG2.png)

Na imagem acima, estão as informações de Rotas Estáticas do nosso CGNAT. A rota 0.0.0.0/0, que representa o destino para a internet, está apontando para a borda, enquanto a rota 100.64.0.0/27 está direcionada para o concentrador, que é onde esses IPs estão configurados.

Além disso, podemos observar o bloco 100.100.203.0/23 configurado como blackhole. Esse bloco público fictício é utilizado para podermos anunciá-lo ao BGP (ou à borda) de forma controlada, utilizando OSPF com as configurações corretas, conforme mostrado na primeira imagem.

***

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEgkZybEwjXfxyTGEaY0XsNfOQDVxytKzsc0HzlbXA92IXBxUyoRuYy2Hwt0PfBVcMejGSYrLKRnpB9rL07kjIwt0-RkwKfYSC6R6SY21TXu64bkfJ7YqjgFblITVFLQtccJ-8ES4LB0Qu4aY0zm9CBAtZGpyvHD3cy3p5lNfJw87CLsxOmHclZ88kKnXyE/w640-h464/BORDA.png)

Na borda, como a comunicação está configurada via OSPF, apenas o bloco público é exibido corretamente.

Também podemos observar que o IP de ponto a ponto (PtP) entre a borda e o CGNAT está atribuído à VLAN 500, garantindo a conectividade entre os dois elementos da rede.


***

![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEguKIh92s9Q0B2gMU4WUgDxt9thbR0oAcO67hsPp_uKZT8wxJla9AOY0qwaC4tcU5eX9FDSdC1bG4SQk1siLrbStvyWMtRe2S-qtktHxbdRu0zl8p5pl1hzhSmseLLH8J1790AAOQTBkK9Xc2G_Gh2wwPdTxDGHaFD-c6YKEvGdOnxqEEHYdfmYZePM7sg/w640-h32/FILTERS.png)

Observação: Não se esqueça de aplicar os dois filtros na borda para evitar problemas de roteamento ou conflitos de IPs oriundos do OSPF de outros equipamentos!

    a. OSPF IN: Negamos os prefixos privados provenientes do concentrador.
    b. OSPF OUT: Bloqueamos o anúncio de prefixos públicos via OSPF.

Esses filtros garantem um controle mais eficiente do tráfego e evitam configurações indesejadas na rede.