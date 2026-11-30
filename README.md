# 🏭 Supervisório de Manutenção Industrial

> Visibilidade em tempo real das Ordens de Serviço, do chão de fábrica ao painel de controle.

![Status](https://img.shields.io/badge/status-finalizado-brightgreen)
![Projeto](https://img.shields.io/badge/projeto-propriet%C3%A1rio-red)
![Google Forms](https://img.shields.io/badge/Google%20Forms-7248B9?logo=googleforms&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Apps Script](https://img.shields.io/badge/Apps%20Script-4285F4?logo=google&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## 📌 Visão geral

Em muitas fábricas, o acompanhamento da manutenção é feito de forma dispersa: pedidos informais, planilhas soltas e pouca visibilidade sobre o que está parado, o que está sendo atendido e o que já foi resolvido.

Este projeto resolve esse problema com um **supervisório de manutenção** que permite **abrir, acompanhar e finalizar Ordens de Serviço (OS) em tempo real**, mostrando de forma clara o status de cada ordem, o tempo decorrido e o panorama geral da manutenção.

> 🔒 **Projeto proprietário.** Este repositório é apenas uma vitrine de portfólio. Veja a seção [Acesso e uso](#-acesso-e-uso).

---

## 🎬 Demonstração

### 1. Nova OS chegando (Pendente)
![Nova OS aparecendo como pendente](./assets/abertReq.gif)

*Uma nova OS entra como **PENDENTE** (vermelho), o cronômetro começa a correr e o contador de pendentes aumenta.*

### 2. OS em atendimento (Atuando)
![OS passando para atuando](./assets/check-in.gif)

*Com o mantenedor atribuído, a OS passa para **ATUANDO** (amarelo) e contadores e percentuais se atualizam.*

### 3. OS concluída
![OS concluída](./assets/check-out.gif)

*Ao ser concluída, a OS sai da tabela ativa, o contador de **Concluídos** aumenta e o número da requisição entra na lista de concluídas.*

### 4. Relatório de OS
![Relatório de OS](./assets/relatorio.gif)

*Relatório de OS com informações completas para controle de processos.*

---

## 🧪 Teste o sistema

Esta é uma **versão de demonstração**, com dados fictícios. Você pode abrir uma OS e acompanhar o fluxo completo:

| Etapa | Link |
|---|---|
| 1. Abrir uma OS | [Formulário de abertura](https://docs.google.com/forms/d/e/1FAIpQLSeGaQM_aZdR2eS3zGVa6tUKa9NrGzQL1-rc1qfmWzY7BR8yiw/viewform?usp=header) |
| 2. Assumir o atendimento | [Formulário de Check-in](https://docs.google.com/forms/d/e/1FAIpQLSevflcH7lEJOwYY-SewAbFZN51xrwiBPbJEVRavFlO4wG_MYQ/viewform?usp=header) |
| 3. Finalizar a OS | [Formulário de Check-out](https://docs.google.com/forms/d/e/1FAIpQLSfzfpVtRlLoygjNn9W69xK9CaNZSmYus2vAPUt-E3AuBYI02Q/viewform?usp=header) |
| Acompanhar tudo | [Painel (somente leitura)](https://docs.google.com/spreadsheets/d/1dXLN3grWKeStdwWQfBYL_hHtlB_8AJS1MB_oO4I5byU/edit?usp=sharing) |

> ⚠️ Os dados enviados são de teste e podem ser apagados a qualquer momento. Não informe dados pessoais ou reais.

---

## ✨ Funcionalidades

- 📊 **Painel de controle** com contadores de OS **Pendente**, **Atuando**, **Concluído** e **Total**, cada um com percentual e barra colorida
- 🎨 **Cores por status:** 🔴 pendente, 🟡 atuando, 🟢 concluído
- 📋 **Listas de requisições** agrupadas por status
- 🗂️ **Tabela de OS em andamento** com REQ, data/hora, solicitante, setor, equipamento, descrição do problema, mantenedor e status
- ⏱️ **Cronômetro automático** por OS, mostrando o tempo decorrido (ex.: `0d 00:02:08`)
- 📄 **Relatório de OS** gerado por botão no painel
- 🗄️ **Histórico completo** de todas as OS guardado em uma aba de base de dados

---

## 🔄 Como funciona

O ciclo de vida de uma OS tem três etapas:

```mermaid
flowchart LR
    A([Solicitante abre a requisição]) --> B[🔴 PENDENTE]
    B -->|Mantenedor atribuído| C[🟡 ATUANDO]
    C -->|OS finalizada| D[🟢 CONCLUÍDO]
    D --> E([Sai da tabela ativa e entra na contagem de concluídos])
```

> ℹ️ **Nomenclatura:** o status é registrado como **Encerrado** nos formulários e na base de dados, e exibido como **Concluído** no painel.

1. **Abertura:** o solicitante registra uma nova requisição por meio de um **Google Forms**, informando os dados necessários, como solicitante, setor, máquina e descrição do problema. As informações são armazenadas automaticamente na aba `BASE` do Google Sheets, e a OS recebe o status **Pendente**.

2. **Atendimento:** o mantenedor acessa o formulário de **Check-in**, informa o número da requisição e registra seu nome como responsável pelo atendimento. O sistema atualiza o supervisório, identificando o mantenedor atribuído e alterando o status da OS para **Atuando**.

3. **Conclusão:** após executar a atividade, o mantenedor preenche o formulário de **Check-out**, registrando a ação realizada, observações, local e modo da falha e componentes envolvidos. O sistema atualiza os registros e, quando a OS é finalizada, altera seu status para **Encerrado** no registro, removendo-a da tabela de solicitações ativas e contabilizando-a como **Concluída** no painel.

Durante todo o ciclo, o cronômetro mostra há quanto tempo cada OS está aberta.

---

## 🧾 Visão da planilha

| Aba | O que faz |
|---|---|
| **PAINEL** | Painel de controle: contadores e percentuais por status, listas de requisições, tabela de OS em andamento com cronômetro e botão de relatório |
| **BASE** | Histórico e dados brutos de todas as OS registradas |

**Relatório de OS:** gerado sob demanda pelo Google Apps Script. O usuário informa o número da requisição e o sistema verifica se ela existe e está com status ENCERRADO na base de dados. Depois, consulta as abas BASE e Checkout, recupera os dados da solicitação e usa o checkout mais recente para compor o relatório.

O documento reúne informações do solicitante, setor, máquina, responsável pela execução, local e modo da falha, componentes defeituosos, ação executada e observações. Também calcula o tempo total de atendimento com base na data de abertura e na data do checkout mais recente.

Formato de saída: arquivo PDF, gerado automaticamente pelo Google Apps Script.

---

## 🛠️ Tecnologias utilizadas

- **Google Forms:** abertura de OS, check-in e check-out
- **Google Sheets:** painel de controle (aba PAINEL) e banco de dados (aba BASE)
- **Google Apps Script / JavaScript:** automação do fluxo, cronômetro e geração do relatório em PDF

**Contexto de uso:** Esse sistema pode ser usado em diversos contextos, como controle de manutenção, controle de produção entre outros.

---

## 🔐 Acesso e uso

Este é um **projeto proprietário**, apresentado aqui **somente como demonstração de portfólio**.

- A planilha e o código **não estão disponíveis** para cópia ou redistribuição
- Este repositório **não contém instruções de instalação ou replicação**

Se você é de uma **empresa**, é **recrutador(a)** ou tem interesse em uma solução semelhante para o seu **negócio**, entre em contato. Será um prazer conversar!

---

## 👤 Autor e contato

**João Victor Olinto Bernardo**

- LinkedIn: [João Victor Olinto Bernardo](https://www.linkedin.com/in/joãobernardo0590)
- E-mail: joaobernardo0590@gmail.com

---

## 📜 Licença

© 2026 João Victor Olinto Bernardo. Todos os direitos reservados.
Este repositório é apenas para demonstração; é proibida a cópia, redistribuição ou uso comercial sem autorização.
