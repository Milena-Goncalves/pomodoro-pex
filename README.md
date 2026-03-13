# Chronos Pomodoro

Chronos Pomodoro é uma aplicação web para gerenciamento de tempo e foco, baseada
no Método Pomodoro.  
O projeto foi desenvolvido como iniciativa acadêmica e prática, com o objetivo
de auxiliar estudantes e professores durante atividades que exigem concentração
contínua.

A aplicação foi criada de forma gratuita e sem fins lucrativos, a partir da
observação de dificuldades reais de concentração em aulas de programação.

## Sobre o Projeto

O Chronos Pomodoro surgiu após a observação de um professor que identificou
problemas recorrentes de foco entre seus alunos. Como resposta, foi proposta a
utilização do Método Pomodoro aliada ao desenvolvimento de uma ferramenta
simples, acessível e personalizável.

O projeto não foi desenvolvido para uma instituição de ensino específica, mas
sim disponibilizado de forma particular ao professor, como ferramenta de apoio
pedagógico.

## Método Pomodoro

O Método Pomodoro é uma técnica de gerenciamento de tempo que organiza o
trabalho em ciclos estruturados, normalmente compostos por:

- Períodos de foco
- Pausas curtas
- Pausas longas após múltiplos ciclos

Essa abordagem ajuda a manter a concentração, reduzir distrações e minimizar a
fadiga mental.

## Funcionalidades

- Ciclos de foco, pausa curta e pausa longa
- Configuração personalizada da duração dos ciclos
- Alertas sonoros ao final de cada ciclo
- Histórico de ciclos com:
  - Tipo
  - Status (concluído ou interrompido)
  - Duração
  - Data e hora de início
- Gerenciamento automático do fluxo entre ciclos
- Interface simples e focada na usabilidade

## Tecnologias Utilizadas

### Frontend

- React 19
- TypeScript
- Vite
- React Router
- CSS Modules

### Bibliotecas e Ferramentas

- date-fns
- react-toastify
- lucide-react
- Web Workers

### Qualidade e Padronização

- ESLint
- TypeScript ESLint

## Arquitetura

O projeto foi estruturado de forma modular, priorizando organização,
manutenibilidade e escalabilidade:

- `components/` – Componentes reutilizáveis
- `templates/` – Estrutura base das páginas
- `utils/` – Funções utilitárias
- `workers/` – Controle do temporizador em segundo plano
- `adapters/` – Abstrações de comunicação e feedback ao usuário

## Como Executar o Projeto

### Pré-requisitos

- Node.js (versão 18 ou superior)
- npm ou yarn

### Instalação e Execução

```bash
npm install
npm run dev
```
