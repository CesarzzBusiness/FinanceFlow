[README.md](https://github.com/user-attachments/files/29371966/README.md)
# 💰 FinanceFlow — Gestão Financeira

> Aplicação web de gestão financeira pessoal e empresarial. Interface clean, dark mode, sem dependências externas.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-orange)

---

## 📌 Sobre o projeto

FinanceFlow é uma aplicação **100% client-side** para controle financeiro mensal e anual. Sem backend, sem banco de dados, sem frameworks — apenas HTML, CSS e JavaScript puro. Os dados são persistidos localmente via `localStorage`, organizados por ano automaticamente.

Desenvolvido como projeto de portfólio por **Cesarzz Business**.

---

## ✨ Funcionalidades

- **Dashboard** — visão geral do mês com gráfico de barras anual e breakdown por tipo
- **Receitas** — lançamento com 5 categorias: Ativa, Extra, Fixa, Variável e Passiva
- **Despesas** — lançamento com 4 categorias: Fixa, Variável, Operacionais e Discricionárias
- **Investimento** — análise automática do saldo, distribuição sugerida 20/30/30/20 e meta mensal customizável com barra de progresso
- **Histórico Anual** — todos os anos salvos são exibidos automaticamente, com expansão mês a mês
- **Virada de ano automática** — ao entrar em um novo ano, os dados anteriores são preservados no histórico sem nenhuma ação do usuário

---

## 🗂️ Tipos de lançamento

| Categoria | Tipos disponíveis |
|-----------|------------------|
| Receitas | Ativa · Extra · Fixa · Variável · Passiva |
| Despesas | Fixa · Variável · Operacionais · Discricionárias |

---

## 🚀 Como usar

Nenhuma instalação necessária.

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/financeflow.git

# Abra o arquivo no navegador
start cesarzz-financas.html   # Windows
open cesarzz-financas.html    # macOS
xdg-open cesarzz-financas.html # Linux
```

Ou simplesmente faça o download do arquivo `.html` e abra diretamente no navegador.

---

## 🛠️ Tecnologias

- HTML5
- CSS3 (variáveis CSS, Grid, Flexbox)
- JavaScript ES6+ (vanilla)
- localStorage para persistência de dados

---

## 📁 Estrutura

```
financeflow/
└── cesarzz-financas.html   # Aplicação completa em arquivo único
└── README.md
```

---

## 📸 Preview

| Dashboard | Receitas & Despesas | Investimento | Histórico |
|-----------|-------------------|--------------|-----------|
| Gráfico anual + cards de resumo | Formulário + listagem por tipo | Análise + distribuição sugerida | Dados por ano expansível |

---

## 📄 Licença

MIT — livre para uso, modificação e distribuição.

---

<p align="center">Desenvolvido por <strong>Cesarzz Business</strong></p>
