# 🏭 Supervisório de Manutenção Industrial

> Visibilidade em tempo real das Ordens de Serviço, do chão de fábrica ao painel de controle.

![Status](https://img.shields.io/badge/status-[EM%20USO%20/%20EM%20DESENVOLVIMENTO]-brightgreen)
![Projeto](https://img.shields.io/badge/projeto-propriet%C3%A1rio-red)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white)
![Tecnologias](https://img.shields.io/badge/tecnologias-[AJUSTAR]-blue)

---

## 📌 Visão geral

Em muitas fábricas, o acompanhamento da manutenção é feito de forma dispersa: pedidos informais, planilhas soltas e pouca visibilidade sobre o que está parado, o que está sendo atendido e o que já foi resolvido.

Este projeto resolve esse problema com um **supervisório de manutenção** que permite **abrir, acompanhar e finalizar Ordens de Serviço (OS) em tempo real**, mostrando de forma clara o status de cada ordem, o tempo decorrido e o panorama geral da manutenção.

> 🔒 **Projeto proprietário.** Este repositório é apenas uma vitrine de portfólio. Veja a seção [Acesso e uso](#-acesso-e-uso).

---

## 🎬 Demonstração

### 1. Nova OS chegando (Pendente)
![Nova OS aparecendo como pendente](./assets/01-os-pendente.gif) <!-- trocar pelo GIF correto -->

*Uma nova OS entra como **PENDENTE** (vermelho), o cronômetro começa a correr e o contador de pendentes aumenta.*

### 2. OS em atendimento (Atuando)
![OS passando para atuando](./assets/02-os-atuando.gif) <!-- trocar pelo GIF correto -->

*Com o mantenedor atribuído, a OS passa para **ATUANDO** (amarelo) e contadores e percentuais se atualizam.*

### 3. OS concluída
![OS concluída](./assets/03-os-concluida.gif) <!-- trocar pelo GIF correto -->

*Ao ser concluída, a OS sai da tabela ativa, o contador de **Concluídos** aumenta e o número da requisição entra na lista de concluídas.*

### 4. Visão geral do painel
![Visão geral do painel de controle](./assets/04-visao-geral.gif) <!-- trocar pelo GIF correto -->

*Panorama completo do painel de controle com contadores, listas por status e tabela de OS em andamento.*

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

1. **Abertura:** o solicitante abre a requisição e a OS entra como **Pendente**. *Como as OS são abertas: [FORMULÁRIO / DIGITAÇÃO MANUAL / OUTRO]*
2. **Atendimento:** um mantenedor é atribuído e a OS passa para **Atuando**. *[DESCREVER como o mantenedor é atribuído]*
3. **Conclusão:** ao ser finalizada, a OS sai da tabela ativa e passa para a contagem de **Concluídos**. *[DESCREVER como a OS é finalizada]*

Durante todo o ciclo, o cronômetro mostra há quanto tempo cada OS está aberta.

---

## 🧾 Visão da planilha

| Aba | O que faz |
|---|---|
| **PAINEL** | Painel de controle: contadores e percentuais por status, listas de requisições, tabela de OS em andamento com cronômetro e botão de relatório |
| **BASE** | Histórico e dados brutos de todas as OS registradas |

**Relatório de OS:** [DESCREVER como o relatório é gerado e em que formato]

---

## 🛠️ Tecnologias utilizadas

- [Google Sheets, Google Forms, Google Apps Script: CONFIRMAR/AJUSTAR]
- [OUTRAS TECNOLOGIAS, SE HOUVER]

**Contexto de uso:** [DESCREVER OU OMITIR]

---

## 🔐 Acesso e uso

Este é um **projeto proprietário**, apresentado aqui **somente como demonstração de portfólio**.

- A planilha e o código **não estão disponíveis** para cópia ou redistribuição
- Este repositório **não contém instruções de instalação ou replicação**

Se você é de uma **empresa**, é **recrutador(a)** ou tem interesse em uma solução semelhante para o seu **negócio**, entre em contato. Será um prazer conversar!

---

## 👤 Autor e contato

**João Victor Olinto Bernardo**

- GitHub: [LINK DO GITHUB]
- LinkedIn: [LINK DO LINKEDIN]
- E-mail: [E-MAIL]

---

## 📜 Licença

© 2026 João Victor Olinto Bernardo. Todos os direitos reservados.
Este repositório é apenas para demonstração; é proibida a cópia, redistribuição ou uso comercial sem autorização.
