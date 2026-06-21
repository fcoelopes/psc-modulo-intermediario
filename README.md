# Atividade final - Módulo intermediário PSC Capacita irede

> Atividade prática realizada para demonstrar o aprendizado dos conceitos abordados durante as aulas do módulo intermediário do curso de Provimento de Serviços Computacionais do Capacita Brasil (iRede)

<p>
  <strong>Autor:</strong> Francisco Edson Lopes da Silva<br>
  <strong>Curso:</strong> Capacita iRede - PSC<br>
  <strong>Data:</strong> Junho de 2026
</p>

## Contexto da atividade

Você foi contratado para criar manualmente um ambiente de testes na plataforma Amazon Web Services (AWS).

O objetivo é compreender, na prática, como os principais recursos de rede e computação se conectam para permitir o acesso a uma aplicação na internet.

Utilizando apenas o console web da AWS (frontend), você deverá criar os seguintes recursos:

* Uma VPC com CIDR `10.0.0.0/16`;
* Uma sub-rede pública com CIDR `10.0.1.0/24`;
* Um Internet Gateway conectado à VPC;
* Uma tabela de rotas permitindo acesso à internet;
* Um Security Group permitindo acesso SSH (porta `22`) apenas do seu IP;
* Uma instância EC2 (t2.micro) com Amazon Linux 2;

Ao final, você deverá conseguir acessar a instância via SSH.

---

## Estrutura do repositório

```text
atividade-intermediario/
├── README.md
└── evidencias/
    ├── 00-arquitetura-projeto.png
    ├── 01-vpc.png
    ├── 02-sub-rede.png
    ├── 03-internet-gateway_01.png
    ├── 03-internet-gateway_02.png
    ├── 04-tabela-de-rotas.png
    ├── 05-security-group_01.png
    ├── 05-security-group_02.png
    ├── 06-instancia-ec2_01.png
    ├── 06-instancia-ec2_02.png
    ├── 06-sumario-ec2.png
    ├── 07-key-pair.png
    └── 08-ec2.png
```

---

## Arquitetura criada

A arquitetura abaixo representa a conexão entre os recursos que serão criados: VPC, sub-rede pública, Internet Gateway, tabela de rotas, Security Group e instância EC2.

<p align="center">
  <img src="./evidencias/00-arquitetura-projeto.png"
       alt="Arquitetura da infraestrutura AWS"
       width="700">
</p>

<p align="center">
  <em>Figura 1 — Arquitetura do projeto.</em>
</p>

Para facilitar a gestão dos recursos criados para a realização desta atividade serão utilizadas as seguintes tags:


| Chave       | Valor                            |
| ----------- | -------------------------------- |
| Project     | `capacita-irede`                 |
| ManagedBy   | `AWS-console`                    |
| Environment | `dev`                            |
| Lifecycle   | `temporary`                      |
| CreatedBy   | `fcoelopes`                      |
| ExpiresOn   | `2026-06-21`                     |

**Tabela 1 — Tags aplicadas aos recursos.**

---

## 1. Criação da VPC

Uma VPC (Virtual Private Cloud) é uma parte isolada da Nuvem AWS preenchida por objetos da AWS, como instâncias do Amazon EC2. Foi criada uma VPC para fornecer uma rede virtual isolada na AWS.

### Configuração


| Propriedade | Valor                            |
| ----------- | -------------------------------- |
| Nome        | `vpc-lab`                        |
| CIDR IPv4   | `10.0.0.0/16`                    |

**Tabela 2 — Configuração da VPC.**

A VPC representa o ambiente de rede principal do laboratório. Ela define a faixa de endereços IP privados que poderá ser usada pelos recursos criados dentro da AWS.

<p align="center">
  <img src="./evidencias/01-vpc.png"
       alt="Configurações da VPC"
       width="700">
</p>

<p align="center">
  <em>Figura 2 — VPC.</em>
</p>

O Amazon Virtual Private Cloud oferece controle total sobre seu ambiente de redes virtual, incluindo posicionamento de recursos, conectividade e segurança. Comece a usar configurando sua VPC no console de serviço AWS. Em seguida, adicione recursos a ela, como instâncias do Amazon Elastic Compute Cloud (EC2) e Amazon Relational Database Service (RDS). Por fim, defina como suas VPCs se comunicam entre si, entre contas, zonas de disponibilidade (AZs) ou Regiões da AWS.

**Evidência:** VPC criada no Console da AWS com o bloco CIDR configurado.

---

## 2. Criação da sub-rede pública

Para adicionar uma nova sub-rede ao seu VPC, você deve especificar um bloco CIDR IPv4 para a sub-rede do intervalo do seu VPC. Você pode especificar a Zona de disponibilidade na qual deseja que a sub-rede resida. Você pode ter várias sub-redes na mesma Zona de disponibilidade.

