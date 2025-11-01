# Estudo Cloud AWS

Este repositório consiste em anotações de conceitos e projetos arquiteturais relacionados ao estudo da cloud da AWS.

## 🔧 Infraestrutura global da AWS
A AWS possui uma extensa rede global de data centers, chamados de Regions e Availability Zone.
- Regions: São áreas geográficas contendo várias Availability Zones.
- Availability Zones: São data centers independentes fisicamente, mas conectados logicamente, para garantir alta disponibilidade.

## 💼 Modelo de negócio da AWS
- **Iaas:** é tudo aquilo que vou migrar, que vou construir do zero, como exemplo, uma instâncias de uma máquina.
- **Paas:** é tudo aquilo que vou pegar uma solução e implantar, por exemplo o SQLServer, pois ele já tem a infraestrutura dele e as configurações, ou seja o paas é uma plataforma que fornece serviços
- **SaaS:** é o software como serviço, como exemplo, email, CRM

## ☁️ Serviços

- **EC2:** Elastic Compute Cloud, são as máquinas virtuais na AWS, podendo ser com sistema operacional Windows ou Linux. Uma EC2 é composta por: CPU, memória, disco, rede e sistema operacional. No modelo Cloud, uma EC2 é do tipo IAAS, ou seja, quando criamos um EC2 estamos utilizando o tipo infraestrutura como serviço.

- **EBS (Elastic Block Store):** Nada mais é do que uma storage altamente confiável que pode ser anexado em qualquer instância EC2. Toda instância possui um volume de armazenamento. Agora com o EBS conseguimos ter a capacidade de expansão de forma rápida, com apenas alguns clicks.


## 🧠Entendendo em um diagrama arquitetural
```
                     ┌──────────────────────────┐
                     │        Cliente           │   
                     └────────────┬─────────────┘
                                  │  HTTPS
                                  ▼
                     ┌──────────────────────────┐
                     │          EC2             │
                     │  Instância de Servidor   │  
                     └────────────┬─────────────┘
                                  │
                            Armazenamento
                                  │
                                  ▼
                     ┌──────────────────────────┐
                     │           EBS            │
                     │   Persistência de disco  │
                     └──────────────────────────┘

```
| **Componente**                      | **Função**             | **Descrição Técnica**                                                                                                                                                               |
| ----------------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AWS EC2 (Elastic Compute Cloud)** | Computação             | É uma máquina virtual (instância) usada para rodar aplicações, bancos de dados, APIs, etc. Funciona como o “servidor” do sistema.                                                   |
| **AWS EBS (Elastic Block Store)**   | Armazenamento em bloco | É o disco virtual anexado à instância EC2. Ele armazena dados de forma persistente (banco de dados, arquivos de sistema, logs, etc.), mesmo que a EC2 seja reiniciada ou desligada. |

