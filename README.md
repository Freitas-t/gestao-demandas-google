# Sistema de Gestão de Demandas — Google Workspace

Solução de automação de processos para abertura, acompanhamento e encerramento de demandas, integrando Google Forms, Google Sheets, Google Apps Script e Looker Studio.

## Contexto do projeto

Desenvolvido como projeto prático de estudo, marcou o início da minha trajetória no desenvolvimento de automações de processos, aplicando conhecimentos de programação à construção de uma solução integrada de gestão de demandas no ecossistema Google Workspace.

## Funcionalidades

- Abertura de demandas por formulário.
- Geração automática de códigos identificadores.
- Definição automática do status inicial.
- Geração de links personalizados para encerramento.
- Atualização automática do status da demanda.
- Dashboard de acompanhamento no Looker Studio.
- Visões administrativa e operacional.
- Filtragem automática das demandas pendentes.

## Arquitetura da solução

```text
    Google Forms — Abertura
              ↓
         Google Sheets
              ↓
       Google Apps Script
              ↓
         Looker Studio
              ↓
     Execução da demanda
              ↓
   Google Forms — Encerramento
              ↓
    Atualização automática
              ↓
      Dashboard atualizado
```

## Regras de negócio

| Evento | Ação automatizada |
|---|---|
| Abertura de demanda | Geração de identificador no formato `REQ-XXXX` |
| Novo registro | Definição do status como `Aberto` |
| Registro criado | Geração do link para encerramento |
| Encerramento | Localização da demanda pelo código |
| Finalização | Alteração do status para `Finalizado` |

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Google Forms | Entrada de solicitações e encerramento |
| Google Sheets | Armazenamento dos registros |
| Google Apps Script | Automação e regras de negócio |
| JavaScript | Lógica de processamento |
| Looker Studio | Visualização e acompanhamento |
| Git e GitHub | Versionamento |

## Estrutura do repositório

```text
gestao-demandas-google/
├── apps-script/
├── docs/
├── forms/
├── imagens/
├── looker/
├── sheets/
└── README.md
```

O repositório reúne o código-fonte, documentação técnica, estrutura dos formulários, regras de negócio e registros visuais do sistema.

## Competências demonstradas

- Centralização das solicitações.
- Redução da necessidade de controles manuais.
- Padronização do fluxo operacional.
- Rastreabilidade das demandas.
- Separação entre processamento, armazenamento e visualização dos dados.

## Status do projeto

Projeto de estudo aplicado, desenvolvido como demonstração prática de integração de sistemas, automação de processos e visualização de dados.

## Autor

**Thalles Teixeira**  
Analista de Sistemas Jr. | Automação de Processos e Integrações

[LinkedIn](https://www.linkedin.com/in/thalles-teixeira-9597202a4/)