### Configuração

| Propriedade                         | Valor                                    |
| ----------------------------------- | ---------------------------------------- |
| Nome                                | `subnet-publica-lab`                     |
| VPC associada                       | `vpc-lab`                                |
| Zona de dsiponibilidade             | `us-east-1a`                             |
| CIDR IPv4                           | `10.0.1.0/24`                            |
| Atribuição automática de IP público | Ativada                                  |

**Tabela 3 — Configuração da sub-rede.**

A sub-rede utiliza uma parte da faixa de IPs disponível na VPC. A atribuição automática de IP público foi habilitada para permitir que a instância EC2 receba um endereço IP público ao ser criada.

<p align="center">
  <img src="./evidencias/02-sub-rede.png"
       alt="Sub-rede criada"
       width="700">
</p>

<p align="center">
  <em>Figura 3 — Sub-rede.</em>
</p>

**Evidência:** Foi criada uma sub-rede dentro da VPC para organizar os recursos de rede e hospedar a instância EC2.

---

## 3. Criação e associação do Internet Gateway

Um gateway da Internet é um roteador virtual que conecta uma VPC à Internet.

O Internet Gateway permite a comunicação entre os recursos da VPC e a internet.

<p align="center">
  <img src="./evidencias/03-internet-gateway_01.png"
       alt="Configuração de um Internet Gateway"
       width="700">
</p>

<p align="center">
  <em>Figura 4 — Internet Gateway.</em>
</p>

Sem esse recurso, a instância EC2 não conseguiria receber conexões externas nem acessar serviços externos.

<p align="center">
  <img src="./evidencias/03-internet-gateway_02.png"
       alt="Associação do Internet Gateway à VPC."
       width="700">
</p>

<p align="center">
  <em>Figura 5 — Associação do Internet Gateway à VPC.</em>
</p>

**Evidência:** Internet Gateway criado e associado à VPC.

---

## 4. Configuração da tabela de rotas

Foi criada ou configurada uma tabela de rotas associada à sub-rede pública.

### Rota configurada

| Destino     | Destino da rota  |
| ----------- | ---------------- |
| `0.0.0.0/0` | Internet Gateway |

**Tabela 4 — Configuração da tabela de rotas.**

A rota `0.0.0.0/0` representa qualquer destino IPv4. Ao direcionar essa rota para o Internet Gateway, a sub-rede passa a ter caminho de saída e entrada para a internet.

<p align="center">
  <img src="./evidencias/04-tabela-de-rotas.png"
       alt="Tabela de rotas configurada"
       width="700">
</p>

<p align="center">
  <em>Figura 6 — Tabela de rotas.</em>
</p>

**Evidência:** Tabela de rotas com acesso à internet e associação à sub-rede pública.

---

## 5. Criação do Security Group

Um grupo de segurança atua como um firewall virtual para sua instância para controlar o tráfego de entrada e saída. Foi criado um Security Group para controlar o tráfego permitido para a instância EC2.

### Regra de entrada configurada

| Tipo | Protocolo | Porta | Origem         |
| ---- | --------- | ----: | -------------- |
| SSH  | TCP       |    22 | Meu IP público |

**Tabela 5 — Configuração da tabela de rotas.**

O Security Group funciona como um firewall virtual da instância.

<p align="center">
  <img src="./evidencias/05-security-group_01.png"
       alt="Configuração do Security Group"
       width="700">
</p>

<p align="center">
  <em>Figura 7 — Grupo de segurança.</em>
</p>

A porta `22` foi liberada exclusivamente para o meu endereço IP público, reduzindo a exposição da instância à internet.

<p align="center">
  <img src="./evidencias/05-security-group_02.png"
       alt="Security Group"
       width="700">
</p>

<p align="center">
  <em>Figura 8 — Grupo de segurança criado.</em>
</p>

**Evidência:** Regra de entrada SSH pela porta 22 limitada ao endereço IP autorizado.

---

## 6. Criação da instância EC2

O Amazon EC2 permite criar máquinas virtuais, ou instâncias, que são executadas na Nuvem AWS. Foi criada uma instância EC2 dentro da sub-rede pública com as seguintes características:

### Configuração utilizada

| Propriedade         | Valor                                                |
| ------------------- | ---------------------------------------------------- |
| Nome                | ec2-lab                                              |
| Imagem de aplicação | AMI do Amazon Linux 2023 kernel-6.1                  |
| Tipo de instância   | `t3.micro`                                           |
| Par de chaves       | `aws-irede-lab`                                      |
| VPC                 | `vpc-lab`                                            |
| Sub-rede            | `subnet-publica-lab`                                 |
| Security Group      | `ssh-lab-sg`                                         |
**Tabela 6 — Configuração da instância EC2.**

