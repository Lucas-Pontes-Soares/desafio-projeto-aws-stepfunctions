# 🚀 Desafio AWS: Anotações

## 📦 Amazon ECS e EKS (Serviços de Contêineres Gerenciados)

### 🧩 ECS (Amazon Elastic Container Service)
* **O que é:** Um serviço gerenciado de orquestração de contêineres proprietário da AWS que permite executar, interromper e gerenciar facilmente contêineres em um cluster.
* **Como funciona:** Cada componente (microsserviço) do aplicativo é empacotado em um contêiner. Nós definimos a tarefa para cada contêiner e o ECS mantém a disponibilidade desejada para cada um deles.
* **Vantagens:** * *Simples Gerenciamento:* Automatiza completamente o gerenciamento de clusters.
  * *Escalabilidade:* Escala de forma automática com base na demanda real da aplicação.
  * *Fácil Integração:* Integração nativa com ecossistema AWS (IAM, VPC, CloudWatch, etc.).
  * *ECR (Elastic Container Registry):* Funciona como o repositório seguro das imagens Docker e cuida do versionamento.

### ☸️ EKS (Amazon Elastic Kubernetes Service)
* **O que é:** Um serviço que facilita a execução do Kubernetes na AWS de forma segura, confiável e altamente escalável.
* **Indicação:** Ideal para gerenciar contêineres usando Kubernetes, que é uma das plataformas de orquestração mais populares do mercado.

![Diagrama do ECS](./imagens/ecs.png)
![Diagrama do EKS](./imagens/eks.png)

### ⚖️ ECS vs. EKS: Qual escolher?
* **ECS:** Serviço proprietário da AWS. Utiliza a tecnologia Fargate (Serverless) para rodar contêineres sem gerenciar servidores. É a escolha ideal para organizações que estão começando com contêineres pela sua simplicidade.
* **EKS:** Utiliza a engine do Kubernetes (desenvolvido pelo Google). Voltado para casos de uso corporativos, migrações complexas e ecossistemas híbridos.

---

## ✉️ Amazon SNS e SQS (Mensageria e Desacoplamento)

### 📢 SNS (Simple Notification Service)
* **O que é:** Um serviço de mensagens assíncronas Pub/Sub (Editor/Assinante), altamente disponível e seguro para comunicação entre aplicativos distribuídos e microsserviços.
* **Modelo de Tópicos:** Os *Publishers* enviam mensagens para um Tópico, e todos os *Subscribers* (Filas SQS, Lambdas, HTTP, e-mails, SMS ou Push) recebem uma cópia. Os tópicos podem ser configurados como Padrão ou FIFO (First-In, First-Out).

### 📥 SQS (Simple Queue Service)
* **O que é:** Um sistema de entrega e armazenamento de mensagens em filas, utilizado para desacoplar componentes de um aplicativo, permitindo que interajam de forma assíncrona e independente.
* **Como funciona:** O produtor envia a mensagem para a fila. Quando um consumidor puxa a mensagem, ela fica *invisível* para outros consumidores por um tempo limite (Visibility Timeout), garantindo um processamento consistente e sem duplicidade manual. Suporta filas Padrão e FIFO.

![Diferença entre Filas FIFO e Padrão](./imagens/fifo-standard.png)

### 🔄 SQS vs. SNS: Direto ao ponto
* **SNS (Comunicação com Clientes/Fan-out):** Funciona como um sistema de transmissão de rádio. Ideal para alertar rapidamente múltiplos usuários ou disparar várias ações paralelas a partir de um único evento.
* **SQS (Comunicação entre Sistemas):** Funciona como uma fila de banco. Ideal para integração entre sistemas e processamento de cargas de trabalho de forma ordenada, protegendo o microsserviço de destino contra sobrecharges.

---

## 🔀 Dica de Arquiteto: Posso rodar RabbitMQ no SQS?

**Não!** O SQS não é um servidor onde você instala coisas; ele é um serviço de mensageria proprietário e fechado da AWS. Eles possuem estruturas internas totalmente diferentes. 

Se você já usa **RabbitMQ** em um ambiente local ou em outro cloud e quer trazê-lo para a AWS, você tem duas opções estratégicas:

### 📍 Opção A: Usar o Amazon MQ (A Solução Pronta)
A AWS criou o **Amazon MQ** exatamente para evitar que empresas precisem reescrever código. 
* Ele é um serviço gerenciado onde você escolhe o motor **RabbitMQ** (ou ActiveMQ).
* A AWS cuida do sistema operacional, das atualizações e da escalabilidade do servidor.
* **Vantagem:** Você muda quase zero linhas de código na sua aplicação. Basta trocar a URL de conexão do seu RabbitMQ antigo para a nova URL do Amazon MQ.

### 📍 Opção B: Migrar e Reescrever para SQS + SNS (Arquitetura Moderna)
Se o objetivo for transformar o sistema em **100% Serverless** (onde você paga estritamente por mensagem trafegada e elimina custos fixos de servidores ligados), você deve adaptar a arquitetura:
* Onde você utilizava uma **Exchange** no RabbitMQ, você usará um **Tópico SNS**.
* Onde você utilizava as **Filas (Queues)** no RabbitMQ, você usará **Filas SQS** assinadas/conectadas a esse SNS.

---

## 🗺️ AWS Step Functions (Orquestração Visual)

* **O que é:** Um orquestrador de serviços *Low-Code* baseado em máquinas de estados. 
* **Para que serve:** Fornece um construtor visual intuitivo para criar, coordenar e sequenciar fluxos de trabalho que envolvem múltiplos microsserviços e funções AWS (como Lambdas), controlando erros, tentativas automáticas e fluxos condicionais de forma centralizada.

![Interface do AWS Step Functions](./imagens/stepfunctions.png)