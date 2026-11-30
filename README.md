# LudCommerce
### Arquitetura, infraestrutura e operação de uma plataforma de e-commerce

<p align="center">
  <img src="https://img.shields.io/badge/FATEC-Mau%C3%A1-blue?style=for-the-badge" alt="FATEC Mauá" />
  <img src="https://img.shields.io/badge/Disciplina-Sistemas_Operacionais-informational?style=for-the-badge" alt="Sistemas Operacionais" />
  <img src="https://img.shields.io/badge/Projeto-Acad%C3%AAmico-purple?style=for-the-badge" alt="Projeto acadêmico" />
  <img src="https://img.shields.io/badge/Status-Arquitetura_conceitual-success?style=for-the-badge" alt="Arquitetura conceitual" />
</p>

<p align="center">
  <strong>Planejamento • Arquitetura • Linux • Processos • Memória • Redes • Observabilidade</strong>
</p>

Projeto acadêmico desenvolvido em equipe na disciplina **ISO001 — Sistemas Operacionais**, da **FATEC Mauá**.

A LudCommerce é um cenário fictício de uma loja de hardware e periféricos com estoque e vendas online. O projeto utiliza esse contexto para modelar uma arquitetura computacional e investigar como os recursos e mecanismos de um sistema operacional sustentam uma operação de comércio eletrônico.

> **Escopo:** este repositório documenta uma arquitetura conceitual e experimentos técnicos em ambiente Linux. Não representa uma aplicação de e-commerce implementada ou uma infraestrutura de produção.

---

Projeto acadêmico desenvolvido em equipe na disciplina **ISO001 — Sistemas Operacionais**, da **FATEC Mauá**.

A LudCommerce é um cenário fictício de uma loja de hardware e periféricos com estoque e vendas online. O projeto utiliza esse contexto para modelar uma arquitetura computacional e investigar como os recursos e mecanismos de um sistema operacional sustentam uma operação de comércio eletrônico.

> **Escopo:** este repositório documenta uma arquitetura conceitual e experimentos técnicos em ambiente Linux. Não representa uma aplicação de e-commerce implementada ou uma infraestrutura de produção.

---

## Visão geral

A proposta é estudar como uma plataforma de comércio eletrônico pode manter suas operações consistentes, disponíveis e observáveis diante de concorrência, aumento de demanda, falhas e dependências externas.

O cenário contempla:

- Catálogo de produtos e consulta de estoque;
- Criação e processamento de pedidos;
- Pagamentos por Pix, cartão e boleto;
- Aquisição sob demanda junto a fornecedores;
- Integração com transportadoras e Correios;
- Registro de eventos, monitoramento, backup e recuperação.

## Arquitetura proposta

A arquitetura conceitual organiza a solução em componentes:

- **Proxy / Servidor Web:** ponto de entrada das requisições;
- **Aplicação Web / API:** processamento das operações de negócio;
- **Banco de Dados:** persistência das informações estruturadas;
- **Armazenamento de Arquivos:** arquivos utilizados pela plataforma;
- **Serviços externos:** pagamento, fornecedores e entrega;
- **Logs e monitoramento:** acompanhamento e diagnóstico operacional.

Os diagramas abaixo apresentam diferentes níveis da arquitetura. Os arquivos editáveis em Mermaid (`.mmd`) e as imagens exportadas (`.png`) estão disponíveis em [diagrams/](diagrams/).

### Diagrama de contexto

<p align="center">
  <img src="diagrams/contexto.png" alt="Diagrama de contexto da LudCommerce" width="85%" />
</p>

### Diagrama de containers

<p align="center">
  <img src="diagrams/containers.png" alt="Diagrama de containers da LudCommerce" width="85%" />
</p>

### Diagrama de deployment

<p align="center">
  <img src="diagrams/deployment.png" alt="Diagrama de deployment da LudCommerce" width="85%" />
</p>

## Atuação no projeto

**Papel:** Project Manager (PM), com atuação também na organização e produção dos artefatos técnicos.

Principais contribuições registradas no desenvolvimento:

- Organização do trabalho por Sprints, backlog, tarefas e critérios de aceite;
- Estruturação do cenário de negócio e levantamento dos requisitos;
- Definição e documentação da arquitetura conceitual, componentes e fluxos;
- Mapeamento de processos, serviços, dependências e riscos operacionais;
- Registro de decisões técnicas e consolidação da documentação;
- Execução e documentação de experimentos em Linux sobre processos, CPU, memória, armazenamento, permissões, backup, rede e integrações;
- Desenvolvimento da simulação didática de deadlocks em Python, incluindo grafo de alocação e espera e algoritmo do banqueiro.