Após a configuração dos parâmetros mínimos necessários é possível visualizar um resumo do que será efetivamente criado.

<p align="center">
  <img src="./evidencias/06-sumario-ec2.png"
       alt="Resumo das configurações da instância"
       width="500">
</p>

<p align="center">
  <em>Figura 9 — Sumário da instância que será criada.</em>
</p>

A instância EC2 representa um servidor virtual executado na infraestrutura da AWS. Ela foi criada na sub-rede pública para receber um endereço IP público e permitir o acesso remoto por SSH.

<p align="center">
  <img src="./evidencias/06-instancia-ec2_02.png"
       alt="Instâncias"
       width="700">
</p>

<p align="center">
  <em>Figura 10 — Status da instância criada.</em>
</p>

**Evidência:** Instância EC2 em estado `Executando`.

---

## 7. Validação do acesso SSH

Após a criação da instância, foi realizado o acesso remoto via SSH utilizando a chave privada `.pem` associada à instância. Para isso foi necessário realizar as seguintes etapas no PowerShell:

- 1 Mover a chave `.pem` que foi gerada durante a criação da instância e que foi baixada na pasta `Downloads` para a pasta `.\ssh`:

```PowerShell
# acessar a pasta de Downloads
cd .\Downloads\

# Mover a chave .pem para a pasta \ssh
Move-Item ".\aws-irede-lab.pem" "$HOME\.ssh\aws-lab-int.pem"

# Acessar a pasta \ssh
cd "$HOME\.ssh"

# Exibir o conteúdo da pasta
ls

```
O comando ls serve para listar arquivos e pastas de um diretório.

<p align="center">
  <img src="./evidencias/07-key-pair.png"
       alt="Chave .pem na pasta \ssh"
       width="700">
</p>

<p align="center">
  <em>Figura 11 — Chaves na pasta \ssh.</em>
</p>

- 2 Restringir as permissões da chave `.pem`

```PowerShell
# Remove as permissões herdadas da pasta .ssh.
icacls "$HOME\.ssh\aws-lab-int.pem" /inheritance:r

# Remove permissões explícitas dos grupos BUILTIN\Users, NT AUTHORITY\Authenticated Users e Everyone
# impedir que outros usuários da máquina leiam ou manipulem a chave privada.
icacls "$HOME\.ssh\aws-lab-int.pem" /remove "BUILTIN\Users" "NT AUTHORITY\Authenticated Users" "Everyone"

# Obtém o usuário atual
$usuario = whoami

# Concede ao usuário atual a permissão explícita de leitura
icacls ".\aws-lab-int.pem" /grant:r "${usuario}:(R)"

#
icacls ".\aws-lab-int.pem"

```

Esta etapa é necessária para restringir as permissões da chave privada .pem e para remover acessos herdados e permissões de grupos genéricos. Em seguida, foi concedida permissão explícita de leitura apenas ao usuário responsável pelo acesso SSH.

<p align="center">
  <img src="./evidencias/07-key-pair-permissao.png"
       alt="Permisões alteradas para a chave .pem do projeto"
       width="700">
</p>

<p align="center">
  <em>Figura 12 — Permissão da chave .pem do projeto.</em>
</p>

- 3 Conectar a uma instância usando o cliente SSH

O Amazon EC2 Instance Connect fornece uma maneira simples e segura de se conectar às suas instâncias usando o Secure Shell (SSH).

```PowerShell
# Acessar a instância via SSH
ssh -i "aws-lab-int.pem" ec2-user@98.92.185.9

```

A exibição do prompt remoto confirma que a conexão SSH com a instância EC2 foi estabelecida com sucesso.

<p align="center">
  <img src="./evidencias/08-ec2.png"
       alt="Acessando a instância usando o cliente SSH"
       width="700">
</p>

<p align="center">
  <em>Figura 13 — Instância conectada via SSH no PowerShell.</em>
</p>

**Evidência:** Conexão SSH realizada com sucesso na instância Amazon Linux 2.

---

## Conclusão

A atividade permitiu compreender, na prática, como os principais recursos de rede e computação da AWS se conectam para disponibilizar uma instância virtual acessível pela internet.

A VPC foi utilizada para criar uma rede virtual isolada. A sub-rede pública organizou os endereços IP disponíveis para os recursos. O Internet Gateway e a tabela de rotas permitiram o tráfego de rede entre a VPC e a internet. O Security Group controlou o acesso à instância, permitindo conexões SSH apenas a partir de um IP autorizado. Por fim, a instância EC2 foi criada e acessada com sucesso por SSH.

---

<p align="center">
  Desenvolvido por <strong>Francisco Edson Lopes da Silva</strong> para a atividade prática do Capacita iRede.
</p>
