# Arquitetura de um E-commerce na Magalu-Cloud
Implantação da infraestrutura de um novo e-commerce para a MoveTech, utilizando exclusivamente os serviços da Magalu Cloud.

# Fases do Projeto

O desenvolvimento deste projeto está organizado nas seguintes fases:

##  Fase 1 — Diagrama da Arquitetura

Criação do diagrama da arquitetura utilizando **Mermaid** para representar visualmente a comunicação entre os principais componentes da infraestrutura:

- Usuário
- Firewall
- Máquina Virtual (VM)
- Banco de Dados
- Object Storage
- CDN

O diagrama abaixo apresenta a arquitetura proposta para o e-commerce na Magalu Cloud.

![Arquitetura do E-commerce](./diagrams/Magalu-Cloud-diagrama-e-commerce.png)
---

##  Fase 2 — Fundações de Rede (VPC e Sub-redes)

Configuração da infraestrutura de rede, incluindo:

- Criação da **Virtual Private Cloud (VPC)**;
- Definição de uma **Sub-rede Pública**;
- Definição de uma **Sub-rede Privada**.

---

##  Fase 3 — Segurança e Acesso Externo

Implementação das configurações de segurança da infraestrutura:

- Associação de um **IP Público**;
- Criação e configuração das regras do **Firewall**.

---

##  Fase 4 — Processamento

Provisionamento da camada de computação:

- Criação da **Instância de Compute (VM)**;
- Implantação da VM na **sub-rede apropriada**.

---

##  Fase 5 — Banco de Dados

Provisionamento do serviço de banco de dados gerenciado:

- Criação de uma instância **PostgreSQL (DBaaS)**.

---

##  Fase 6 — Armazenamento e Performance

Configuração dos serviços de armazenamento e entrega de conteúdo:

- Criação de um **Bucket** no **Object Storage**;
- Configuração da **CDN** para otimização da distribuição de conteúdo.