# LudCommerce — Portfólio do projeto

<p align="center">
  <strong>Arquitetura conceitual • Sistemas Operacionais • Infraestrutura Linux</strong>
</p>

<p align="center">
  <a href="../README.md">Visão geral do repositório</a> ·
  <a href="./CONTRIBUICOES.md">Registro detalhado de contribuições</a> ·
  <a href="../diagrams/">Diagramas técnicos</a>
</p>

---

## Sobre o projeto

A **LudCommerce** é um projeto acadêmico desenvolvido na disciplina **ISO001 — Sistemas Operacionais**, da **FATEC Mauá**, no contexto da equipe **LudFamily**.

O projeto parte de uma loja fictícia de hardware e periféricos para estudar como uma operação de comércio eletrônico pode ser organizada do ponto de vista de arquitetura, infraestrutura e operação de sistemas. O trabalho combina documentação, modelagem e experimentos práticos em ambientes Linux.

> **Natureza do trabalho:** arquitetura conceitual e laboratório acadêmico. Não se trata de uma loja virtual implementada nem de uma infraestrutura em produção.

## Minha atuação

**Papel no projeto:** Project Manager (PM), com participação direta na execução das atividades e na produção dos artefatos técnicos das Sprints 1 a 6.

Minha atuação reuniu duas frentes:

- **Coordenação:** organização do repositório, planejamento por Sprints, estruturação do backlog e acompanhamento das entregas.
- **Execução técnica:** elaboração de requisitos e documentação, modelagem da arquitetura e realização de experimentos sobre recursos e mecanismos de sistemas operacionais.

O detalhamento das atividades e dos artefatos está em [Contribuições individuais](./CONTRIBUICOES.md).

## Principais entregas

| Frente | O que foi desenvolvido | Onde consultar |
|---|---|---|
| Cenário e requisitos | Contexto do negócio, atores, escopo e requisitos | [Documentação](../docs/01-cenario-negocio.md) · [Requisitos](../docs/02-requisitos.md) |
| Arquitetura | Componentes, fluxos, processos e decisões técnicas | [Arquitetura](../docs/03-arquitetura.md) · [Decisões](../docs/04-decisoes-tecnicas.md) |
| Processos e CPU | Concorrência, estados, prioridades e observabilidade | [Evidências Sprint 3](../evidencias/sprint-03/) |
| Memória e desempenho | Experimentos de alocação e análise de consumo | [Evidências Sprint 4](../evidencias/sprint-04/) |
| Filesystem e continuidade | Permissões, logs, backup e recuperação | [Evidências Sprint 5](../evidencias/sprint-05/) |
| E/S e redes | Diagnóstico, DNS, conectividade e testes HTTP | [Documento técnico](../docs/06-io-rede-integracoes.md) · [Evidências Sprint 6](../evidencias/sprint-06/) |
| Deadlocks | Simulação didática de disputa por recursos e algoritmo do banqueiro | [Notebook Python](../evidencias/seminario-deadlock/deadlock_ludcommerce.ipynb) |

## Arquitetura em diagramas

Os diagramas representam diferentes visões da solução proposta.

### Contexto

Visão geral da LudCommerce e de suas interações com usuários e serviços externos.

![Diagrama de contexto](../diagrams/contexto.png)

### Containers

Organização conceitual dos principais componentes e serviços da solução.

![Diagrama de containers](../diagrams/containers.png)

### Deployment

Representação da distribuição proposta dos componentes no ambiente de execução.

![Diagrama de deployment](../diagrams/deployment.png)

Os arquivos editáveis em Mermaid estão na pasta [diagrams](../diagrams/).

## Competências demonstradas

- **Gestão de projetos:** planejamento por Sprints, organização de backlog e documentação de entregas.
- **Análise e arquitetura:** cenário de negócio, requisitos, componentes, fluxos e decisões técnicas.
- **Sistemas operacionais:** processos, escalonamento, prioridades, CPU, memória e armazenamento.
- **Linux:** diagnóstico de ambiente, permissões, logs, backup, recuperação e rede.
- **Redes e integrações:** interfaces, rotas, DNS, conectividade e respostas HTTP.
- **Python aplicado:** experimentos e simulação didática de deadlocks.
- **Ferramentas de desenvolvimento:** Git, GitHub, Codespaces, WSL, Google Colab e Mermaid.

## Ferramentas utilizadas

Linux · Python · Git · GitHub · GitHub Codespaces · WSL · Google Colab · NumPy · NetworkX · Matplotlib · Mermaid · Node.js · npm.

## Como navegar pelo trabalho

1. Leia a [visão geral do projeto](../README.md).
2. Consulte o [cenário de negócio](../docs/01-cenario-negocio.md) e os [requisitos](../docs/02-requisitos.md).
3. Explore a [arquitetura técnica](../docs/03-arquitetura.md) e os [diagramas](../diagrams/).
4. Verifique as [evidências práticas](../evidencias/).
5. Consulte o [registro de contribuições individuais](./CONTRIBUICOES.md).

## Observações sobre as evidências

Os experimentos foram realizados em ambientes de desenvolvimento, incluindo Linux, GitHub Codespaces e WSL. Os resultados documentam o comportamento observado durante as atividades e não devem ser interpretados como métricas de produção.

A documentação de contribuições registra a atuação individual nas atividades das Sprints 1 a 6. Para manter a rastreabilidade, eventuais critérios ainda marcados como pendentes nos backlogs devem ser conferidos antes de serem apresentados como integralmente validados.

---

<p align="center">
  <strong>LudCommerce</strong><br />
  FATEC Mauá · ISO001 — Sistemas Operacionais · Equipe LudFamily
</p>
