# Contribuições individuais — LudCommerce

## Identificação do projeto

- **Projeto:** LudCommerce
- **Instituição:** FATEC Mauá
- **Disciplina:** ISO001 — Sistemas Operacionais
- **Equipe:** LudFamily
- **Atuação:** Project Manager (PM) e responsável pela execução das atividades e produção dos artefatos das Sprints 1 a 6.

## Visão geral da contribuição

Atuei na condução e execução do projeto LudCommerce desde sua estruturação inicial até a documentação dos estudos de entrada e saída, redes e integrações. Minha participação envolveu planejamento, organização do repositório, definição do cenário de negócio, modelagem da arquitetura, elaboração de documentação técnica e realização de experimentos práticos em ambientes Linux.

Além da coordenação do trabalho, desenvolvi diretamente os artefatos e atividades técnicas das Sprints 1 a 6, mantendo os resultados registrados no GitHub.

## Contribuições por Sprint

### Sprint 1 — Cenário, requisitos e backlog inicial

- Estruturei o cenário de negócio da loja fictícia de hardware e periféricos.
- Identifiquei os atores, suas responsabilidades e as interações com sistemas externos.
- Levantei requisitos funcionais e não funcionais.
- Registrei premissas, limites e escopo do projeto.
- Elaborei o diagrama de contexto.
- Organizei a documentação inicial e a estrutura do repositório.

**Artefatos relacionados:** `docs/01-cenario-negocio.md`, `docs/02-requisitos.md`, `diagrams/contexto.mmd` e `backlog/sprint-01.md`.

### Sprint 2 — Arquitetura técnica

- Identifiquei os componentes internos e externos da solução.
- Modelei a arquitetura conceitual e os principais fluxos de comunicação.
- Documentei processos, serviços, dependências e riscos operacionais.
- Elaborei diagramas de contexto, containers e deployment.
- Registrei decisões técnicas, alternativas, justificativas e trade-offs.
- Relacionei os componentes da arquitetura aos conceitos de Sistemas Operacionais.

**Artefatos relacionados:** `docs/03-arquitetura.md`, `docs/04-decisoes-tecnicas.md`, `docs/04-processos.md`, `diagrams/` e `backlog/sprint-02.md`.

### Sprint 3 — Processos, escalonamento e observabilidade

- Estudei e documentei processos, PIDs, estados e concorrência.
- Realizei experimentos com processos concorrentes para observar o uso da CPU.
- Utilizei `nice` e `renice` para trabalhar com prioridades relativas.
- Inspecionei processos com `ps` e acompanhei o sistema com `top`.
- Registrei métricas de CPU, memória, swap e load average.
- Relacionei os resultados à operação conceitual da LudCommerce.

**Artefatos relacionados:** `backlog/sprint-03.md`, `evidencias/sprint-03/` e documentação complementar em `docs/03-arquitetura.md`.

### Sprint 4 — Memória, limites, desempenho e gargalos

- Realizei experimentos controlados de alocação de memória com Python.
- Observei o consumo de memória por processo, incluindo RSS e percentual de uso.
- Comparei a memória disponível antes, durante e depois dos experimentos.
- Analisei o comportamento da swap e a pressão de memória.
- Executei processos concorrentes para observar a utilização da CPU.
- Relacionei os resultados aos riscos de desempenho da arquitetura proposta.

**Artefatos relacionados:** `backlog/sprint-04.md`, `evidencias/sprint-04/01-memoria.txt` e `docs/03-arquitetura.md`.

### Sprint 5 — Filesystem, permissões, logs, backup e recuperação

- Analisei a organização de diretórios e o uso do armazenamento no Linux.
- Trabalhei com permissões de arquivos e diretórios e com o princípio do menor privilégio.
- Registrei e analisei logs operacionais simulados.
- Realizei procedimentos de backup e verificação de integridade.
- Demonstrei a recuperação de arquivos e a comparação dos arquivos restaurados.
- Relacionei armazenamento, proteção de dados e recuperação à continuidade operacional.

**Artefatos relacionados:** `backlog/sprint-05.md` e diretório `evidencias/sprint-05/`.

**Nota de rastreabilidade:** o backlog publicado ainda registra como pendente o critério de testes de acesso permitido e negado. Esse item deve ser conferido e atualizado no repositório antes de apresentar a Sprint como integralmente validada.

### Sprint 6 — Entrada e saída, rede, dispositivos e integrações

- Realizei diagnóstico de dispositivos e armazenamento com ferramentas Linux.
- Consultei memória, interfaces de rede, endereços IP e rotas.
- Verifiquei resolução DNS.
- Testei conectividade HTTP com resposta bem-sucedida.
- Simulei indisponibilidade de serviço por resposta HTTP 503.
- Registrei uma tentativa de comunicação sem resposta e analisei a perda de pacotes.
- Documentei limitações de acesso a recursos do kernel no ambiente Codespaces.
- Consolidei os resultados e pontos de atenção para a arquitetura da LudCommerce.

**Artefatos relacionados:** `backlog/sprint-06.md`, `docs/06-io-rede-integracoes.md` e `evidencias/sprint-06/`.

## Trabalho técnico complementar — Deadlocks

Além das atividades das Sprints, desenvolvi a evidência prática do seminário sobre prevenção e tratamento de deadlocks:

- Modelei um cenário fictício de disputa por recursos entre processos da LudCommerce.
- Construí um grafo de alocação e espera para representar a espera circular.
- Implementei uma verificação simplificada de estados seguros com o algoritmo do banqueiro.
- Testei solicitações de recursos aprovadas e negadas.
- Demonstrei, em cenário didático, detecção de ciclo e recuperação por interrupção de processo e liberação de recursos.

**Artefatos relacionados:** `evidencias/seminario-deadlock/README.md` e `evidencias/seminario-deadlock/deadlock_ludcommerce.ipynb`.

A simulação é educacional: a detecção por ciclo considera recursos com instância única e a recuperação não representa um mecanismo transacional de produção.

## Competências demonstradas

- Planejamento e acompanhamento de projeto por Sprints.
- Gestão de backlog, organização de tarefas e documentação.
- Modelagem de cenário de negócio, requisitos e arquitetura conceitual.
- Administração e diagnóstico básico de ambientes Linux.
- Análise de processos, escalonamento, CPU e memória.
- Sistemas de arquivos, permissões, logs, backup e recuperação.
- Diagnóstico de rede, DNS, conectividade e respostas HTTP.
- Experimentação e automação didática com Python.
- Versionamento e organização de artefatos com Git e GitHub.
- Comunicação de resultados técnicos e relação entre teoria e prática.

## Ambientes e ferramentas

Linux, GitHub Codespaces, WSL, Git, GitHub, Python, Google Colab, NumPy, NetworkX, Matplotlib, Mermaid, Node.js e npm.

## Escopo e transparência

A LudCommerce é uma arquitetura conceitual desenvolvida para fins acadêmicos. Os experimentos foram executados em ambientes de desenvolvimento e demonstram conceitos e procedimentos, não uma implantação de e-commerce em produção.

Este documento registra minha atuação individual na execução das atividades das Sprints 1 a 6 e na elaboração dos respectivos artefatos. O projeto foi organizado no contexto da equipe LudFamily; a descrição individual não altera a natureza acadêmica e coletiva do repositório.