O projeto foi desenvolvido em equipe. Esta seção destaca as atividades de coordenação e contribuições técnicas individuais registradas no repositório, sem atribuir a uma única pessoa todas as entregas coletivas.

## Competências e conceitos explorados

| Área | Atividades e conceitos |
|---|---|
| Linux | Diagnóstico do ambiente, comandos e administração básica |
| Processos e CPU | Estados de processos, concorrência, escalonamento, prioridade e uso de CPU |
| Memória | Consumo por processo, memória disponível e pressão de memória |
| Filesystem | Sistemas de arquivos, diretórios, armazenamento e permissões |
| Continuidade | Logs, backup e recuperação de arquivos |
| Redes e E/S | Interfaces, rotas, DNS, conectividade e testes HTTP |
| Observabilidade | Inspeção de processos, métricas e registros operacionais |
| Python | Simulação didática de deadlocks e algoritmo do banqueiro |
| Git e GitHub | Versionamento, organização de documentação e evidências |

## Experimentos e evidências

Os experimentos foram realizados em ambientes Linux de desenvolvimento, como GitHub Codespaces/WSL, e seus resultados estão organizados em evidencias/.

Destaques:

- [Sprint 3 — Processos e observabilidade](evidencias/sprint-03/)
- [Sprint 4 — Memória e desempenho](evidencias/sprint-04/)
- [Sprint 5 — Filesystem, permissões, logs e recuperação](evidencias/sprint-05/)
- [Sprint 6 — E/S, rede e integrações](evidencias/sprint-06/)
- [Seminário — Deadlocks](evidencias/seminario-deadlock/)

### Simulação de deadlock

O notebook [deadlock_ludcommerce.ipynb](evidencias/seminario-deadlock/deadlock_ludcommerce.ipynb) apresenta um cenário didático de disputa por recursos, um grafo de alocação e espera e uma implementação simplificada do algoritmo do banqueiro para avaliar solicitações e estados seguros.

A simulação de detecção considera recursos com instância única. Os cenários são exemplos educacionais, não testes de uma aplicação em produção.

## Portfólio e contribuições

O registro da atuação individual, das atividades realizadas nas Sprints 1 a 6 e das competências demonstradas está em [portfolio/CONTRIBUICOES.md](portfolio/CONTRIBUICOES.md).

## Documentação técnica

| Documento | Conteúdo |
|---|---|
| [Cenário de negócio](docs/01-cenario-negocio.md) | Contexto, atores, operações e riscos do negócio |
| [Requisitos](docs/02-requisitos.md) | Requisitos funcionais e não funcionais |
| [Arquitetura técnica](docs/03-arquitetura.md) | Componentes, fluxos, processos e relação com Sistemas Operacionais |
| [Decisões técnicas](docs/04-decisoes-tecnicas.md) | Decisões, justificativas e trade-offs |
| [Processos e serviços](docs/04-processos.md) | Inventário, ciclo de vida, dependências e controles |
| [E/S, rede e integrações](docs/06-io-rede-integracoes.md) | Diagnósticos, testes e pontos de atenção |

O planejamento e o histórico das atividades estão em [backlog/](backlog/).

## Tecnologias e ferramentas

- Linux
- Python
- Google Colab
- NumPy
- NetworkX
- Matplotlib
- Git e GitHub
- Mermaid
- Node.js e npm

## Como explorar o repositório

1. Comece pelo [cenário de negócio](docs/01-cenario-negocio.md).
2. Consulte os [requisitos](docs/02-requisitos.md) e a [arquitetura](docs/03-arquitetura.md).
3. Explore os [diagramas](diagrams/) para visualizar os componentes e suas relações.
4. Consulte as pastas de [evidências](evidencias/) para ver os experimentos e resultados.
5. Abra o notebook de [simulação de deadlocks](evidencias/seminario-deadlock/deadlock_ludcommerce.ipynb) no GitHub ou no Google Colab.

## Contexto acadêmico

Projeto desenvolvido na FATEC Mauá para a disciplina ISO001 — Sistemas Operacionais, com organização por Sprints e documentação versionada em equipe.

As evidências registram atividades realizadas em ambientes de desenvolvimento. Valores e resultados observados representam esses ambientes no momento dos testes e não devem ser interpretados como métricas de produção.

---

**Repositório:** [LudFamily / LudCommerce](https://github.com/LudFamily/fatec-iso001-2026-2-squad-LudFamily)
