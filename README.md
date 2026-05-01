# 🛠️ Sistema Suporte 2026

> Modelo de arquitetura empresarial (ArchiMate) para o sistema de suporte técnico de uma software house, contemplando workflow de atendimento, comunicação com clientes, pesquisa de satisfação e inteligência de dados.

---

## 📋 Sobre o Projeto

O **Sistema Suporte 2026** é um projeto de arquitetura de solução desenvolvido com a ferramenta **Archi** (ArchiMate), com o objetivo de formalizar e controlar administrativamente as atividades de suporte técnico de uma software house.

O modelo define processos, atores, objetivos de negócio e requisitos técnicos para a implantação de um sistema integrado de suporte ao cliente.

---

## 🎯 Objetivos de Negócio

- Fazer registro formal de chamados técnicos
- Controlar o tempo de atendimento de cada chamado
- Medir a satisfação dos clientes
- Garantir que **100% dos chamados** resolvidos tenham uma pesquisa de satisfação disparada
- Aumentar o nível de satisfação dos clientes de forma gradual após a implantação

---

## 🏗️ Arquitetura da Solução

O modelo ArchiMate cobre as seguintes capacidades:

### 📞 Workflow de Atendimento de Chamados

| Processo | Descrição |
|----------|-----------|
| **Registrar novo chamado** | Informado pelo usuário com: identificação do cliente, descrição do problema, data/hora, analista de suporte e status Pendente |
| **Triagem para encaminhamento** | Analista de suporte 1º nível avalia chamados pendentes sem equipe técnica e aponta equipe nos dados do chamado |
| **Registrar log de ação** | Analista da equipe técnica registra ação realizada, data e hora da operação |
| **Registrar solução para o problema** | Analista descreve o problema original, diagnóstico e solução; sistema fecha o chamado e alimenta base de conhecimento |

### 💬 Comunicação com o Cliente

- Uso de **sistema de comunicação instantânea digital e público**
- Mensagem padrão com: texto explicando o objetivo da pesquisa, protocolo do chamado, lista de perguntas com opções de resposta pré-configuradas

### 📊 Pesquisa de Satisfação

| Processo | Descrição |
|----------|-----------|
| **Disparar pesquisa** | Enviada automaticamente ao fechamento do chamado |
| **Coletar e guardar resposta** | Dados armazenados: identificação do cliente, protocolo, identificação do chamado, perguntas, respostas escolhidas |

### 📈 Inteligência de Dados (BI)

- Disponibilização de dados transacionais do suporte em **Data Mart / DW**
- Construção de aplicação **ETL** (Extração, Transformação e Carga) para alimentar banco de dados de consulta
- Geração de **consultas, relatórios e dashboards** de acompanhamento de desempenho do suporte
- Integração com **solução de BI de mercado**

---

## 👤 Atores

| Ator | Papel |
|------|-------|
| **Dono da software house** | Patrocinador; responsável pela formalização e controle administrativo do suporte |
| **Analista de suporte 1º nível** | Triagem de chamados, abertura e encaminhamento |
| **Analista de equipe técnica** | Resolução técnica, log de ações e registro de soluções |
| **Cliente** | Receptor da pesquisa de satisfação e usuário final do suporte |

---

## 🔧 Ferramentas e Tecnologias Previstas

- **Archi** — Modelagem ArchiMate
- **Sistema de comunicação instantânea** (ex: WhatsApp, Telegram ou similar público)
- **Banco de dados transacional** para suporte
- **Data Mart / Data Warehouse** para dados analíticos
- **ETL** para pipeline de dados
- **Solução de BI de mercado** (ex: Power BI, Tableau, Metabase)

---

## 📁 Estrutura do Repositório

```
SOFTWARE-PROJECTS-QUALITY-ASSURANCE/
└── 3SIS-Archi-SiSuporteNo-2026.archimate   # Modelo ArchiMate do sistema
```

---

## 🚀 Como Abrir o Modelo

1. Instale o **Archi**: [https://www.archimatetool.com](https://www.archimatetool.com)
2. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/software-projects-quality-assurance.git
   ```
3. Abra o Archi → **File > Open** → selecione o arquivo `.archimate`

---

## 📌 Status do Projeto

> 🟡 **Em modelagem** — Arquitetura sendo documentada e refinada.

---

## 📄 Licença

Este projeto é de uso interno. Todos os direitos reservados à software house responsável pelo desenvolvimento.
