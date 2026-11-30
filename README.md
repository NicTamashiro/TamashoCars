<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
    <img src="logo-light.svg" alt="TamashoCars" width="400">
  </picture>
</p>

Projeto de estudo e portfólio: uma implementação Salesforce para uma concessionária fictícia que vende carros **novos e seminovos** e aceita o **usado do cliente na troca**.

O projeto simula um trabalho real de consultoria: começa pelos problemas do cliente, transforma esses problemas em histórias de usuário e entrega soluções declarativas e programáticas.

---

## 📋 Sumário

- [Contexto do cliente](#-contexto-do-cliente)
- [Histórias de usuário](#-histórias-de-usuário)
- [Modelo de dados](#-modelo-de-dados)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias](#-tecnologias)
- [Como rodar o projeto](#-como-rodar-o-projeto)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Boas práticas adotadas](#-boas-práticas-adotadas)
- [Autor](#-autor)

---

## 🏢 Contexto do cliente

A **TamashoCars** é uma concessionária multimarcas com estes problemas:

| # | Problema | Impacto |
|---|----------|---------|
| 1 | Dois vendedores vendem o mesmo carro | Retrabalho e cliente insatisfeito |
| 2 | Ninguém controla os descontos concedidos | Margem corroída |
| 3 | Usado avaliado sem referência de mercado | Prejuízo na troca |
| 4 | Ninguém sabe quais carros estão parados no pátio | Capital parado e depreciação |

---

## 👥 Histórias de usuário

- [ ] **US01** — Como **vendedor**, quero ver o estoque disponível com filtros para apresentar opções ao cliente.
- [ ] **US02** — Como **vendedor**, quero que o veículo seja reservado automaticamente ao enviar uma proposta.
- [ ] **US03** — Como **gerente**, quero aprovar descontos acima de 5%.
- [ ] **US04** — Como **avaliador**, quero registrar o usado do cliente com o valor FIPE de referência.
- [ ] **US05** — Como **diretor**, quero um dashboard de vendas e de estoque parado.
- [ ] **US06** — Como **vendedor**, quero simular o financiamento dentro da oportunidade.

---

## 🗂 Modelo de dados

```
Account / Contact (cliente)
        │
   Opportunity ───lookup───► Veiculo__c ───master-detail───► Modelo__c
        │
        └──► Avaliacao_Usado__c (carro do cliente na troca)

Test_Drive__c ──► Lead / Contact + Veiculo__c
```

| Objeto | Descrição | Principais campos |
|--------|-----------|-------------------|
| `Modelo__c` | Catálogo de modelos | Marca, Versão, Ano, Preço de Tabela, Categoria |
| `Veiculo__c` | Unidade física no estoque | Chassi, Cor, Km, Condição, Status, Data de Entrada, Dias em Estoque |
| `Avaliacao_Usado__c` | Avaliação do carro na troca | Marca, Modelo, Ano, Valor FIPE, Valor Oferecido |
| `Test_Drive__c` | Agendamento de test drive | Cliente, Veículo, Data |
| `Opportunity` *(estendido)* | Negociação | Veículo, Desconto %, Entrada, Parcelas, Taxa de Juros |

**Ciclo de status do veículo:**

```
Disponível ──(proposta enviada)──► Reservado ──(venda ganha)──► Vendido
     ▲                                  │
     └────────(venda perdida)───────────┘
```

---

## ⚙️ Funcionalidades

### Declarativo
- **Validation Rules**: impede vincular à oportunidade um veículo já vendido
- **Record-Triggered Flow**: atualiza o status do veículo conforme o estágio da oportunidade
- **Approval Process**: descontos acima de 5% vão para aprovação do gerente
- **Reports e Dashboards**: vendas por vendedor e estoque parado há mais de 90 dias

### Apex
- **Trigger + Handler** para a reserva de veículos (bulkificado)
- **Batch + Schedulable** que libera reservas sem movimentação há mais de 7 dias
- **Classes de teste** cobrindo o caminho feliz, carga em massa (200 registros) e cenários de erro

### Lightning Web Components
- **Busca de estoque** com filtros de marca, categoria e faixa de preço
- **Simulador de financiamento** com cálculo pela Tabela Price

### Integração
- **Consulta à Tabela FIPE** via callout REST, com Named Credential e mock nos testes

---

## 🛠 Tecnologias

- Salesforce Platform (Sales Cloud)
- Apex / SOQL
- Lightning Web Components (LWC)
- Flow Builder
- Salesforce CLI (`sf`)
- VS Code + Salesforce Extension Pack
- Git / GitHub

---

## 🚀 Como rodar o projeto

### Pré-requisitos
- [Node.js](https://nodejs.org/) (LTS)
- [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli): `npm install -g @salesforce/cli`
- [VS Code](https://code.visualstudio.com/) com o **Salesforce Extension Pack**
- Java JDK 17 ou superior
- Um org **Developer Edition** ([cadastro gratuito](https://developer.salesforce.com/signup))

### Passo a passo

```bash
# 1. Clonar o repositório
git clone https://github.com/SEU-USUARIO/autoprime.git
cd autoprime

# 2. Autenticar no org
sf org login web --alias autoprime --set-default

# 3. Fazer o deploy dos metadados
sf project deploy start --source-dir force-app

# 4. Atribuir o permission set
sf org assign permset --name AutoPrime_Admin

# 5. Rodar os testes
sf apex run test --test-level RunLocalTests --result-format human --code-coverage
```

Depois, abra o org (`sf org open`) e acesse o app **AutoPrime** no App Launcher.

---

## 📁 Estrutura do repositório

```
autoprime/
├── force-app/main/default/
│   ├── applications/       # App Lightning AutoPrime
│   ├── classes/            # Apex (handlers, services, batch, testes)
│   ├── flows/              # Record-triggered flows
│   ├── lwc/                # Componentes LWC
│   ├── objects/            # Objetos e campos customizados
│   ├── permissionsets/     # Permission sets
│   └── triggers/           # Triggers
├── data/                   # CSVs de dados de exemplo
├── docs/                   # Diagramas e decisões técnicas
└── README.md
```


