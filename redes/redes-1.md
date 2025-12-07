# Redes de computadores.
## Aqui estão anotações que estou fazendo enquanto estudo esse tema

---

# Definindo ***"Redes de computadores"***
Redes de computadores estão por todo lado, sejam redes profissionais ou pessoais, quando não estamos conectados em alguma rede, com certeza estamos fazendo uso de algo que está sendo provido com a ajuda de alguma rede de algum lugar do mundo, somos dependentes de redes residenciais, onde conectamos nossos computadores e celulares, porém na industria, existe uma depêndencia ainda maior, e a maioria das industrias não conseguem seguir sua operação caso ocorra algum problema em sua rede.

> Pode se definir **Redes de computadores** como um ou mais computadores interconectados por um meio de comunicação que tem por finalidade o compartilhamento de recursos ou informações.

OBS: Embora possa parecer estranho, a internet ou *world wide web* não é uma rede, e sim um conjunto de redes que forma um sistema distribuído.

# Padrões de redes
Padrões são necessários, pois deve-se seguir uma grande variedade de regras, acordadas entre as empresas que desenvolvem o software e o hardware, caso contrário pode ocorrer problemas de compatibilidade e as redes não operarem adequadamente.

> **Um protocolo define o formato e a ordem das mensagens trocadas entre duas ou mais entidades comunicantes, bem como as ações realizadas na transmissão e/ou no recebimento de uma mensagem ou outro evento (KUROSE, 2010, p. 7**

A princípal função dos protocolos é criar uma maneira dos dispositivos se comunicarem, enquanto os serviços de rede são as aplicações propriamente ditas, usadas pelos usuários da rede.

# Classificação de redes

## Local Area Network - **LAN**
> Uma rede privada de pequeno alcance, utilizado para interconectar computadores, impresoras ou servidores dentro de um mesmo prédio.

**Caracteristicas:** Altas taxas de transferência, baixos índices de erro e custo relativamente baixo.

**Variação:** WLAN *(Wirelles LAN)* que são redes locais sem fio que utilizam algum emio de tecnologia de interconexão cujo meio de transmissão é o ar, o mais comum deles sendo o Wi-Fi.

## Metropolitan Area Network - **MAN**
> Tem o alcance de uma cidade, geralmente utilizadas para interligar empresas e universidades, se a rede for maior que uma cidade, será considerado **MAN**.

## Wide Area Network - **MAN**
> Redes geograficamente distribuidas, geralmente de grande abrangência, inteligam cidades, estados, países e até continentes.

**Variação:** WWAN redes de telefonia móvel ou satélites.

# Tipos de redes
## Cliente-Servidor
São aquelas em que a arquitetura foi desenhada para um ou mais dispositivos, chamados clientes, os clientes iniciam sessões, esperam uma resposta positiva do servidor e solicitam uma ação, a ação é então executada pelo servidor que retorna uma resposta ao cliente.

## Peer-to-Peer
Dispositivos dentro da rede se comunicam diretamente sem a necessidade de um servidor.

## Redes ubíquas
Também conhecidas como redes pervasivas, são aquelas onipresentes, capazes de se espalhar por toda parte sem que haja necessariamente uma conexão física. Ex.: Controle de sistema de iluminação de uma casa por controle remoto ou gestos humanos, um videogame controlado por gestos.

# Dispositivos de comuncação entre redes
- Hub
- Switch
- Roteador
- Access point
- Firewall
- Moden
- Switch multicamadas

## Hub
Equipamentos utilizados para redes locais de pequeno porto com a função de interligar computadores, impressoras e outros dispositivos.

## Switch
Um Hub só que mais rápido, pois possuem *Source Address Table (SAT)*, ou tabela de endereceços MAX *(Media Access Controll)*, que é responsável por armazenar informações de endereço relativas a cada dispositivo que está conectado a ele, ou seja SAT ou MAX registram endereços da porta em que o dispositivo está conectado e quando uma mensagem e destinada aquele dispositivo, ela só é destinada a porta em que ele está conectado e não para todas como no hub, nesse caso não existe mais um *Broadcast* das mensagens e sim um *Unicast*.

## Roteador
São equipamentos com a finalidade de interligar redes, sejam elas locais ou de longa distância, possui um endereço lógico (IP).

## Access point
São equipamentos que têm a função de prover conexão sem fio entre os dispositivos da rede.

## Firewall
É um equipamento de segurança que tem por finalidade controlar o tráfego que passa pela rede.

## Modem
Transforma sinais analógicos em sinais digitais e vice e versa.

## Switch multicamadas
São equipamentos que atuam como switch, roteador e firewall tudo junto.

# Topologia de redes
- Barramento
- Anel
- Estrela
- Malha
- Hierárquica

Topologia é um desenho no qual é possível visualizar localidades, links, equipamentos WAN/LAN, posicionamento dos servidores, aspectos de segurança e grupos de usuário, no geral é a forma de mapear uma rede.


## Barramento
Todos os elementos compartilham um só meio de transmissão.

## Anel
Parecida com o barramento, mas ao invés de ser em linha reta, possui suas duas pontas conectadas, montando o formato de um anel.

## Estrela
Possui um elemento central que faz a distribuição dos dados, tornando os computadores da rede independentes.

## Malha
Possui seus dispositivos conectados a mais de um elemento, geralmente utilizada em redes WAN.

## Hierárquica
Um modelo de rede em camadas que deixa claro as funções de cada uma delas.
- **Acesso**: Onde ficam os dispositivos dos usuários.
- **Distribuição**: Responsável por agregar as conexões dos diversos switches da camada de acesso.
- **Core**: Fornece conexões de alta velocidade e com alto grau de confiabilidade.

# Arquitetura de protocolos de redes
- Modelo OSI
- Arquitetura TCP/IP
- Correlação entre modelos TCP/IP  e OSI

## Modelo OSI
Formalizado em 1983 para padronizar a indústria de software e hardware de rede.

### Camadas
São abstrações criadas no modelo OSI para diferenciar as funções ou partes de uma comunicação.

Existem 7 camadas:
- Aplicação
- Apresentação
- Sessão
- Transporte
- Redes
- Enlace
- física

#### Encapsulamento
A divisãqo em camadas do modelo OSI cria a necessidade de cada uma delas inserir informações pertinentes a si próprias, por exemplo endereços e controles.

#### Comunicação entre camadas
Cada camada insere um cabeçalho com as informações pertinentes a ela e que serão utilizados pela camada no destintário.

## Arquitetura TCP/IP
Atualmente é a arquitetura mais usada mundialmente.

### Camadas
- Aplicação
- Transporte
- inter-redes (rede)
- host/rede

As camadas comportam-se de maneira mais ágil e simplificada.

# Camada de Aplicação
- Protocolos

Na arquitetura TCP/IP essa camada engloba três camadas altas do modelo OSI: aplicação, apresentação e sessão.

## Protocolos
### HTTP - Hypertext Transfer Protocol
Tem seu funcionamento baseado no procedimento de requisição e resposta, ou seja o cliente é responsável por enviar as requisições de conteúdo para o servidor, e o servidor response, com arquivos HTML, por exemplo.
Utiliza o conceito de estabelecimento de sessões, iniciadas pelos clientes por meio de portas (*sockets*) de conexão. Geralmente são utilizadas as portas 80 ou 8080.

### Hypertext Transfer Protocol Secute - HTTPS
É utilizado para conexões seguras na internet. Utiliza por padrão a porta 443, veio para resolver um problema crítico do HTTP, que quando ele é interceptado, pode ser facilmente analisado e informações sigilosas como nomes de usuários e senhas podem cair nas mãos erradas.

### File Transfer Protocol - FTP
Um protocolo criado para transferência de arquivos, utiliza a porta TCP 20 para a conexão de dados e a 21 para a conexão de controle.

### Trivial File Transfer Protocol - TFTP
Armazena arquivos funcionando como uma forma simples de backup e recuperação de arquivos.

# Camada de Transporte
- Protocolo TCP: Transmission Control Protocol
- Protocolo UDP: User Datagram Protocol

Na arquitetura TCP/IP, a camada de transporte apresenta dois protocolos princípais: TCP e UDP. AS principais funções de ambos são fazer o controle fim a fim do fluxo de informações, segmentar os dados vindos da camada de aplicaçãom e endereçar uma parta de serviço que esteja associada ao endereçamento lógico (endereço IP).

## Protocolo TCP - *Transmission Control Protocol*

O protocolo TCP é orientado à coneção, ou seja, é um protocolo que estabelece um circuito entre os dispositivos para que haja troca de informações entre duas aplicações e essa transmissão ocorra de forma ordenada.

## *Three-Way Handshake*
Para que uma conexão TCP seja estabelecida, é necessário um processo chamado Three-Way Handshake, em português, "aperto de mão em três vias", no qual o cliente envia uma solicitação de conexão por meio de uma mensagem de sincronismo (SYN). O servidor envia uma resposta do que entendeu à requisição (acknowledgment) com uma mensagem SYN+ACK e, por fim, o cliente responde com um ACK. Nesse momento está estabelecida uma conexão entre o cliente e o servidor.

## Cabeçalho TCP
Cabeçalho é um enunciado de mensagens transportadas de um dispositivo para o outro na rede de computadores e entre uma camada e outra dentro do mesmo dispositivo.

## Protocolo UDP - *User Datagram Protocol*
Usado para transporte rápido entre hosts TCP/IP, porém não forncece garantia de entrega.

# Camada de Rede
- Definição
- Protocolo IPv4
- Protocolo IPv6
- Protocolo ICMP - Internet Control Message Protocol

> O principal protocolo dessa camada é o IP, suas principais funções são: encaminhamento de pacotes, endereçamento, interconecção de redes, tratamento de erros, fragmentação de pacotesm controle de congestionamento e sequenciamento de pacotes. O endereçamento dos pacotes é uma função de conversão de endereços lógicos em endereceços físicos. A camada de rede também determina a rota que os pacotes seguirão para atingir seu destino, baseada em fatores como condição de trafego da rede e prioridades.

## Protocolo IPv4
Ele é o responsável pela comunicação entre os computadores pertencentes a redes TCP/IP lógicas diferentes. Provê um serviço sem conexão e não confiável entre equipamentos em uma estrutura de rede.A camada de rede usa o protocolo IP para atribuir um esquema de enderaçamento e a capacidade de rotear e tomar decisões sobre o caminho que os pacotes devem seguir para chegar a um destino.

## Endereçamento
Hoje, existem duas versões de endereçamento IP em uso nas redes: IPv4 e IPv6. O IPv4 é mais popylar ter uma quantidade muito grande de equipamentos que foram criados usando essa versão. Os 32 bits de um endereço IPv4 são divididos em 4 partes de 8 bits, ou seja, 4 octetos representados em decimal.

## Classless Interdomain Routing - CIDR
Criado para dar maior granularidade e flexibilidade às redes, sendo hoje largamente utilizado, ele não faz parte das classes A, B e C, uma vez que é praticamente impossível de se imaginar uma rede. Com as sub-redes, podemos moldar as nossas redes com tamanhos otimizados para um melhor aproveitamento dos escassos endereços IPs.

## Variable Lenght Subnet Mask - VLSM
O conceito de VLSM surgiu para otimizar ainda mais o uso do IPv4, pois mesmo com a divião das redes em sub-redes, seria possível ter um aproveitamento melhor, ele permite não utilizar máscaras de igual tamanho.

## Protocolo IPv6.
Surgiu devido ao esgotamento da disponibilidade de endereços IPv4.

## Protocolo ICMP - Internet Control Message Protocol
É um protocolo que foi criado para permitir o controle e relatar condições de erro ou de funcionamento da rede. O ICMP não corrige os erros que encontra, mas informa sobre eles e as condições da rede.
