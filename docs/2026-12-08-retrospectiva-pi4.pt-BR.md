# Entregas e validações do segundo semestre de 2026

[English](2026-12-08-retrospectiva-pi4.md) · Português (Brasil)

Atualização de 8 de dezembro de 2026. Este registro acompanha a evolução do MLX Pilot desde agosto até a apresentação final do TCC. A referência das entregas do semestre é a revisão [`0ad984a` da `main`](https://github.com/MLX-Pilot/MLX-Pilot/commit/0ad984a7fdf698d51a08ee2d548bea1a5ffb9291). As integrações de dezembro estão listadas separadamente abaixo.

## Entregas integradas ao aplicativo

- **Agente e interface.** O agente passou a mostrar o modelo e a apresentar o raciocínio durante o streaming. O ciclo OODA organiza tarefas em múltiplas etapas. A interface ganhou conversa central, histórico recolhível e compositor acessível em janelas de 960 × 600. Foram reforçadas a validação das entradas, a persistência de sessões e a aplicação dos modos de execução e das políticas de aprovação ao navegar ou reabrir uma conversa. [Arquitetura do agente](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/agent_architecture.pt-BR.md) · [Relatório de setembro](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/agent-test-report-2026-09-13.md) · [Entrega do semestre](https://github.com/MLX-Pilot/MLX-Pilot/pull/72).
- **Canais e contas.** O painel reúne a configuração de contas e o controle de ativação dos canais. A gravação atômica das configurações eliminou as respostas HTTP 502 observadas durante atualizações concorrentes de contas. [Protocolo de canais](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/channel-bridge-protocol-v1.pt-BR.md) · [Relatório de validação](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/release-gate-report.md).
- **Workflows nativos.** O editor que começou com n8n passou a executar no motor do MLX Pilot. Os fluxos persistem no daemon com histórico de execução. O motor aceita importação de fluxos n8n, gatilhos por webhook e ferramentas MCP por stdio. O editor permite escolher provedor e modelo, conectar e duplicar nós e acompanhar resultados. [Integração do motor nativo](https://github.com/MLX-Pilot/MLX-Pilot/pull/67) · [Guia de workflows](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/workflows.pt-BR.md).
- **Plugins WASM, Reading Notes e Presentation Studio.** O desktop ganhou gerenciamento de plugins isolados, configuração de credenciais e permissões de serviços e documentos. O Reading Notes pesquisa no catálogo e compõe cadernos editáveis para o Studio. O Studio permite revisar e exportar apresentações em PDF, PowerPoint e HTML. O gate passou a exigir evidências de isolamento, revogação, proteção de credenciais, restrições de rede e limites dos plugins. [Plataforma de plugins](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/plugin-platform.pt-BR.md) · [Gate de segurança dos plugins](https://github.com/MLX-Pilot/MLX-Pilot/pull/68) · [Apresentação offline dos plugins](https://github.com/MLX-Pilot/MLX-Pilot/tree/main/docs/apresentacao-plugins).
- **Inferência local e simulador de hardware.** O Ollama passou a ter verificação de versões compatíveis e atualização gerenciada. O simulador passou de configurações de PC e GPU dedicada a incluir Macs com memória unificada, bandas por chip e estimativas de compatibilidade dos modelos. Essas saídas do simulador são estimativas de capacidade e desempenho. [Compatibilidade do Ollama](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/local-runtime-doctor.pt-BR.md) · [Simulador de PC](https://github.com/MLX-Pilot/MLX-Pilot/pull/42) · [Simulador de Mac](https://github.com/MLX-Pilot/MLX-Pilot/pull/69).
- **Identidade e material de demonstração.** O desktop recebeu a identidade Orbital, com fontes e recursos locais. A apresentação técnica dos plugins funciona offline e passou a ter verificação de recursos no CI. [Identidade visual](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/brand-identity.pt-BR.md) · [Verificação da apresentação](https://github.com/MLX-Pilot/MLX-Pilot/pull/66).

## Versões distribuídas

| Versão | Data de publicação em Brasília | Entrega |
| --- | --- | --- |
| [0.1.0](https://github.com/MLX-Pilot/MLX-Pilot/releases/tag/v0.1.0) | 22/11/2026 | Primeira distribuição com agente desktop, inferência local, painel de canais, Reading Notes e Presentation Studio. |
| [0.1.1](https://github.com/MLX-Pilot/MLX-Pilot/releases/tag/v0.1.1) | 22/11/2026 | Retomada de downloads, reutilização de instalações validadas, progresso e retentativa na interface e verificação do provedor selecionado. Inclui correção de fallback no Windows e recuperação do crash AMX no Ollama gerenciado em Linux x64. A release foi publicada a partir de `52f55c5`. As mudanças de runtime foram integradas à `main` pelo [PR #73](https://github.com/MLX-Pilot/MLX-Pilot/pull/73). |

As duas versões publicaram pacotes para macOS Apple Silicon, Windows x64 e Debian/Ubuntu nas arquiteturas AMD64 e ARM64, com somas SHA-256. Os pacotes de macOS e Windows foram distribuídos sem assinatura de distribuição. Na 0.1.1, o pacote de testes da release inclui gravações e relatórios das quatro plataformas.

## Validação registrada

Na revisão de fim de semestre, passaram 502 testes Rust, 51 testes da interface e oito blocos do release gate em macOS e Ubuntu. O teste curto de carga registrou **510 respostas HTTP 200 em cada ambiente**, sem timeouts, com até **50 operações simultâneas**. O teste mediu as rotas `/agent/run`, `/agent/message/send` e `/agent/channels/probe`. A validação de canais cobriu 19 transportes locais e uma sessão controlada do WhatsApp que chegou à emissão do QR de pareamento. [Relatório do gate](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/docs/release-gate-report.md) · [Execução em Ubuntu](https://github.com/MLX-Pilot/MLX-Pilot/actions/runs/45009094679) · [Gravações e exportações](https://github.com/MLX-Pilot/MLX-Pilot/tree/main/docs/release-gate/evidence/2026-11-22).

A revisão final da versão 0.1.1 registrou 527 testes Rust locais, oito blocos do gate e validação de instalação, resposta real e reabertura em macOS Apple Silicon, Windows x64 e Ubuntu AMD64 e ARM64. Os runners Windows e Linux não tinham GPU dedicada. O comportamento em computadores dos testers com GPU NVIDIA ainda requer validação nesses equipamentos. [CI da revisão](https://github.com/MLX-Pilot/MLX-Pilot/actions/runs/45088749741) · [Validação dos runtimes](https://github.com/MLX-Pilot/MLX-Pilot/actions/runs/45088742686).

## Integrações de dezembro

- **Detecção Apple Silicon.** O aplicativo identifica o chip real do Mac e usa as mesmas estimativas de largura de banda de memória do simulador. A validação em um Mac mini M4 de 24 GiB cobriu ARM64 e o caminho de detecção sob Rosetta. [PR #71 e evidências](https://github.com/MLX-Pilot/MLX-Pilot/pull/71).
- **Apresentação final em HTML offline e guias bilíngues.** O repositório do aplicativo reúne os 18 slides, as notas, 13 vídeos legendados, os exemplos e os guias em inglês e português do Brasil. Os arquivos finais entregues à banca também estão neste repositório. [PR #74](https://github.com/MLX-Pilot/MLX-Pilot/pull/74) · [PDF final](../Apresentacao_TCC/MLX-Pilot-TCC-final.pdf) · [PowerPoint final](../Apresentacao_TCC/MLX-Pilot-TCC-final.pptx).
- **Idioma da interface.** O inglês é o padrão. O seletor alterna entre inglês e português do Brasil e salva a preferência. [PR #78](https://github.com/MLX-Pilot/MLX-Pilot/pull/78).
- **Arquivos gerados.** O Git passou a ignorar as estatísticas locais e os arquivos de bytecode do Python. [PR #76](https://github.com/MLX-Pilot/MLX-Pilot/pull/76).
- **Reading Notes.** A revisão do caderno adiciona capa editorial, referências numeradas na ordem do catálogo e um roteiro de leitura com notas. Títulos ou autorias mais longos ganham uma página inteira, e o caderno continua editável no Studio. A interface do plugin e os novos cadernos estão disponíveis em inglês e português do Brasil. [PR #75](https://github.com/MLX-Pilot/MLX-Pilot/pull/75) · [Guia do Reading Notes](https://github.com/MLX-Pilot/MLX-Pilot/blob/main/plugins/reading-notes/README.pt-BR.md).
- **Presentation Studio e Galeria de Templates.** O Studio ganhou composição de comparação lado a lado e exportação HTML com palco de 1280 × 720 que se ajusta ao espaço disponível. Na galeria bilíngue, a pessoa escolhe um template pela prévia, seleciona um modelo local e abre o resultado como projeto editável no Studio. [PR #77](https://github.com/MLX-Pilot/MLX-Pilot/pull/77).

## Demonstração do Agente no TCC

Em 6 de dezembro, a demonstração do protótipo com GPT-6.2 Sol mostrou a seleção do modelo e uma chamada de ferramenta em modo somente leitura para identificar os arquivos da apresentação. A gravação foi feita na versão local de desenvolvimento. [Material com a demonstração](../Apresentacao_TCC/MLX-Pilot-TCC-final.pptx).

## Medição de criticidade OpenSSF em 8 de dezembro

| Repositório | CLI OpenSSF v2.0.4 | Pontuação recalculada |
| --- | ---: | ---: |
| MLX-Pilot | 0,23780 | 0,28344 |
| MLX-Pilot-Docs | 0,18338 | 0,20904 |

A CLI zerou três métricas de issues e pull requests porque passou a receber os resultados da API do GitHub com paginação por cursor. O recálculo usa a mesma fórmula padrão e aplica as contagens paginadas dos últimos 90 dias. [Erro de paginação](https://github.com/ossf/criticality_score/issues/840) · [Configuração da fórmula](https://github.com/ossf/criticality_score/blob/v2.0.4/config/scorer/original_pike.yml).

A simulação ilustrativa do MLX-Pilot chegou a 0,40615 aos 21 meses de idade. O cenário supõe atualização recente, 20 contribuidores, uma afiliação nos perfis do GitHub, 10 menções em commits, 7 commits por semana, seis releases no ano, 80 issues e PRs atualizados, 70 desses itens fechados e 40 comentários em 90 dias.
