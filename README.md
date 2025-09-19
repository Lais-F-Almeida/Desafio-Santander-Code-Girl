# Desafio-Santander-Code-Girl
Guia de estudo sobre a Amazon Web Services, abordando conceitos fundamentais, modelos de custo, principais serviços (EC2, EBS, S3) e arquitetura em nuvem para o desafio do bootcamp. 


# O que é AWS?

A **Amazon Web Services (AWS)** é uma plataforma de serviços de computação em nuvem que oferece infraestrutura de rede e armazenamento.  
Lançada em 2006, ela se tornou uma das principais provedoras de soluções na nuvem, com uma extensa rede global composta por **regiões** e **zonas de disponibilidade**.

## Regiões
São áreas geográficas isoladas que contêm duas ou mais zonas de disponibilidade.  
A escolha de uma região depende de fatores como latência, custo e conformidade (compliance) do cliente.

## Zonas de Disponibilidade (Availability Zones)
São data centers fisicamente separados, mas logicamente interligados, que garantem alta disponibilidade e resiliência dos serviços.

---

# Modelo de Custo e Serviços

A AWS opera com um modelo de pagamento por uso, conhecido como **OPEX (Despesa Operacional)**, onde você paga apenas pelos recursos que consome.  
Isso contrasta com o modelo **CAPEX (Despesa de Capital)**, que exige um grande investimento inicial em infraestrutura física.

A AWS oferece uma vasta gama de serviços, divididos em três modelos principais:

### IaaS (Infraestrutura como Serviço)
Fornece a infraestrutura de rede, como servidores e armazenamento, mas a responsabilidade de gerenciar sistemas operacionais e aplicativos é do usuário.

### PaaS (Plataforma como Serviço)
Fornece uma plataforma completa para desenvolvimento e execução de aplicativos, simplificando a gestão de servidores e bancos de dados.

### SaaS (Software como Serviço)
Entrega o software pronto para uso, gerenciado e mantido pelo provedor.

---

# Principais Serviços da AWS

## Amazon EC2 (Elastic Compute Cloud)
O **EC2** é o serviço de IaaS da AWS que permite criar e gerenciar máquinas virtuais (servidores) na nuvem.  
Você pode personalizar a CPU, a memória e o armazenamento para atender às necessidades da sua aplicação.  
Com o EC2, você tem a responsabilidade de gerenciar o sistema operacional, os aplicativos e as configurações de rede.

### Otimização de Custos com EC2
Para otimizar custos e recursos, a AWS oferece diferentes modelos de preços para instâncias EC2:

- **Sob Demanda**: pague por hora de uso, ideal para cargas de trabalho de curto prazo e imprevisíveis.  
- **Reservadas**: pague antecipadamente por um contrato de um ano ou mais, garantindo descontos para cargas de trabalho estáveis.  
- **Spot**: aproveite a capacidade não utilizada da AWS com descontos de até 90%, mas com o risco de a instância ser encerrada com um aviso de dois minutos.  

### Escalabilidade
Também é possível escalar recursos para cima (aumentar) ou para baixo (reduzir) para maior eficiência operacional e econômica:

- **Escalabilidade Vertical**: aumenta ou diminui o poder computacional de uma única instância.  
- **Escalabilidade Horizontal**: adiciona ou remove instâncias do mesmo tipo para lidar com picos de tráfego.  

---

## Amazon EBS (Elastic Block Store)
O **EBS** é um serviço de armazenamento em bloco de alta confiabilidade que funciona como um disco rígido virtual para instâncias EC2.  
Ele pode ser anexado e desanexado facilmente, e a AWS garante sua durabilidade com uma taxa de 99,999%.

---

## Amazon S3 (Simple Storage Service)
O **S3** é um serviço de armazenamento de objetos em nuvem, ideal para armazenar grandes volumes de dados, como imagens, vídeos e backups.  
Ele possui diferentes classes de armazenamento, permitindo que você otimize os custos de acordo com a frequência de acesso aos dados.

- **S3 Standard**: para dados acessados com frequência.  
- **S3 Glacier**: para arquivamento de longo prazo com acesso infrequente, oferecendo preços mais baixos.  

---

# Gerenciamento de Instâncias e Backup

## AMI (Amazon Machine Image)
Permite criar imagens base de instâncias EC2, o que facilita a replicação de ambientes e garante a consistência das configurações.

## Instantâneos (Snapshots) do EBS
São cópias pontuais de volumes EBS, usadas para backup e recuperação de dados.  
Eles são armazenados no Amazon S3, garantindo um local de armazenamento diferente do volume original para maior segurança.

---

# Conclusão
A AWS oferece uma infraestrutura **global, escalável e segura**, com serviços flexíveis de computação e armazenamento.  
Sua abordagem focada em otimização de custos e facilidade de replicação de ambientes a torna uma solução ideal para empresas de todos os tamanhos.

---

# Diagrama de Arquitetura AWS

O diagrama representa a arquitetura de um sistema na AWS, mostrando como os serviços interagem para processar e armazenar dados.

![Diagrama AWS](images/aws-diagrama.png)

## Fluxo
O usuário envia arquivos para a instância **Amazon EC2**, que atua como o servidor principal, processando as informações e gerenciando as operações.

## Armazenamento de Dados
O EC2 se conecta a dois serviços de armazenamento:

- **Amazon EBS (Elastic Block Store)**: fornece volumes de armazenamento em bloco para o EC2, funcionando como um disco rígido virtual.  
  O diagrama indica dois volumes: um volume principal (**C-EBS**) e um volume adicional ou de backup (**D-EBS**).  

- **Amazon RDS (Relational Database Service)**: serviço de banco de dados relacional gerenciado.  
  Ele é usado para armazenar dados estruturados, enquanto o EC2 processa as informações e se comunica com o banco de dados.  

## Caminhos de Comunicação
O diagrama ilustra as conexões:

- O fluxo principal vai do usuário para o **EC2**.  
- O **EC2** se comunica com o **EBS** e o **RDS** para processar, ler e salvar dados.  
- O **EBS** e o **RDS** não se comunicam diretamente com o usuário; eles servem como back-end para a instância EC2.
