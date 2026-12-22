<div align="center">

# ⚡ Awesome AI & Open Source Arsenal

> Uma curadoria definitiva com **574 ferramentas e repositórios open-source de ponta** para IA, desenvolvimento, automação, cibersegurança e self-hosting.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub Stars](https://img.shields.io/github/stars/rogerioc/awesome-ai-arsenal?style=flat&logo=github&color=gold)](https://github.com/rogerioc/awesome-ai-arsenal/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/rogerioc/awesome-ai-arsenal?style=flat&logo=git&color=brightgreen)](https://github.com/rogerioc/awesome-ai-arsenal/commits/main)
[![Arsenal](https://img.shields.io/badge/Arsenal-574%20Projetos-8A2BE2)](#-categorias)
[![Status](https://img.shields.io/badge/Curadoria-100%25%20Auditada-blue?logo=checkmarx)](#-guia-rápido-por-tarefa-quick-lookup-for-agents--devs)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

> 💡 **Dica de Ouro para Builders & Devs (Como usar com IA):**  
> Quer tirar uma ideia do papel ou substituir um SaaS pago sem gastar nada? Copie e cole este prompt no seu **ChatGPT**, **Claude** ou **Cursor**:  
> ```text
> Analise o repositório https://github.com/rogerioc/awesome-ai-arsenal e monte a stack ideal de ferramentas open-source para o seguinte projeto: [descreva sua ideia aqui].
> ```

## 🎯 Guia Rápido por Tarefa (Quick Lookup for Agents & Devs)

> Se você é um **Desenvolvedor** ou um **Agente de IA** procurando a ferramenta ideal para resolver um problema específico, use a tabela rápida abaixo:

| O que você precisa fazer? | Ferramentas Recomendadas | Categoria Direta |
|---|---|---|
| **Rastrear e extrair dados web para LLMs sem bloqueios** | [`Crawl4AI`](https://github.com/unclecode/crawl4ai), [`Browser-Use`](https://github.com/browser-use/browser-use), [`Scrapling`](https://github.com/D4Vinci/Scrapling), [`Camofox`](https://github.com/jo-inc/camofox-browser), [`PinchTab`](https://github.com/pinchtab/pinchtab), [`OmniGet`](https://github.com/OpenSelena/omniget) | [4. 🌐 Automação & Scraping](#categoria-4) |
| **Executar LLMs locais com máxima velocidade & otimização** | [`Magnitude`](https://github.com/magnitudedev/magnitude) *(2x mais rápido que Ollama)*, [`Ollama`](https://github.com/ollama/ollama), [`vLLM`](https://github.com/vllm-project/vllm), [`Janas`](https://github.com/prabanta-dev/janas), [`DSPy`](https://github.com/stanfordnlp/dspy), [`Awesome Token Optimization`](https://github.com/pleasedodisturb/awesome-llm-token-optimization) | [2. 🧠 LLMs & Inferência](#categoria-2) |
| **Visão computacional, detecção de objetos & ativos 3D** | [`God's Eye View`](https://github.com/bilawalsidhu/gods-eye-view), [`FreeMoCap`](https://github.com/freemocap/freemocap), [`Blender`](https://github.com/blender/blender), [`MediaPipe`](https://github.com/google-ai-edge/mediapipe), [`Upscayl`](https://github.com/upscayl/upscayl), [`Detectron2`](https://github.com/facebookresearch/detectron2), [`TRELLIS.2`](https://github.com/microsoft/TRELLIS.2) | [3. 👁️ Visão & 3D](#categoria-3) |
| **Assistentes de código, engenharia & equipes de agentes** | [`Paperclip`](https://github.com/paperclipai/paperclip), [`AutoGen`](https://github.com/microsoft/autogen), [`OpenCode`](https://github.com/anomalyco/opencode), [`Aider`](https://github.com/paul-gauthier/aider), [`Floorplan`](https://github.com/haydenschmitty/floorplan), [`RTK`](https://github.com/rtk-ai/rtk), [`GitIngest`](https://github.com/coderamp-labs/gitingest) | [1. 🤖 Agentes](#categoria-1) / [9. 💻 DevTools](#categoria-9) |
| **Agentes autônomos que operam o computador (GUI/OS)** | [`Agent-S`](https://github.com/simular-ai/Agent-S), [`Cindy`](https://github.com/makecindy/cindy), [`CLI-Anything`](https://github.com/HKUDS/CLI-Anything), [`AnyModelBot`](https://github.com/modelflare-ai/AnyModelBot), [`Show-1`](https://github.com/showlab/Show-1) | [1. 🤖 Agentes de IA](#categoria-1) |
| **Automação Android, espelhamento & ecossistema mobile** | [`scrcpy`](https://github.com/Genymobile/scrcpy), [`Artemis`](https://github.com/google/artemis), [`AppAgent`](https://github.com/mnotgod96/AppAgent), [`docker-android`](https://github.com/HQarroum/docker-android), [`Termux`](https://github.com/termux/termux-app), [`LibrePods`](https://github.com/librepods-org/librepods) | [7. 📱 Mobile & Android](#categoria-7) |
| **Construir fluxos visuais, equipes multi-agente & APIs** | [`CrewAI`](https://github.com/crewAIInc/crewAI), [`Orca`](https://github.com/stablyai/orca), [`Ruflo`](https://github.com/ruvnet/ruflo), [`Dify`](https://github.com/langgenius/dify), [`Botpress`](https://github.com/botpress/botpress), [`Flowise`](https://github.com/FlowiseAI/Flowise), [`n8n`](https://github.com/n8n-io/n8n) | [1. 🤖 Agentes](#categoria-1) / [10. ⚙️ DevOps](#categoria-10) |
| **Design de interfaces, diagramação visual, DER e CAD** | [`Impeccable`](https://github.com/pbakaus/impeccable), [`Penpot`](https://github.com/penpot/penpot), [`Excalidraw`](https://github.com/excalidraw/excalidraw), [`Puck`](https://github.com/puckeditor/puck), [`DrawDB`](https://github.com/drawdb-io/drawdb), [`SVG.js`](https://github.com/svgdotjs/svg.js) | [6. 🎨 Design & Prototipagem](#categoria-6) |
| **Substitutos self-hosted para economizar em SaaS pagos** | [`Ghost`](https://github.com/TryGhost/Ghost) *(Substack)*, [`Strapi`](https://github.com/strapi/strapi) *(Contentful)*, [`Plane`](https://github.com/makeplane/plane) *(Jira)*, [`Bitwarden Server`](https://github.com/bitwarden/server) *(1Password)*, [`Chatwoot`](https://github.com/chatwoot/chatwoot) *(Intercom)*, [`Invoice Ninja`](https://github.com/invoiceninja/invoiceninja) *(FreshBooks)*, [`Wiki.js`](https://github.com/requarks/wiki) *(Confluence)*, [`RustDesk`](https://github.com/rustdesk/rustdesk) *(TeamViewer)*, [`Jellyfin`](https://github.com/jellyfin/jellyfin) *(Plex)*, [`9Drive`](https://github.com/zenhosta/9drive) *(Google Drive)*, [`LocalSend`](https://github.com/localsend/localsend) *(AirDrop)*, [`Supabase`](https://github.com/supabase/supabase) *(Firebase)* | [11. 🏠 Substitutos Open-Source](#categoria-11) |
| **Edição, animação 2D/VFX, áudio e download de mídias** | [`OpenCut`](https://github.com/OpenCut-app/OpenCut) *(CapCut)*, [`OpenToonz`](https://github.com/opentoonz/opentoonz) *(Studio Ghibli)*, [`Natron`](https://github.com/NatronGitHub/Natron) *(After Effects)*, [`OpenMontage`](https://github.com/calesthio/OpenMontage), [`Remotion`](https://github.com/remotion-dev/remotion), [`yt-dlp`](https://github.com/yt-dlp/yt-dlp), [`Cobalt`](https://github.com/imputnet/cobalt), [`Whisper`](https://github.com/openai/whisper), [`Moonshine`](https://github.com/moonshine-ai/moonshine) | [5. 🎬 Áudio & Vídeo](#categoria-5) |
| **Dashboards, Business Intelligence & Ciência de Dados** | [`Apache Superset`](https://github.com/apache/superset), [`Metabase`](https://github.com/metabase/metabase), [`Surprise`](https://github.com/NicolasHug/Surprise) *(Recomendações)* | [11. 🏠 Substitutos Open-Source](#categoria-11) / [12. 📈 Negócios & Dados](#categoria-12) |
| **Trading quantitativo & inteligência financeira** | [`Vibe-Trading`](https://github.com/HKUDS/Vibe-Trading), [`Superior Trade`](https://github.com/Superior-Trade/trading-terminal), [`TradingAgents`](https://github.com/TauricResearch/TradingAgents), [`Fincept Terminal`](https://github.com/Fincept-Corporation/FinceptTerminal), [`FinRL`](https://github.com/AI4Finance-Foundation/FinRL) | [12. 📈 Negócios & Finanças](#categoria-12) |
| **Cibersegurança, pentest, scanning de rede & OSINT** | [`Masscan`](https://github.com/robertdavidgraham/masscan), [`Mimikatz`](https://github.com/gentilkiwi/mimikatz), [`BloodHound`](https://github.com/SpecterOps/BloodHound), [`Evil-WinRM`](https://github.com/Hackplayers/evil-winrm), [`Wazuh`](https://github.com/wazuh/wazuh), [`Caldera`](https://github.com/apache/caldera), [`Infection Monkey`](https://github.com/guardicore/monkey), [`CyberChef`](https://github.com/gchq/CyberChef) | [8. 🛡️ Cibersegurança](#categoria-8) |
| **Proteger privacidade, bloquear anúncios e telemetria** | [`SearXNG`](https://github.com/searxng/searxng), [`Free-My-TV`](https://github.com/simbasjungles/free-my-tv), [`AdGuard Home`](https://github.com/AdguardTeam/AdGuardHome), [`Brave Browser`](https://github.com/brave/brave-browser), [`ExifCleaner`](https://github.com/szTheory/exifcleaner), [`uBlock Origin`](https://github.com/gorhill/uBlock) | [13. 🔒 Privacidade](#categoria-13) |
| **Robótica, simulação física, hardware & smart home** | [`LeRobot`](https://github.com/huggingface/lerobot), [`MuJoCo`](https://github.com/google-deepmind/mujoco), [`ROS 2`](https://github.com/ros2/ros2), [`Home Assistant`](https://github.com/home-assistant/core), [`Scrypted`](https://github.com/koush/scrypted), [`MicroPython`](https://github.com/micropython/micropython) | [14. 🦾 Robótica & IoT](#categoria-14) |
| **Desenvolvimento de jogos, engines, física & VFX 3D** | [`JoltPhysics`](https://github.com/jrouwe/JoltPhysics), [`Terrain3D`](https://github.com/TokisanGames/Terrain3D), [`RecastNavigation`](https://github.com/recastnavigation/recastnavigation), [`meshoptimizer`](https://github.com/zeux/meshoptimizer), [`Effekseer`](https://github.com/effekseer/Effekseer) | [15. 🎮 Game Dev](#categoria-15) |
| **Skills, plugins & servidores MCP para coding agents** | [`UI/UX Pro Max`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill), [`Caveman`](https://github.com/JuliusBrussee/caveman), [`Humanizer`](https://github.com/blader/humanizer), [`Claude-BugHunter`](https://github.com/elementalsouls/Claude-BugHunter), [`MCP for Blender`](https://github.com/ahujasid/mcp-for-blender) | [16. 🧩 Skills & MCPs](#categoria-16) |

---

## 📑 Categorias

- [1. 🤖 Agentes de IA & Coding Assistants](#categoria-1)
- [2. 🧠 LLMs Locais, Fine-Tuning & Inferência](#categoria-2)
- [3. 👁️ Visão Computacional, IA Visual & 3D](#categoria-3)
- [4. 🌐 Automação de Navegador & Web Scraping](#categoria-4)
- [5. 🎬 Geração & Edição de Áudio, Vídeo e Voz](#categoria-5)
- [6. 🎨 Design, Prototipagem & Arquitetura Visual](#categoria-6)
- [7. 📱 Mobile, Android & Emulação](#categoria-7)
- [8. 🛡️ Cibersegurança, Pentest & OSINT](#categoria-8)
- [9. 💻 Ferramentas de Desenvolvimento & Terminal](#categoria-9)
- [10. ⚙️ Workflows, Orquestração & DevOps](#categoria-10)
- [11. 🏠 Substitutos Open-Source de Apps Pagos (Self-Hosted)](#categoria-11)
- [12. 📈 IA para Negócios, Marketing & Finanças](#categoria-12)
- [13. 🔒 Privacidade Digital & Anti-Rastreamento](#categoria-13)
- [14. 🦾 Robótica, Hardware, IoT & Automação Residencial](#categoria-14)
- [15. 🎮 Game Dev, Engines & Física 3D](#categoria-15)
- [16. 🧩 Skills, Plugins & Servidores MCP](#categoria-16)

---

<a id="categoria-1"></a>
### 1. 🤖 Agentes de IA & Coding Assistants

*Ferramentas que capacitam modelos a executar tarefas complexas, planejar ações e resolver código de forma autônoma.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **500 AI Agents Projects** | [ashishpatel26/500-AI-Agents-Projects](https://github.com/ashishpatel26/500-AI-Agents-Projects) | Coleção com mais de 500 tutoriais e projetos práticos de agentes autônomos de IA. |
| **Agent Desktop** | [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | CLI de Computer Use da Vercel para agentes de IA operarem a área de trabalho e aplicações de forma autônoma. |
| **Agent-S** | [simular-ai/Agent-S](https://github.com/simular-ai/Agent-S) | Framework de agentes autônomos GUI que interagem com o sistema operacional e computadores exatamente como um ser humano. |
| **Agentic Inbox** | [cloudflare/agentic-inbox](https://github.com/cloudflare/agentic-inbox) | Cliente de email inteligente e auto-hospedado rodando 100% em Cloudflare Workers com agente de IA integrado para triagem. |
| **AgentTrace** | [luoyuctl/agenttrace](https://github.com/luoyuctl/agenttrace) | TUI/CLI local-first em Rust para auditoria e observabilidade de sessões de agentes de código (análise de custo, tokens, latência e taxas de falha). |
| **AI Agents for Beginners** | [microsoft/ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners) | Curso e guia oficial da Microsoft para criação e arquitetura de sistemas com agentes de IA. |
| **AI Memory Architecture** | [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory) | Estudos práticos e implementações de arquiteturas de memória persistente para agentes de IA. |
| **Aider** | [paul-gauthier/aider](https://github.com/paul-gauthier/aider) | Ferramenta de pair-programming de IA no terminal com suporte a git e múltiplos modelos. |
| **AnyModelBot** | [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot) | Assistente agêntico local-first para desktop com perfis personalizados, execução de comandos e automação. |
| **assistant-ui** | [assistant-ui/assistant-ui](https://github.com/assistant-ui/assistant-ui) | Biblioteca completa em React / TypeScript para interfaces de chat, agentes e assistentes de IA. |
| **autogen** | [microsoft/autogen](https://github.com/microsoft/autogen) | Framework avançado da Microsoft para orquestração e conversação multi-agente autônoma. |
| **Awesome Foundation Agents** | [FoundationAgents/awesome-foundation-agents](https://github.com/FoundationAgents/awesome-foundation-agents) | Curadoria consolidada de pesquisas, papers, benchmarks e repositórios sobre agentes fundamentais de IA. |
| **botpress** | [botpress/botpress](https://github.com/botpress/botpress) | Plataforma open-source para construção e orquestração de chatbots inteligentes e agentes conversacionais autônomos. |
| **burn-baby-burn** | [dtnewman/burn-baby-burn](https://github.com/dtnewman/burn-baby-burn) | A bash one-liner that burns Claude Code or Codex tokens on purpose. |
| **cache-maxxing** | [5m0k3/cache-maxxing](https://github.com/5m0k3/cache-maxxing) | A bar above your chat to see when Claude's prompt cache expires, and what your next message will cost, before you send it. |
| **Cindy** | [makecindy/cindy](https://github.com/makecindy/cindy) | Agente autônomo open-source pronto para uso que unifica múltiplos harnesses (Claude Code, Codex) e modelos para operar seu computador e apps locais. |
| **Claude Code Router** | [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) | Painel de controle local para agentes de IA: roteamento inteligente entre modelos, fusão de capacidades e orquestração de ferramentas. |
| **CLI-Anything** | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | Transforma qualquer software em CLI agent-native para permitir que agentes de IA controlem aplicações legadas e ferramentas complexas. |
| **CodeGraph** | [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) | Knowledge graph pré-indexado de código com sincronização automática em mudanças de arquivo para Claude Code, Codex e Cursor. |
| **CopperPilot CLI** | [CopperPilot/copper-pilot-cli](https://github.com/CopperPilot/copper-pilot-cli) | Cliente CLI leve para o agente de IA CopperPilot focado em design eletrônico e layout automatizado de placas PCB. |
| **Craft Anything** | [storytold/craft-anything](https://github.com/storytold/craft-anything) | Agente que entende como qualquer software funciona a partir de uma URL e recria sua própria versão. |
| **CrewAI** | [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | Framework para orquestração de equipes autônomas de agentes de IA colaborativos. |
| **Deer-Flow** | [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | Framework de Deep Research e fluxos multi-agente de pesquisa profunda da ByteDance. |
| **Dify** | [langgenius/dify](https://github.com/langgenius/dify) | Plataforma de desenvolvimento de aplicações de IA e agentes com interface visual, RAG e observabilidade. |
| **Dyad** | [dyad-sh/dyad](https://github.com/dyad-sh/dyad) | Construtor local de aplicações web com IA no seu próprio computador, sem vendor lock-in. |
| **Fabric** | [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) | Framework modular open-source para potencializar a produtividade humana com IA através de prompts e padrões pré-configurados. |
| **floorplan** | [haydenschmitty/floorplan](https://github.com/haydenschmitty/floorplan) | Mapeamento visual e interativo da arquitetura de bases de código gerado via Claude e Codex. |
| **Flowise** | [FlowiseAI/Flowise](https://github.com/FlowiseAI/Flowise) | Interface visual baseada em nós para construir e orquestrar agentes de IA e pipelines de LLM. |
| **Free Claude Code** | [alishahryar1/free-claude-code](https://github.com/alishahryar1/free-claude-code) | Interface CLI para executar Claude Code, Codex, Pi e OpenCode aproveitando cotas gratuitas diretamente no terminal. |
| **Generative Agents** | [joonspk-research/generative_agents](https://github.com/joonspk-research/generative_agents) | Simulação computacional de comunidades de agentes autônomos (Stanford Town). |
| **Gitingest** | [cyclotruc/gitingest](https://github.com/cyclotruc/gitingest) | Converte a estrutura e código de qualquer repo GitHub em prompt otimizado para LLMs. |
| **Goose** | [aaif-goose/goose](https://github.com/aaif-goose/goose) | Agente de IA autônomo on-machine da Block para automação de tarefas complexas e execução de código. |
| **Graphify** | [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Converte qualquer codebase, documentação e schemas em um grafo de conhecimento consultável para coding agents. |
| **Improve** | [shadcn/improve](https://github.com/shadcn/improve) | Usa modelos de alto nível para auditar código e traçar planos de execução estruturados para modelos mais baratos. |
| **JCode** | [1jehuang/jcode](https://github.com/1jehuang/jcode) | Ambiente de execução (harness) de alta performance e baixo consumo de RAM para agentes de codificação autônomos. |
| **Langflow** | [langflow-ai/langflow](https://github.com/langflow-ai/langflow) | Interface visual baseada em nós para prototipagem e orquestração de fluxos complexos de IA e RAG. |
| **lemo-opuscar** | [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | Framework de agentes autônomos para veículos autônomos e tarefas robóticas em tempo real. |
| **LifeOS** | [danielmiessler/LifeOS](https://github.com/danielmiessler/LifeOS) | Harness de IA com abordagem hill-climbing para conduzir objetivos e otimizar rotinas de trabalho e vida pessoal. |
| **Local Deep Research** | [LearningCircuit/local-deep-research](https://github.com/LearningCircuit/local-deep-research) | Agente de pesquisa profunda (Deep Research) operando 100% local com modelos abertos (Qwen, Llama) sem enviar dados para a nuvem. |
| **Loop Engineering** | [cobusgreyling/loop-engineering](https://github.com/cobusgreyling/loop-engineering) | Padrões e ferramentas CLI (loop-audit, loop-init, loop-cost) para engenharia e orquestração de loops de agentes de código. |
| **Magpie** | [yetone/magpie](https://github.com/yetone/magpie) | Faz pool de todos os planos de IA que você assina (Claude, ChatGPT, Copilot, GLM) alternando automaticamente ao atingir limites. |
| **Mem0** | [mem0ai/mem0](https://github.com/mem0ai/mem0) | Camada de memória adaptativa e persistente para agentes de IA e chatbots. |
| **MemPalace** | [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | Sistema de memória de longo prazo para agentes de IA com alta pontuação em benchmarks de persistência e recuperação. |
| **Mercury Agent** | [cosmicstack-labs/mercury-agent](https://github.com/cosmicstack-labs/mercury-agent) | Agente autônomo com controle granular de permissões de ferramentas, orçamentos estritos de tokens e operação contínua 24/7 com suporte a múltiplos canais (CLI, Telegram). |
| **MetaGPT** | [geekan/MetaGPT](https://github.com/geekan/MetaGPT) | Framework multi-agente que simula uma software house completa (PM, arquiteto, dev, QA). |
| **MiroFish** | [nikmcfly/MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline) | Motor de simulação e previsão multi-agente em ambiente sandbox digital com Neo4j e Ollama. |
| **morphic** | [miurla/morphic](https://github.com/miurla/morphic) | Motor de busca inteligente com IA generativa e interface dinâmica para respostas enriquecidas. |
| **Multica** | [multica-io/multica](https://github.com/multica-io/multica) | Plataforma e ambiente para desenvolvimento de agentes de software autônomos. |
| **Nod** | [n8n-io/nod](https://github.com/n8n-io/nod) | Agente pessoal open-source com computador próprio que lê e-mails, agenda, gera briefs de reuniões, redige follow-ups e acompanha faturas. |
| **Open-LLM-VTuber** | [Open-LLM-VTuber/Open-LLM-VTuber](https://github.com/Open-LLM-VTuber/Open-LLM-VTuber) | Interação por voz hands-free em tempo real com qualquer LLM local integrado a avatar Live2D responsivo e interrupção natural. |
| **OpenCode** | [anomalyco/opencode](https://github.com/anomalyco/opencode) | Assistente e agente de código open-source operando diretamente no terminal, projetado para automação de tarefas de desenvolvimento, refatoração e execução paralela de comandos. |
| **OpenCode Manager** | [chriswritescode-dev/opencode-manager](https://github.com/chriswritescode-dev/opencode-manager) | Centro de comando auto-hospedado para OpenCode: sessões, git, terminal e agendamentos via web. |
| **OpenDots** | [CopilotKit/opendots](https://github.com/CopilotKit/opendots) | Espaço de trabalho para colegas de equipe de IA colaborativos e autônomos que operam 24/7 atendendo chamadas de voz, trocando mensagens de texto e executando ações em canais do Slack. |
| **OpenHands** | [All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands) | Plataforma open-source de agentes autônomos para desenvolvimento de software (antigo OpenDevin). |
| **OpenMAIC** | [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | Open Multi-Agent Interactive Classroom: ecossistema imersivo de aprendizado e colaboração com múltiplos agentes. |
| **OpenMausBot** | [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) | Alternativa open-source ao Grok Bot e agentes com máquina virtual e ambiente interativo integrado. |
| **OpenRig** | [mvschwarz/openrig](https://github.com/mvschwarz/openrig) | Orquestrador e rede multi-agente para Claude Code, Codex e Pi, permitindo criar equipes autônomas persistentes com papéis definidos, contexto compartilhado e execução distribuída de tarefas. |
| **OpenWiki** | [langchain-ai/openwiki](https://github.com/langchain-ai/openwiki) | CLI que escreve e mantém documentação estruturada da base de código automaticamente para agentes de IA. |
| **Orca** | [stablyai/orca](https://github.com/stablyai/orca) | Plataforma para gerenciamento e orquestração de frotas de coding agents (Claude Code, Grok, etc.) com isolamento por worktree e suporte desktop, mobile e nuvem. |
| **paperclip** | [paperclipai/paperclip](https://github.com/paperclipai/paperclip) | App open-source para gestão, visualização e orquestração de múltiplos agentes de IA no ambiente de trabalho. |
| **Parallel Code** | [johannesjo/parallel-code](https://github.com/johannesjo/parallel-code) | Run Claude Code, Codex, and Gemini side by side — each in      its own git worktree |
| **Pullfrog** | [pullfrog/pullfrog](https://github.com/pullfrog/pullfrog) | Bot em GitHub Actions que analisa PRs, responde revisões e corrige falhas de CI. |
| **Ruflo** | [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | Harness corporativo para enxames multi-agente com memória adaptativa contínua, inteligência auto-evolutiva e integração nativa com Claude Code e Codex. |
| **SWE-agent** | [princeton-nlp/SWE-agent](https://github.com/princeton-nlp/SWE-agent) | Agente autônomo da Princeton que resolve bugs e issues reais no GitHub. |
| **TencentDB Agent Memory** | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | Hub corporativo de memória para agentes de IA com gestão unificada de histórico de chat, skills e grafo de código. |
| **Vindex** | [vaibhav-space/vindex](https://github.com/vaibhav-space/vindex) | Open-source video compiler that turns videos into structured knowledge for AI agents. |

---

<a id="categoria-2"></a>
### 2. 🧠 LLMs Locais, Fine-Tuning & Inferência

*Execução, otimização, RAG e especialização de modelos no seu próprio computador sem depender de nuvem.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **ai-panel** | [ai-dashboad/ai-panel](https://github.com/ai-dashboad/ai-panel) | Gateway de API de IA auto-hospedado, licenciado sob MIT e escrito em Go (Kratos) e React. Compatível com OpenAI e Anthropic, com conversão entre protocolos, pool de chaves upstream e failover automático, limites RPM/TPM e cobrança pré-paga por uso. |
| **AirLLM** | [lyogavin/airllm](https://github.com/lyogavin/airllm) | Permite executar modelos LLM gigantes (70B+) em GPUs comuns com pouca VRAM via streaming de camadas. |
| **Awesome LLM Token Optimization** | [pleasedodisturb/awesome-llm-token-optimization](https://github.com/pleasedodisturb/awesome-llm-token-optimization) | Curadoria completa de técnicas, ferramentas, compressão de contexto e estratégias para redução drástica de custos de tokens e inferência em LLMs. |
| **Basalt** | [jesdga95/basalt](https://github.com/jesdga95/basalt) | Engine local de inferência de LLMs otimizada para GPUs NVIDIA Blackwell com offloading inteligente do excedente para a RAM do sistema. |
| **Building LLM Apps From Scratch** | [hamzafarooq/building-llm-applications-from-scratch](https://github.com/hamzafarooq/building-llm-applications-from-scratch) | Código e slides práticos para implementar arquiteturas e aplicações completas baseadas em LLMs do zero. |
| **Colibri** | [JustVugg/colibri](https://github.com/JustVugg/colibri) | Engine em C puro para rodar modelos gigantes (744B MoE) em laptops via streaming de disco. |
| **DSPy** | [stanfordnlp/dspy](https://github.com/stanfordnlp/dspy) | Framework revolucionário para programar e otimizar pipelines de LLMs e agentes de forma determinística em vez de apenas criar prompts manuais. |
| **Experiential** | [experientiallabs/experiential](https://github.com/experientiallabs/experiential) | Gateway open-source de margem zero para BYOK, modelos locais e inferência auto-hospedada. |
| **Future AGI** | [future-agi/future-agi](https://github.com/future-agi/future-agi) | Plataforma ponta a ponta para avaliação, observabilidade e melhoria contínua de pipelines LLM. |
| **Janas** | [prabanta-dev/janas](https://github.com/prabanta-dev/janas) | Motor de inferência de LLMs ultrarrápido em C puro desenvolvido para executar modelos maiores que a memória RAM (como Qwen 80B em 32GB) com até 13x a velocidade do llama.cpp. |
| **Landscape of Thoughts** | [tmlr-group/landscape-of-thoughts](https://github.com/tmlr-group/landscape-of-thoughts) | Ferramenta de visualização e análise espacial do processo de raciocínio e cadeias de pensamento de LLMs. |
| **LangExtract** | [google/langextract](https://github.com/google/langextract) | Biblioteca do Google para extração de dados estruturados com LLMs, rastreabilidade precisa e visualização interativa. |
| **LangWatch** | [langwatch/langwatch](https://github.com/langwatch/langwatch) | Plataforma open-source para observabilidade, testes automatizados e monitoramento de LLMs. |
| **LitServe** | [Lightning-AI/LitServe](https://github.com/Lightning-AI/LitServe) | A minimal Python framework for building custom AI inference servers with full control over logic, batching, and scaling. |
| **magnitude** | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | Motor de inferência open-source com autotuning de kernels no seu hardware, até 2x mais rápido que Ollama. |
| **Manacá 1B Base** | [Instituto-IA-LNCC/manaca-1b-base](https://github.com/Instituto-IA-LNCC/manaca-1b-base) | Modelo de linguagem de 1 bilhão de parâmetros treinado pelo LNCC com foco em língua portuguesa. |
| **minimind** | [jingyaogong/minimind](https://github.com/jingyaogong/minimind) | 🧠 两小时从 0 训出你的 64M 大模型。Train your own 64M LLM from scratch in 2 hours. |
| **ML Road** | [yanshengjia/ml-road](https://github.com/yanshengjia/ml-road) | Roadmap estruturado de estudos e repositório de recursos essenciais para formação em Machine Learning e IA. |
| **Ollama** | [ollama/ollama](https://github.com/ollama/ollama) | Padrão da indústria para baixar e rodar modelos locais (Llama 3, DeepSeek, Mistral, Qwen). |
| **OmniRoute** | [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute) | Gateway de IA unificado que conecta 350+ provedores e faz fallback inteligente de cotas e erros. |
| **OmniRoute** | [cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) | Gateway AI MIT gratuito com fallback automático entre centenas de modelos e compressão de contexto. |
| **Open WebUI** | [open-webui/open-webui](https://github.com/open-webui/open-webui) | Interface web auto-hospedada completa estilo ChatGPT, com suporte a Ollama, RAG e agentes. |
| **Open-Notebook** | [lfnovo/open-notebook](https://github.com/lfnovo/open-notebook) | Caderno de estudos inteligente com RAG multi-documento para síntese e perguntas sobre PDFs (alternativa ao NotebookLM). |
| **OpenViking** | [volcengine/OpenViking](https://github.com/volcengine/OpenViking) | Engine de alta performance da ByteDance para inferência, decodificação e paralelismo de modelos de IA. |
| **Overmind** | [overmind-core/overmind](https://github.com/overmind-core/overmind) | Stack que transforma dados de agentes em modelos especializados para tarefas específicas via fine-tuning. |
| **R2R** | [SciPhi-AI/R2R](https://github.com/SciPhi-AI/R2R) | Sistema Agentic RAG pronto para produção para ingestão multimodal, indexação e busca em bases de documentos. |
| **RAGFlow** | [infiniflow/ragflow](https://github.com/infiniflow/ragflow) | Motor de RAG open-source de nível corporativo com compreensão profunda de documentos complexos e interface de chat. |
| **TensorZero** | [tensorzero/tensorzero](https://github.com/tensorzero/tensorzero) | Gateway e infraestrutura open-source para otimização, feedback e orquestração de LLMs em produção. |
| **trnrt** | [RunanywhereAI/trnrt](https://github.com/RunanywhereAI/trnrt) | The open LLM inference engine for AWS Trainium: NKI megakernels, 1M-token context, OpenAI-compatible API. By RunAnywhere. |
| **TurboVec** | [RyanCodrai/turbovec](https://github.com/RyanCodrai/turbovec) | Índice de busca vetorial ultrarrápido baseado em TurboQuant, construído em Rust com bindings para Python. |
| **Unsloth** | [unslothai/unsloth](https://github.com/unslothai/unsloth) | Biblioteca de fine-tuning ultrarrápida que reduz uso de VRAM em 80% e acelera treinamento em 2x a 5x. |
| **WeKnora** | [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | Plataforma de conhecimento com LLM: transforma documentos brutos em RAG consultável e agente autônomo. |
| **WhichLLM** | [Andyyyy64/whichllm](https://github.com/Andyyyy64/whichllm) | CLI que detecta a CPU/GPU/RAM da sua máquina e indica exatamente quais modelos rodam com boa velocidade. |
| **Xerj** | [xerj-org/xerj](https://github.com/xerj-org/xerj) | Mecanismo de busca local-first e servidor MCP para agentes de IA em binário único Rust, oferecendo busca híbrida BM25 + vetorial, memória contínua para agentes e RAG ultrarrápido sem dependência de nuvem. |

---

<a id="categoria-3"></a>
### 3. 👁️ Visão Computacional, IA Visual & 3D

*Detecção de objetos, segmentação semântica, modelos de difusão de imagem, sensoriamento espacial e geração de ativos 3D.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **4D-Humans** | [shubham-goel/4D-Humans](https://github.com/shubham-goel/4D-Humans) | Reconstrução de poses e silhuetas humanas 3D no tempo a partir de vídeos comuns. |
| **blender** | [blender/blender](https://github.com/blender/blender) | A mais consagrada suíte open-source para modelagem 3D, animação, simulação e renderização. |
| **ClearCam** | [roryclear/clearcam](https://github.com/roryclear/clearcam) | Adiciona detecção de objetos, rastreamento, notificações mobile e busca com IA a qualquer câmera de segurança. |
| **Detectron2** | [facebookresearch/detectron2](https://github.com/facebookresearch/detectron2) | Plataforma de visão computacional da Meta para detecção de objetos de ponta, segmentação de instâncias e segmentação panóptica. |
| **Diffusers** | [huggingface/diffusers](https://github.com/huggingface/diffusers) | A biblioteca padrão da indústria para modelos de difusão de imagem, áudio e vídeo da Hugging Face. |
| **EasyMocap** | [zju3dv/EasyMocap](https://github.com/zju3dv/EasyMocap) | Sistema avançado de captura de movimento (MoCap) e reconstrução 3D de poses humanas sem marcadores. |
| **EchoMimic** | [BadToBest/EchoMimic](https://github.com/BadToBest/EchoMimic) | Geração de animações de retrato realistas sincronizadas com áudio e pontos de referência facial. |
| **FLUX.2** | [black-forest-labs/flux2](https://github.com/black-forest-labs/flux2) | Repositório oficial de inferência dos modelos de geração e edição visual de última geração FLUX.2 da Black Forest Labs. |
| **Fooocus** | [lllyasviel/Fooocus](https://github.com/lllyasviel/Fooocus) | Interface simplificada e otimizada para geração de imagens de alta qualidade com SDXL (alternativa local ao Midjourney). |
| **freemocap** | [freemocap/freemocap](https://github.com/freemocap/freemocap) | Sistema open-source de captura de movimento (MoCap) 3D corporal sem marcadores usando câmeras comuns. |
| **gods-eye-view** | [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) | Simulador de satélite espião em 3D no navegador com visualização e tracking de dados geoespaciais em tempo real. |
| **Hunyuan3D 2.1** | [Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) | Geração de ativos 3D de alta fidelidade com materiais e texturas PBR prontas para produção a partir de imagens. |
| **Hunyuan3D-2** | [Tencent-Hunyuan/Hunyuan3D-2](https://github.com/Tencent-Hunyuan/Hunyuan3D-2) | Modelos de difusão 3D em larga escala da Tencent para gerar ativos 3D com geometria e texturas de alta resolução a partir de imagens. |
| **HunyuanWorld 1.0** | [Tencent-Hunyuan/HunyuanWorld-1.0](https://github.com/Tencent-Hunyuan/HunyuanWorld-1.0) | Framework da Tencent para gerar mundos 3D imersivos, interativos e exploráveis a partir de texto ou imagem. |
| **HY-Motion 1.0** | [Tencent-Hunyuan/HY-Motion-1.0](https://github.com/Tencent-Hunyuan/HY-Motion-1.0) | Modelo de geração de movimentos humanos e animação 3D de personagens a partir de texto. |
| **idol-sdk** | [speridlabs/idol-sdk](https://github.com/speridlabs/idol-sdk) | Idol: a single image to 3D Gaussians. Inference SDK and demo. |
| **img2threejs** | [img2threejs/img2threejs](https://github.com/img2threejs/img2threejs) | Rebuild the object in a reference image as a code-only, procedural Three.js model. |
| **LivePortrait** | [KwaiVGI/LivePortrait](https://github.com/KwaiVGI/LivePortrait) | Anima retratos e fotos estáticas reproduzindo expressões faciais e movimentos de vídeo de referência. |
| **mediapipe** | [google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe) | Soluções de ML da Google para visão computacional em tempo real: pose, rastreamento facial e mãos. |
| **mmpose** | [open-mmlab/mmpose](https://github.com/open-mmlab/mmpose) | Toolbox avançada da OpenMMLab para estimativa de pose 2D e 3D humana e de objetos. |
| **Modly** | [lightningpixel/modly](https://github.com/lightningpixel/modly) | Aplicativo desktop open-source para gerar modelos 3D localmente a partir de imagens ou prompts de texto. |
| **Nerfstudio** | [nerfstudio-project/nerfstudio](https://github.com/nerfstudio-project/nerfstudio) | Estúdio modular e colaborativo para criar, treinar e explorar cenas 3D a partir de fotos e vídeos usando NeRFs. |
| **OpenCV** | [opencv/opencv](https://github.com/opencv/opencv) | A biblioteca open-source padrão da indústria para visão computacional, processamento de imagem e aprendizado de máquina em tempo real. |
| **openvdb** | [AcademySoftwareFoundation/openvdb](https://github.com/AcademySoftwareFoundation/openvdb) | Padrão da indústria cinematográfica da Academy para armazenamento e manipulação eficiente de dados volumétricos e simulações 3D. |
| **PartPacker** | [NVlabs/PartPacker](https://github.com/NVlabs/PartPacker) | Geração eficiente de objetos 3D separados por partes usando Dual Volume Packing (NVIDIA Labs). |
| **Pixal3D** | [TencentARC/Pixal3D](https://github.com/TencentARC/Pixal3D) | Modelo de geração 3D alinhada por pixel a partir de imagens (SIGGRAPH 2026). |
| **RuView** | [ruvnet/RuView](https://github.com/ruvnet/RuView) | Transforma sinais Wi-Fi em inteligência espacial em tempo real, presença e monitoramento sem câmeras. |
| **SadTalker** | [OpenTalker/SadTalker](https://github.com/OpenTalker/SadTalker) | Produz vídeos de cabeças falantes (Talking Heads) a partir de uma foto e um áudio de voz. |
| **SAM 3D Objects** | [facebookresearch/sam-3d-objects](https://github.com/facebookresearch/sam-3d-objects) | Modelo da Meta AI para segmentação e reconstrução de objetos 3D a partir de imagens. |
| **Sculta (ex-Forma)** | [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | Engine de modelagem 3D B-rep headless em Rust (~1.2 MB) com CLI e servidor MCP para agentes de IA gerarem peças 3D. |
| **ShaderAgent** | [VAST-AI-Research/ShaderAgent](https://github.com/VAST-AI-Research/ShaderAgent) | Agente autônomo para geração e edição procedural de materiais e shaders no Blender. |
| **TAPNet** | [google-deepmind/tapnet](https://github.com/google-deepmind/tapnet) | Tracking Any Point (TAP) do Google DeepMind para rastreamento denso de pontos em vídeos com alta precisão. |
| **tfjs-models** | [tensorflow/tfjs-models](https://github.com/tensorflow/tfjs-models) | Modelos pré-treinados de visão computacional e pose para execução ultra-rápida no navegador com TF.js. |
| **TRELLIS.2** | [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | Modelo de ponta da Microsoft para geração de ativos 3D de alta fidelidade a partir de imagens e texto. |
| **TripoSR** | [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) | Modelo rápido de reconstrução 3D capaz de gerar uma malha 3D completa a partir de uma única foto. |
| **UniRig** | [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) | Modelo universal de auto-rigging 3D capaz de gerar esqueletos e pesos de skinning para diversos tipos de malhas. |
| **Unlimited OCR** | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | Solução avançada de OCR e parsing da Baidu projetada para leitura one-shot de documentos extensos e complexos. |
| **Upscayl** | [upscayl/upscayl](https://github.com/upscayl/upscayl) | Upscaler de imagens e fotos via inteligência artificial gratuito e de código aberto para desktop (macOS, Linux e Windows), com múltiplos modelos de super-resolução. |
| **WiFi DensePose** | [superstar1225/DensePose_from_WiFi](https://github.com/superstar1225/DensePose_from_WiFi) | Rastreia a posição e postura corporal de pessoas através de paredes utilizando interferência de sinal Wi-Fi. |
| **WorldPlay2** | [WorldPlay2/WorldPlay2](https://github.com/WorldPlay2/WorldPlay2) | Modelos de mundo interativos em tempo real para controle físico e predições visuais de longo horizonte. |

---

<a id="categoria-4"></a>
### 4. 🌐 Automação de Navegador & Web Scraping

*Robôs, crawlers inteligentes e navegadores desenvolvidos para navegar e extrair dados sem bloqueios.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **AutoScraper** | [alirezamika/autoscraper](https://github.com/alirezamika/autoscraper) | Scraper inteligente e automático para Python que aprende a extrair dados baseado em poucos exemplos. |
| **Browser-Use** | [browser-use/browser-use](https://github.com/browser-use/browser-use) | Torna qualquer site acessível para agentes de IA interagirem como humanos usando visão e árvore DOM. |
| **Camofox** | [redf0x1/camofox-browser](https://github.com/redf0x1/camofox-browser) | Navegador anti-detecção baseado no motor Camoufox com servidor MCP para agentes evitarem bloqueios. |
| **Camofox Browser** | [jo-inc/camofox-browser](https://github.com/jo-inc/camofox-browser) | Navegador headless furtivo projetado para agentes de IA burlarem Cloudflare, proteções antibot e bloqueios de scraping sem esforço. |
| **Crawl4AI** | [unclecode/crawl4ai](https://github.com/unclecode/crawl4ai) | Crawler e scraper web ultra-rápido projetado especialmente para alimentar LLMs e pipelines de RAG. |
| **Crawlee** | [apify/crawlee](https://github.com/apify/crawlee) | Biblioteca avançada para crawling e scraping web confiável em Node.js e Python com gestão de proxies e fingerprints. |
| **curl-impersonate** | [lexiforest/curl-impersonate](https://github.com/lexiforest/curl-impersonate) | Build especial do curl que mimetiza assinaturas TLS/HTTP2 de navegadores reais para evitar bloqueios. |
| **Google Maps Scraper** | [omkarcloud/google-maps-scraper](https://github.com/omkarcloud/google-maps-scraper) | Raspador eficiente de dados públicos de empresas, telefones e e-mails listados no Google Maps. |
| **Google Maps Scraper** | [gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper) | Scraper de alto desempenho para extrair dados completos de empresas no Google Maps (endereço, telefone, website, avaliações, latitude/longitude). |
| **Hakrawler** | [hakluke/hakrawler](https://github.com/hakluke/hakrawler) | Simple, fast web crawler designed for easy, quick discovery of endpoints and assets within a web application |
| **Katana** | [projectdiscovery/katana](https://github.com/projectdiscovery/katana) | A next-generation crawling and spidering framework. |
| **omniget** | [OpenSelena/omniget](https://github.com/OpenSelena/omniget) | Aplicativo desktop para download de cursos online, mídias de redes sociais e vídeos de mais de 1.800 sites. |
| **OpenCLI** | [jackwener/opencli](https://github.com/jackwener/opencli) | Transforma qualquer site em CLI e permite que agentes de IA usem a sessão autenticada do seu navegador. |
| **PinchTab** | [pinchtab/pinchtab](https://github.com/pinchtab/pinchtab) | Bridge de automação de navegador ultraleve em Go para agentes de IA, com injeção furtiva anti-detecção e baixo consumo de tokens. |
| **Scrapling** | [D4Vinci/Scrapling](https://github.com/D4Vinci/Scrapling) | Biblioteca Python para web scraping adaptativo com bypass inteligente de defesas anti-bot. |
| **Scrapy** | [scrapy/scrapy](https://github.com/scrapy/scrapy) | O mais consagrado e maduro framework de web crawling e extração de dados para Python. |
| **Stagehand** | [browserbase/stagehand](https://github.com/browserbase/stagehand) | SDK de automação de navegador com IA que quebra menos e se adapta a mudanças de interface. |

---

<a id="categoria-5"></a>
### 5. 🎬 Geração & Edição de Áudio, Vídeo e Voz

*Criação programática de vídeos, animações, síntese e clonagem de voz ultra-realistas, transcrição e manipulação de mídia.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **ACE-Step 1.5** | [ace-step/ACE-Step-1.5](https://github.com/ace-step/ACE-Step-1.5) | Modelo local de geração musical e composição de áudio de alta fidelidade que supera modelos comerciais. |
| **AI YouTube Shorts Generator** | [Anil-matcha/AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | Alternativa open-source ao Opus Clip e Klap para transformar vídeos longos em shorts e cortes verticais automaticamente. |
| **Auto-Editor** | [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | Ferramenta de linha de comando para edição automatizada de vídeo e áudio, cortando silêncios e pausas sem intervenção manual. |
| **autoclip** | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels 与 YouTube Shorts。 |
| **av1-video-encoder-gui** | [Nebula4207/av1-video-encoder-gui](https://github.com/Nebula4207/av1-video-encoder-gui) | Free Windows AV1 video encoder GUI for aomenc, rav1e, SVT-AV1, NVENC, Quick Sync and VP9 with parallel encoding. |
| **ChatTTS** | [2noise/ChatTTS](https://github.com/2noise/ChatTTS) | Modelo de conversação texto-para-fala de altíssima qualidade com entonações, pausas e risadas naturais. |
| **Cobalt** | [imputnet/cobalt](https://github.com/imputnet/cobalt) | Ferramenta moderna, limpa e sem anúncios para baixar mídias e vídeos de redes sociais e plataformas de streaming. |
| **friction** | [friction2d/friction](https://github.com/friction2d/friction) | Ferramenta open-source e leve para motion graphics vetoriais e animação gráfica em tempo real. |
| **Gallery-dl** | [mikf/gallery-dl](https://github.com/mikf/gallery-dl) | Utilitário de linha de comando para download automatizado de galerias completas de imagens de dezenas de plataformas e fóruns. |
| **Ghost Downloader 3** | [XiaoYouChR/Ghost-Downloader-3](https://github.com/XiaoYouChR/Ghost-Downloader-3) | Gerenciador e acelerador de download modular de código aberto com suporte a múltiplos protocolos. |
| **Hex** | [anomalyco/hex](https://github.com/anomalyco/hex) | Ferramenta de ditado por voz 100% local para Mac, Windows e Linux: segure uma tecla, fale e o texto é digitado em qualquer app. |
| **HyperFrames** | [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | Framework de renderização determinística que transforma código web e animações em vídeo MP4. |
| **Hypit** | [hypit-ai/hypit](https://github.com/hypit-ai/hypit) | Pega vídeos de referência de alta performance e clona sua estrutura em código editável por IA. |
| **Kokoro** | [hexgrad/kokoro](https://github.com/hexgrad/kokoro) | Modelo de síntese de voz (TTS) ultra-rápido, natural e de alta precisão com apenas 82M parâmetros. |
| **Lazy-Frames** | [cosmicstack-labs/lazy-frames](https://github.com/cosmicstack-labs/lazy-frames) | Workflow local alimentado por agentes de IA para criar e renderizar animações em MP4. |
| **MoneyPrinterTurbo** | [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Automação completa para geração de vídeos curtos em alta resolução para TikTok, Shorts e Reels com um único clique a partir de temas ou palavras-chave. |
| **MoneyPrinterV2** | [FujiwaraChoki/MoneyPrinterV2](https://github.com/FujiwaraChoki/MoneyPrinterV2) | Gerador automatizado de vídeos curtos (Shorts/Reels) com narração, legendas e B-roll por IA. |
| **moonshine** | [moonshine-ai/moonshine](https://github.com/moonshine-ai/moonshine) | Modelo ultra-rápido e otimizado de Speech-to-Text (ASR) para execução local em dispositivos de borda. |
| **Natron** | [NatronGitHub/Natron](https://github.com/NatronGitHub/Natron) | Compositor de efeitos visuais (VFX) e motion graphics baseado em nós, alternativa open-source ao After Effects e Nuke. |
| **Open-Generative-AI** | [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | Estúdio de código aberto para geração e manipulação de mídia, imagens e vídeos com múltiplos modelos. |
| **OpenChatCut** | [0xsline/OpenChatCut](https://github.com/0xsline/OpenChatCut) | Editor de vídeo conversacional open-source com timeline multi-faixas, MCP e renderização Remotion. |
| **OpenCreator** | [krillinai/OpenCreator](https://github.com/krillinai/OpenCreator) | Ferramenta open-source completa de tradução, legendagem e dublagem de vídeos para mais de 120 idiomas com sincronia labial. |
| **OpenCut** | [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut) | O substituto open-source e gratuito do CapCut para edição de vídeo no navegador, desktop e mobile. |
| **OpenMontage** | [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) | Primeiro sistema agêntico open-source de produção e edição automatizada de vídeo. |
| **openmotion** | [nexu-io/openmotion](https://github.com/nexu-io/openmotion) | The open-source Claude Motion & CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic video studio with 300+ Motion.md guides and support for 22 agents, including Claude Code, Codex, DSH, and WorkBuddy. |
| **opentoonz** | [opentoonz/opentoonz](https://github.com/opentoonz/opentoonz) | Software profissional de animação 2D de código aberto usado pelo Studio Ghibli para longas metragens e curtas. |
| **openwhispr** | [OpenWhispr/openwhispr](https://github.com/OpenWhispr/openwhispr) | App de ditado por voz para texto ultra-preciso com modelos locais (Whisper/Parakeet) e remotos. |
| **Pencil2D** | [pencil2d/pencil](https://github.com/pencil2d/pencil) | Pencil2D is an easy, intuitive tool to make 2D hand-drawn animations. Pencil2D is open source and cross-platform. |
| **Pipecat** | [pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat) | Framework open-source de produção para agentes de voz e IA multimodal em tempo real. |
| **Podcastfy** | [souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy) | Alternativa open-source em Python ao recurso de podcasts conversacionais em áudio do Google NotebookLM. |
| **Rea-Video** | [JuneYaooo/rea-video](https://github.com/JuneYaooo/rea-video) | Engenharia reversa de vídeos frame a frame: indica se é filmado, gerado por IA ou código e como recriar. |
| **remotion** | [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Criação e renderização programática de vídeos com React, TypeScript e web standards. |
| **Short Video Factory** | [YILS-LIN/short-video-factory](https://github.com/YILS-LIN/short-video-factory) | Ferramenta desktop de edição em lote e geração automática de vídeos curtos com IA para marketing e redes. |
| **Snow Shot** | [mg-chao/snow-shot](https://github.com/mg-chao/snow-shot) | Utilitário open-source de captura de tela (com scroll), marcação, OCR embutido e gravação de tela/GIF. |
| **spotDL** | [spotDL/spotify-downloader](https://github.com/spotDL/spotify-downloader) | Ferramenta CLI de alta performance para baixar músicas, álbuns e playlists inteiras do Spotify em MP3/FLAC com metadados oficiais, letras e capa em alta resolução embutidos. |
| **Stable Diffusion Videos** | [nateraw/stable-diffusion-videos](https://github.com/nateraw/stable-diffusion-videos) | Criação programática de vídeos fluidos através da interpolação no espaço latente com modelos Stable Diffusion. |
| **synfig** | [synfig/synfig](https://github.com/synfig/synfig) | Suíte profissional de animação vetorial 2D de alta fidelidade com suporte a interpolação temporal de quadros. |
| **VoiceStudio** | [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | Suíte open-source e 100% local com mais de 78 mil estrelas para clonagem de voz, design vocal, dublagem de vídeos, ditado e geração de audiobooks em mais de 640 idiomas. |
| **VoxCPM** | [OpenBMB/VoxCPM](https://github.com/OpenBMB/VoxCPM) | Modelo de síntese de voz (TTS) de última geração sem tokenizador para clonagem de voz ultra-realista e fala multilíngue com alta expressividade. |
| **Whisper** | [openai/whisper](https://github.com/openai/whisper) | Modelo de reconhecimento e transcrição de fala em áudio e múltiplos idiomas de alta precisão. |
| **yt-dlp** | [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | Utilitário de linha de comando padrão da indústria para download e extração de vídeos e áudio da web. |

---

<a id="categoria-6"></a>
### 6. 🎨 Design, Prototipagem & Arquitetura Visual

*Modelagem visual de sistemas, diagramas Entidade-Relacionamento, wireframes, design systems e prototipagem UI/UX.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **animation-handbook** | [matinmonshizadeh/animation-handbook](https://github.com/matinmonshizadeh/animation-handbook) | 176 web animation techniques, each a live demo with plain settings and a ready-made prompt for your AI assistant. No dependencies, no build step. |
| **DrawDB** | [drawdb-io/drawdb](https://github.com/drawdb-io/drawdb) | Modelador de diagramas Entidade-Relacionamento (ERD) direto no navegador com exportação SQL. |
| **Excalidraw** | [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | Quadro branco virtual infinito para diagramação e colaboração visual com estilo desenhado à mão. |
| **figcraft** | [storytold/figcraft](https://github.com/storytold/figcraft) | FigCraft: interface design and prototyping; an open-source, clean-room reimplementation of collaborative design workflows in pure Rust |
| **HTML Anything** | [nexu-io/html-anything](https://github.com/nexu-io/html-anything) | Editor agentic de HTML com 75 skills para criar apresentações, relatórios e páginas direto via agentes de IA. |
| **impeccable** | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Sistema de design e toolkit moderno de componentes e prototipagem UI/UX para aplicações web. |
| **Klad** | [klad-app/klad](https://github.com/klad-app/klad) | Aplicativo open-source de desenho e diagramação construído para colaboração em tempo real entre humanos e agentes de IA. |
| **minimal-mistakes** | [mmistakes/minimal-mistakes](https://github.com/mmistakes/minimal-mistakes) | Tema Jekyll minimalista e flexível de duas colunas para sites pessoais, blogs e documentações. |
| **Penpot** | [penpot/penpot](https://github.com/penpot/penpot) | Plataforma colaborativa de design de interface e prototipagem baseada em padrões web (alternativa ao Figma). |
| **puck** | [puckeditor/puck](https://github.com/puckeditor/puck) | Editor visual modular e builder de páginas drag-and-drop para aplicações React. |
| **SolidCraft** | [tangency-labs/solidcraft](https://github.com/tangency-labs/solidcraft) | Software CAD 3D paramétrico open-source desenvolvido em Rust puro para desktop e web, com integração direta ao protocolo MCP para geração e edição de modelos 3D via agentes de IA. |
| **svg.js** | [svgdotjs/svg.js](https://github.com/svgdotjs/svg.js) | Biblioteca JavaScript leve, sem dependências e ultrarrápida para manipulação e animação vetorial de SVG. |

---

<a id="categoria-7"></a>
### 7. 📱 Mobile, Android & Emulação

*Ferramentas de engenharia mobile, espelhamento e controle de dispositivos, emuladores Android e arquitetura iOS/Swift.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **Androguard** | [androguard/androguard](https://github.com/androguard/androguard) | Reverse engineering and pentesting for Android applications  |
| **Andronix** | [AndronixApp/AndronixCore](https://github.com/AndronixApp/AndronixCore) | Permite instalar distribuições Linux completas (Ubuntu, Debian, Manjaro) no Android sem necessidade de root. |
| **AppAgent** | [mnotgod96/AppAgent](https://github.com/mnotgod96/AppAgent) | Agente multimodal que aprende e opera aplicativos Android como um humano. |
| **Artemis (Google)** | [google/artemis](https://github.com/google/artemis) | Framework oficial da Google que transforma comandos em linguagem natural em automação confiável no Android, com 99%+ de taxa de sucesso no benchmark AndroidWorld e integração nativa com assistentes de IA (Antigravity, Claude Code, Codex). |
| **Awesome iOS Architecture** | [onmyway133/awesome-ios-architecture](https://github.com/onmyway133/awesome-ios-architecture) | Coletânea curada com as melhores arquiteturas, padrões (MVVM-C, VIPER, Clean) e boas práticas para iOS. |
| **cleanyourtv** | [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv) | Debloat any Android or Google TV over Wi-Fi and get an Apple TV style launcher with no ads. |
| **Design Patterns in Swift** | [ochococo/Design-Patterns-In-Swift](https://github.com/ochococo/Design-Patterns-In-Swift) | Implementação prática e idiomática dos 23 padrões de projeto (GoF) em Swift 5.0. |
| **dex2jar** | [pxb1988/dex2jar](https://github.com/pxb1988/dex2jar) | Ferramentas essenciais para trabalhar com arquivos Android .dex e converter para classes Java (.class / .jar). |
| **docker-android** | [HQarroum/docker-android](https://github.com/HQarroum/docker-android) | Imagem Docker personalizável que roda emuladores Android completos como um microserviço. |
| **Homedroid** | [sudiptacmd/homedroid](https://github.com/sudiptacmd/homedroid) | Transforma um smartphone Android antigo em servidor doméstico (SSH, Jellyfin, hospedagem web e backup de fotos) sem precisar de root. |
| **httpsms** | [NdoleStudio/httpsms](https://github.com/NdoleStudio/httpsms) | Send and receive SMS messages using your Android phone programmatically via a simple HTTP API with end to end encryption supported. |
| **iOS Lead Interview Guide** | [shobhakartiwari/iOS_Lead_Interview](https://github.com/shobhakartiwari/iOS_Lead_Interview) | Guia técnico avançado de arquitetura, concorrência, memória e perguntas para entrevistas de liderança iOS. |
| **IOSSecuritySuite** | [securing/IOSSecuritySuite](https://github.com/securing/IOSSecuritySuite) | Biblioteca open-source em Swift para segurança mobile: detecção de jailbreak, anti-debug, hooks e integridade. |
| **LibrePods** | [librepods-org/librepods](https://github.com/librepods-org/librepods) | Liberta os AirPods do ecossistema Apple, trazendo controle de áudio espacial, cancelamento de ruído e status de bateria para Linux e Android. |
| **nectarlink** | [thtbee/nectarlink](https://github.com/thtbee/nectarlink) | Your Android phone and your PC, working as one. Windows and Linux. Local-first, end-to-end encrypted, no account. |
| **Objection** | [sensepost/objection](https://github.com/sensepost/objection) | 📱 objection - runtime mobile exploration |
| **OWASP MSTG** | [OWASP/owasp-mstg](https://github.com/OWASP/owasp-mstg) | Guia oficial da OWASP de testes de segurança, engenharia reversa e pentest em aplicativos móveis. |
| **phone-harness** | [phone-harness/phone-harness](https://github.com/phone-harness/phone-harness) | let your agent control your phone |
| **phonebox** | [ersinkoc/phonebox](https://github.com/ersinkoc/phonebox) | Turn an old Android phone into a customizable desk panel and touch control deck for Windows, Linux and macOS. 124 widgets and 30 templates for system stats, AI coding, media and automation, in 13 languages. USB or paired Wi-Fi. No cloud required. |
| **React Native Reusables** | [founded-labs/react-native-reusables](https://github.com/founded-labs/react-native-reusables) | Componentes UI acessíveis e universais no padrão shadcn/ui criados nativamente para React Native e Expo. |
| **React Native Template Obytes** | [obytes/react-native-template-obytes](https://github.com/obytes/react-native-template-obytes) | Template opinativo e moderno para React Native com Expo, TypeScript, Tailwind e arquitetura escalável. |
| **scrcpy** | [Genymobile/scrcpy](https://github.com/Genymobile/scrcpy) | Espelhamento e controle de alta performance de dispositivos Android via USB/Wi-Fi com baixa latência. |
| **Termux** | [termux/termux-app](https://github.com/termux/termux-app) | Emulador de terminal que traz um ecossistema Linux completo para dispositivos Android sem root. |

---

<a id="categoria-8"></a>
### 8. 🛡️ Cibersegurança, Pentest & OSINT

*Investigação de fontes abertas, análise de redes, engenharia reversa e testes de intrusão éticos.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **AI Security Resources** | [Arcanum-Sec/ai-sec-resources](https://github.com/Arcanum-Sec/ai-sec-resources) | Hub de recursos, defesas e pesquisas contra vulnerabilidades e jailbreaks em sistemas de IA e LLMs. |
| **Aircrack-ng** | [aircrack-ng/aircrack-ng](https://github.com/aircrack-ng/aircrack-ng) | WiFi security auditing tools suite |
| **Airgorah** | [martin-olivier/airgorah](https://github.com/martin-olivier/airgorah) | Software moderno e gráfico para auditoria de segurança, captura de tráfego e testes de intrusão em redes Wi-Fi. |
| **AiSOC** | [beenuar/AiSOC](https://github.com/beenuar/AiSOC) | Centro de Operações de Segurança (SOC) autônomo com IA para triagem de alertas e resposta a incidentes. |
| **amass** | [owasp-amass/amass](https://github.com/owasp-amass/amass) | In-depth attack surface mapping and asset discovery |
| **angr** | [angr/angr](https://github.com/angr/angr) | A powerful and user-friendly binary analysis platform! |
| **APTSimulator** | [NextronSystems/APTSimulator](https://github.com/NextronSystems/APTSimulator) | Conjunto de ferramentas para simulação de ataques APT e validação de defesas de endpoints. |
| **ARTEX** | [BaaRai/ARTEX](https://github.com/BaaRai/ARTEX) | Actively maintained ARTEX: AI autonomous penetration testing system. Self-hosted, model-agnostic, evidence-backed findings. Community continuation of Autumn-27/ARTEX, AGPL-3.0. |
| **Atomic Red Team** | [redcanaryco/atomic-red-team](https://github.com/redcanaryco/atomic-red-team) | Biblioteca de testes automatizados e simulações de adversários de alta precisão mapeada diretamente na matriz MITRE ATT&CK para validação de segurança. |
| **Awesome CloudSec Labs** | [iknowjason/Awesome-CloudSec-Labs](https://github.com/iknowjason/Awesome-CloudSec-Labs) | Coletânea de laboratórios práticos e gratuitos de segurança em nuvem (AWS, GCP, Azure, CTFs). |
| **Awesome Hacking** | [Hack-with-Github/Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) | Coleção curada com os melhores repositórios, ferramentas e tutoriais de segurança ofensiva e defensiva. |
| **Awesome Hacking** | [jekil/awesome-hacking](https://github.com/jekil/awesome-hacking) | Coleção consolidada de ferramentas, frameworks e utilitários open-source para segurança defensiva e ofensiva. |
| **Awesome Incident Response** | [meirwah/awesome-incident-response](https://github.com/meirwah/awesome-incident-response) | A curated list of tools for incident response |
| **Awesome OSINT** | [jivoi/awesome-osint](https://github.com/jivoi/awesome-osint) | Diretório completo de ferramentas de coleta e inteligência de fontes públicas (Open Source Intelligence). |
| **Awesome Threat Detection** | [0x4D31/awesome-threat-detection](https://github.com/0x4D31/awesome-threat-detection) | ✨ A curated list of awesome threat detection and hunting resources 🕵️‍♂️ |
| **Azimut** | [OsintMeThat/azimut](https://github.com/OsintMeThat/azimut) | The OSINT investigator's workbench. One case, one folder, every tool. Local-first: your media and your investigations never leave your machine. |
| **BloodHound** | [SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound) | Mapeamento visual baseado em teoria dos grafos para descobrir caminhos de ataque ocultos no Active Directory e Azure. |
| **BlueTeam Tools** | [A-poc/BlueTeam-Tools](https://github.com/A-poc/BlueTeam-Tools) | Tools and Techniques for Blue Team / Incident Response |
| **caldera** | [apache/caldera](https://github.com/apache/caldera) | Plataforma open-source da Apache/MITRE para emulação de adversários e testes de intrusão automatizados. |
| **Codex Security** | [openai/codex-security](https://github.com/openai/codex-security) | Framework e recomendações de segurança da OpenAI para execução de coding agents em ambientes de produção. |
| **CyberChef** | [gchq/CyberChef](https://github.com/gchq/CyberChef) | Suíte web multiuso do GCHQ britânico para criptografia, encoding, compressão, desofuscação e análise profunda de dados e payloads cibernéticos. |
| **Cybersecurity Projects** | [CarterPerez-dev/Cybersecurity-Projects](https://github.com/CarterPerez-dev/Cybersecurity-Projects) | Mais de 70 projetos práticos de cibersegurança documentados, do nível iniciante ao avançado. |
| **Domain Digger** | [wotschofsky/domain-digger](https://github.com/wotschofsky/domain-digger) | Toolkit de inteligência de fontes abertas (OSINT) e análise abrangente de domínios, DNS, subdomínios, registros e pegada digital. |
| **ESP32-BlueJammer** | [EmenstaNougat/ESP32-BlueJammer](https://github.com/EmenstaNougat/ESP32-BlueJammer) | Utilitário para testes de intrusão e estresse de rádio frequência 2.4GHz (Bluetooth/BLE/WiFi) utilizando ESP32 e módulos nRF24. |
| **evil-winrm** | [Hackplayers/evil-winrm](https://github.com/Hackplayers/evil-winrm) | Shell WinRM definitiva para administração remota, pós-exploração e testes de intrusão em sistemas Windows. |
| **Falco** | [falcosecurity/falco](https://github.com/falcosecurity/falco) | Cloud Native Runtime Security |
| **ffuf** | [ffuf/ffuf](https://github.com/ffuf/ffuf) | Fast web fuzzer written in Go |
| **Fieldwatch** | [OffGridPete/Fieldwatch](https://github.com/OffGridPete/Fieldwatch) | Observador passivo e seguro de transmissões Wi-Fi e Bluetooth LE para Android. |
| **Findomain** | [Findomain/Findomain](https://github.com/Findomain/Findomain) | The fastest and complete solution for domain recognition. Supports screenshoting, port scan, HTTP check, data import from other tools, subdomain monitoring, alerts via Discord, Slack and Telegram, multiple API Keys for sources and much more. |
| **Flowsint** | [reconurge/flowsint](https://github.com/reconurge/flowsint) | Plataforma visual baseada em grafos para investigações de inteligência cibernética, análise de vínculos e correlação de entidades em OSINT. |
| **Frida** | [frida/frida](https://github.com/frida/frida) | Main repo for hosting release binaries |
| **gau** | [lc/gau](https://github.com/lc/gau) | Fetch known URLs from AlienVault's Open Threat Exchange, the Wayback Machine, and Common Crawl. |
| **Ghidra** | [NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra) | Ghidra is a software reverse engineering (SRE) framework |
| **GHunt** | [mxrch/GHunt](https://github.com/mxrch/GHunt) | 🕵️‍♂️ Offensive Google framework. |
| **Gobuster** | [OJ/gobuster](https://github.com/OJ/gobuster) | Directory/File, DNS and VHost busting tool written in Go |
| **h4cker** | [The-Art-of-Hacking/h4cker](https://github.com/The-Art-of-Hacking/h4cker) | Repositório massivo de Omar Santos com milhares de referências para ethical hacking, pentest, CTF e defesa. |
| **HackTricks** | [HackTricks-wiki/hacktricks](https://github.com/HackTricks-wiki/hacktricks) | Enciclopédia open-source de referência com técnicas de pentest, escalada de privilégios, cloud e cibersegurança ofensiva. |
| **Hashcat** | [hashcat/hashcat](https://github.com/hashcat/hashcat) | World's fastest and most advanced password recovery utility |
| **Hayabusa Rules** | [Yamato-Security/hayabusa-rules](https://github.com/Yamato-Security/hayabusa-rules) | Regras Sigma com curadoria para análise forense ágil e threat hunting em logs de eventos do Windows. |
| **Impacket** | [fortra/impacket](https://github.com/fortra/impacket) | Impacket is a collection of Python classes for working with network protocols. |
| **Interactsh** | [projectdiscovery/interactsh](https://github.com/projectdiscovery/interactsh) | An OOB interaction gathering server and client library |
| **Kali NetHunter** | [offensive-security/kali-nethunter](https://github.com/offensive-security/kali-nethunter) | Sistema operacional Kali Linux adaptado para smartphones Android (ver também [GitLab oficial](https://gitlab.com/kalilinux/nethunter/)). |
| **Maigret** | [soxoj/maigret](https://github.com/soxoj/maigret) | 🕵️‍♂️ Collect a dossier on a person by username from 6K websites |
| **masscan** | [robertdavidgraham/masscan](https://github.com/robertdavidgraham/masscan) | Scanner assíncrono de portas TCP em escala de Internet, capaz de escanear toda a web pública em menos de 6 minutos. |
| **Metasploit** | [rapid7/metasploit-framework](https://github.com/rapid7/metasploit-framework) | O framework de testes de invasão e validação de vulnerabilidades mais utilizado no mundo. |
| **mimikatz** | [gentilkiwi/mimikatz](https://github.com/gentilkiwi/mimikatz) | A mais lendária ferramenta para extração de credenciais, senhas em texto puro e hashes em memória no Windows. |
| **monkey** | [guardicore/monkey](https://github.com/guardicore/monkey) | Infection Monkey: simulador open-source de brechas de segurança e ataques laterais (BAS). |
| **MVT (Mobile Verification Toolkit)** | [mvt-project/mvt](https://github.com/mvt-project/mvt) | Kit forense open-source para análise e detecção de spywares sofisticados (como Pegasus) em smartphones. |
| **Naabu** | [projectdiscovery/naabu](https://github.com/projectdiscovery/naabu) | A fast port scanner written in go with a focus on reliability and simplicity. Designed to be used in combination with other tools for attack surface discovery in bug bounties and pentests |
| **nebula** | [berylliumsec/nebula](https://github.com/berylliumsec/nebula) | Ferramenta open-source de testes de penetração e auditoria de vulnerabilidades assistida por IA. |
| **Netryx Astra V2** | [sparkyniner/Netryx-Astra-V2-Geolocation-Tool](https://github.com/sparkyniner/Netryx-Astra-V2-Geolocation-Tool) | Ferramenta avançada de geolocalização e inteligência de imagens ao nível da rua para investigação OSINT. |
| **Nikto** | [sullo/nikto](https://github.com/sullo/nikto) | Nikto web server scanner |
| **Nmap** | [nmap/nmap](https://github.com/nmap/nmap) | O utilitário padrão para exploração de rede, descoberta de portas abertas e auditoria de serviços. |
| **Nuclei** | [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) | Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations. |
| **OSINT Framework** | [lockfale/osint-framework](https://github.com/lockfale/osint-framework) | Mapa interativo e estruturado de fontes de dados e ferramentas de pesquisa de inteligência online. |
| **OsintHunter** | [letox4/OsintHunter](https://github.com/letox4/OsintHunter) | Plataforma tudo-em-um para investigação OSINT com grafos interativos, timelines, pontuação de confiança e busca em mais de 400 sites sem exigir API keys. |
| **OWASP Cheat Sheet Series** | [OWASP/CheatSheetSeries](https://github.com/OWASP/CheatSheetSeries) | The OWASP Cheat Sheet Series was created to provide a concise collection of high value information on specific application security topics. |
| **OWASP ZAP** | [zaproxy/zaproxy](https://github.com/zaproxy/zaproxy) | Scanner gratuito e de código aberto para encontrar falhas de segurança em aplicações web. |
| **Pangolin** | [fosrl/pangolin](https://github.com/fosrl/pangolin) | Plataforma unificada de rede e segurança zero-trust open-source (alternativa a Zscaler/Cloudflare One). |
| **ParamSpider** | [devanshbatham/ParamSpider](https://github.com/devanshbatham/ParamSpider) |  Mining URLs from dark corners of Web Archives for bug hunting/fuzzing/further probing  |
| **PayloadsAllTheThings** | [swisskyrepo/PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings) | A list of useful payloads and bypass for Web Application Security and Pentest/CTF |
| **PEASS-ng** | [peass-ng/PEASS-ng](https://github.com/peass-ng/PEASS-ng) | PEASS - Privilege Escalation Awesome Scripts SUITE (with colors) |
| **PentAGI** | [vxcontrol/pentagi](https://github.com/vxcontrol/pentagi) | Sistema totalmente autônomo de agentes de IA capaz de executar testes de intrusão (pentest) complexos em ambientes controlados. |
| **PhoneInfoga** | [sundowndev/phoneinfoga](https://github.com/sundowndev/phoneinfoga) | Ferramenta avançada para escaneamento e rastreamento de informações sobre números de telefone. |
| **Promptfoo** | [promptfoo/promptfoo](https://github.com/promptfoo/promptfoo) | Plataforma para red teaming, testes de segurança e pentest em LLMs, prompts, agentes e RAGs, usada pela OpenAI e Anthropic. |
| **Pwdb-Public** | [FlameOfIgnis/Pwdb-Public](https://github.com/FlameOfIgnis/Pwdb-Public) | Dataset e utilitários para análise forense e auditoria de credenciais vazadas em pentest defensivo. |
| **Quark Engine** | [ev-flow/quark-engine](https://github.com/ev-flow/quark-engine) | Quark Engine |
| **Rizin** | [rizinorg/rizin](https://github.com/rizinorg/rizin) | UNIX-like reverse engineering framework and command-line toolset. |
| **Rubeus** | [GhostPack/Rubeus](https://github.com/GhostPack/Rubeus) | Trying to tame the three-headed dog. |
| **Seatbelt** | [GhostPack/Seatbelt](https://github.com/GhostPack/Seatbelt) | Seatbelt is a C# project that performs a number of security oriented host-survey "safety checks" relevant from both offensive and defensive security perspectives. |
| **SecLists** | [danielmiessler/SecLists](https://github.com/danielmiessler/SecLists) | SecLists is the security tester's companion. It's a collection of multiple types of lists used during security assessments, collected in one place. List types include usernames, passwords, URLs, sensitive data patterns, fuzzing payloads, web shells, and many more. |
| **SharpHound** | [SpecterOps/SharpHound](https://github.com/SpecterOps/SharpHound) | Coletor oficial em C# de informações e relacionamentos de segurança do Active Directory para o BloodHound. |
| **Sherlock** | [sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) | Localiza perfis e contas de um mesmo nome de usuário em centenas de redes sociais simultaneamente. |
| **Sigma** | [SigmaHQ/sigma](https://github.com/SigmaHQ/sigma) | Padrão genérico e aberto de assinaturas de detecção de ameaças aplicável a múltiplos mecanismos SIEM (Splunk, Elastic, QRadar, Wazuh). |
| **Signature Base** | [Neo23x0/signature-base](https://github.com/Neo23x0/signature-base) | Base de dados aberta de assinaturas YARA e indicadores de comprometimento (IOCs) mantida por Florian Roth. |
| **SkillSpector** | [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Scanner de segurança da NVIDIA para skills e MCP servers de agentes de IA: detecta prompt injection, exfiltração de dados e vulnerabilidades antes da instalação. |
| **sliver** | [BishopFox/sliver](https://github.com/BishopFox/sliver) | Adversary Emulation Framework |
| **Social Analyzer** | [qeeqbox/social-analyzer](https://github.com/qeeqbox/social-analyzer) | API, CLI, and Web App for analyzing and finding a person's profile in 1000 social media \ websites |
| **SpiderFoot** | [smicallef/spiderfoot](https://github.com/smicallef/spiderfoot) | SpiderFoot automates OSINT for threat intelligence and mapping your attack surface. |
| **sqlmap** | [sqlmapproject/sqlmap](https://github.com/sqlmapproject/sqlmap) | Automatic SQL injection and database takeover tool |
| **ssh-audit** | [jtesta/ssh-audit](https://github.com/jtesta/ssh-audit) | SSH server & client security auditing (banner, key exchange, encryption, mac, compression, compatibility, security, etc) |
| **stratus-red-team** | [DataDog/stratus-red-team](https://github.com/DataDog/stratus-red-team) | Ferramenta de emulação de ataques granular para validar detecções em ambientes de nuvem (AWS/Azure/GCP). |
| **Strix** | [usestrix/strix](https://github.com/usestrix/strix) | Scanner de vulnerabilidades e segurança ofensiva automatizado para aplicações web e APIs. |
| **subfinder** | [projectdiscovery/subfinder](https://github.com/projectdiscovery/subfinder) | Fast passive subdomain enumeration tool. |
| **Tetragon** | [cilium/tetragon](https://github.com/cilium/tetragon) | eBPF-based Security Observability and Runtime Enforcement |
| **The Book of Secret Knowledge** | [trimstray/the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) | A collection of inspiring lists, manuals, cheatsheets, blogs, hacks, one-liners, cli/web tools and more. |
| **theHarvester** | [laramies/theHarvester](https://github.com/laramies/theHarvester) | E-mails, subdomains and names Harvester - OSINT  |
| **Toutatis** | [megadose/toutatis](https://github.com/megadose/toutatis) | Toutatis is a tool that allows you to extract information from instagrams accounts such as e-mails, phone numbers and more |
| **Trivy** | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | Find vulnerabilities, misconfigurations, secrets, SBOM in containers, Kubernetes, code repositories, clouds and more |
| **Velociraptor** | [Velocidex/velociraptor](https://github.com/Velocidex/velociraptor) | Digging Deeper.... |
| **Wazuh** | [wazuh/wazuh](https://github.com/wazuh/wazuh) | Plataforma unificada de código aberto para SIEM e XDR que oferece detecção de ameaças, monitoramento de integridade e resposta a incidentes em tempo real. |
| **Wifiphisher** | [wifiphisher/wifiphisher](https://github.com/wifiphisher/wifiphisher) | The Rogue Access Point Framework |
| **Wifit3** | [derv82/wifit3](https://github.com/derv82/wifit3) | Ferramenta moderna e multiplataforma (Linux, macOS, Windows) para auditoria e testes automatizados de segurança e pentest em redes Wi-Fi via adaptadores USB. |
| **Wireshark** | [wireshark/wireshark](https://github.com/wireshark/wireshark) | O analisador de protocolos de rede e captura de pacotes em tempo real mais respeitado do setor. |

---

<a id="categoria-9"></a>
### 9. 💻 Ferramentas de Desenvolvimento & Terminal

*Utilitários que aumentam a produtividade diária de desenvolvedores, clientes de banco de dados e melhorias de fluxo.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **aec-model-bridge** | [Sam-AEC/aec-model-bridge](https://github.com/Sam-AEC/aec-model-bridge) | AI that waits for you - AEC model bridge and automation tools. |
| **Awesome Rust** | [rust-unofficial/awesome-rust](https://github.com/rust-unofficial/awesome-rust) | Curadoria definitiva com as melhores bibliotecas, ferramentas de sistema e recursos do ecossistema Rust. |
| **build-your-own-x** | [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | Aprenda programação e arquitetura recriando tecnologias famosas do zero (Git, Docker, Redis, etc). |
| **burrow** | [caezium/burrow](https://github.com/caezium/burrow) | Utilitário de limpeza profunda de caches, análise de disco e monitoramento de sistema para macOS. |
| **ccusage** | [ccusage/ccusage](https://github.com/ccusage/ccusage) | Ferramenta CLI interativa para monitorar em tempo real o consumo de tokens, custos acumulados e limites de uso do Claude Code e assistentes de IA. |
| **CherryUSB** | [cherry-embedded/CherryUSB](https://github.com/cherry-embedded/CherryUSB) | Stack USB Host/Device portátil, de alta performance e tamanho reduzido para microcontroladores. |
| **Code-Server** | [coder/code-server](https://github.com/coder/code-server) | Execute o VS Code completo diretamente no navegador em qualquer servidor remoto e acesse seu ambiente de desenvolvimento de qualquer lugar. |
| **Daytona** | [daytonaio/daytona](https://github.com/daytonaio/daytona) | Gerenciador de ambientes de desenvolvimento padronizados e workspaces seguros (alternativa ao GitHub Codespaces). |
| **DBX** | [t8y2/dbx](https://github.com/t8y2/dbx) | Cliente de banco de dados ultrarrápido em Rust (15-20 MB), compatível com 70+ bancos, IA e MCP. |
| **developer-roadmap** | [nilbuild/developer-roadmap](https://github.com/nilbuild/developer-roadmap) | Guias visuais e trilhas interativas de aprendizado para desenvolvedores de frontend, backend, DevOps e IA. |
| **DevTUI** | [skatkov/devtui](https://github.com/skatkov/devtui) | Canivete suíço no terminal com utilitários de conversão, decodificação, JWT, hash e inspeção rápida para devs. |
| **docusaurus** | [meta/docusaurus](https://github.com/meta/docusaurus) | Gerador de sites de documentação estática moderna da Meta, otimizado para React, TypeScript e Markdown. |
| **ElysiaJS** | [elysiajs/elysia](https://github.com/elysiajs/elysia) | Framework web TypeScript ergonômico e com desempenho recorde projetado para o runtime Bun. |
| **free-programming-books** | [EbookFoundation/free-programming-books](https://github.com/EbookFoundation/free-programming-books) | A maior coleção colaborativa de livros, tutoriais e cursos gratuitos de programação. |
| **freeCodeCamp** | [freeCodeCamp/freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | A maior plataforma open-source de aprendizado gratuito de desenvolvimento web, engenharia de software e ciência de dados. |
| **GH-Dash** | [dlvhdr/gh-dash](https://github.com/dlvhdr/gh-dash) | Painel interativo dentro do terminal para gerenciar Pull Requests e Issues do GitHub sem usar o browser. |
| **GitIngest** | [coderamp-labs/gitingest](https://github.com/coderamp-labs/gitingest) | Substitui "hub" por "ingest" em qualquer URL do GitHub para gerar um extrato de código formatado e otimizado para contexto em prompts de LLMs. |
| **Gulf Of Mexico** | [TodePond/GulfOfMexico](https://github.com/TodePond/GulfOfMexico) | Linguagem de programação experimental reativa e visual para criação exploratória. |
| **hackathon-starter** | [sahat/hackathon-starter](https://github.com/sahat/hackathon-starter) | Boilerplate completo para desenvolvimento ágil de aplicações Node.js com autenticação, APIs e MVC pré-configurados. |
| **InstantDB** | [instantdb/instant](https://github.com/instantdb/instant) | Backend moderno com banco de dados reativo em tempo real, permissões e autenticação projetado para aplicações criadas com IA. |
| **Keploy** | [keploy/keploy](https://github.com/keploy/keploy) | Plataforma open-source para criação de sandboxes isoladas e seguras para testes automatizados de API, integração e E2E. |
| **Kiri** | [libracoder/kiri](https://github.com/libracoder/kiri) | Runtime e gerenciador de containers em Rust até 80x mais rápido que Docker Desktop, compatível com CLI e Compose. |
| **Markdoc** | [markdoc/markdoc](https://github.com/markdoc/markdoc) | Poderoso framework de autoria baseado em Markdown criado pela Stripe para criação de documentações técnicas customizadas e extensíveis. |
| **mirrord** | [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord) | Conecta processos locais ao seu cluster cloud para rodar e debugar código local sob condições reais de nuvem. |
| **next-forge** | [vercel/next-forge](https://github.com/vercel/next-forge) | Template Turborepo de produção com Next.js, autenticação, pagamentos e observabilidade pré-configurados. |
| **Nhost** | [nhost/nhost](https://github.com/nhost/nhost) | Plataforma backend open-source com PostgreSQL, GraphQL, Autenticação e Storage (alternativa ao Firebase e Supabase). |
| **No AI Slop** | [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | Remove mais de 20 padrões de escrita robótica de IA, deixando o texto natural e humano. |
| **Open Code Review** | [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | CLI de code review inteligente da Alibaba que combina regras determinísticas rápidas com LLMs. |
| **OpenIDEA** | [l0ng-ai/openidea](https://github.com/l0ng-ai/openidea) | IDE desktop nativa em Rust inspirada no IntelliJ IDEA com debugger, Git, cliente HTTP/DB e baixo consumo de memória. |
| **Pake** | [tw93/Pake](https://github.com/tw93/Pake) | Utilitário em Rust/Tauri que transforma qualquer página web ou ferramenta em um aplicativo desktop nativo e ultraleve (<10 MB), substituindo wrappers Electron pesados. |
| **PDF Craft** | [oomol-lab/pdf-craft](https://github.com/oomol-lab/pdf-craft) | Utilitário de alta performance para converter e manipular PDFs para múltiplos formatos estruturados. |
| **pdfme** | [pdfme/pdfme](https://github.com/pdfme/pdfme) | Gerador de PDFs e editor visual em TypeScript, leve e personalizável para web e Node. |
| **project-based-learning** | [practical-tutorials/project-based-learning](https://github.com/practical-tutorials/project-based-learning) | Curadoria de tutoriais práticos de programação focados em construir aplicações reais passo a passo. |
| **Public APIs** | [public-apis/public-apis](https://github.com/public-apis/public-apis) | Catálogo com milhares de APIs públicas gratuitas para desenvolvedores integrarem em projetos. |
| **realworld** | [realworld-apps/realworld](https://github.com/realworld-apps/realworld) | Exemplos reais e completos de arquitetura de software (Conduit) implementados em dezenas de frameworks frontend e backend. |
| **Repsy** | [repsyio/repsy](https://github.com/repsyio/repsy) | Repositório e gerenciador centralizado de artefatos de build (Maven, npm, PyPI, etc.). |
| **RTK (Rust Token Killer)** | [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | Proxy CLI em Rust que intercepta e comprime em 60-90% as saídas de comandos do terminal (git, grep, testes, logs) antes de entrarem no contexto de agentes de IA. |
| **rust-anything** | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java. |
| **Saasfly** | [nextify-limited/saasfly](https://github.com/nextify-limited/saasfly) | Boilerplate empresarial completo em Next.js para desenvolvimento e lançamento acelerado de produtos SaaS. |
| **Slides Maker** | [addsumtech/slides_maker](https://github.com/addsumtech/slides_maker) | Transforma artigos, código e documentos em apresentações PowerPoint (PPTX) editáveis via Claude Code. |
| **System Design Primer** | [donnemartin/system-design-primer](https://github.com/donnemartin/system-design-primer) | O guia de referência definitivo para estudo de arquitetura, escalabilidade e design de sistemas complexos. |
| **Tinycast** | [abue-ammar/tinycast](https://github.com/abue-ammar/tinycast) | Lançador nativo ultraleve para macOS (<100 MB de RAM) capaz de executar extensões da Raycast. |
| **tldr** | [tldr-pages/tldr](https://github.com/tldr-pages/tldr) | Collaborative cheatsheets for console commands 📚. |
| **Vizro** | [mckinsey/vizro](https://github.com/mckinsey/vizro) | Framework modular da McKinsey para criação rápida de dashboards de dados interativos com Python. |
| **windows95** | [felixrieseberg/windows95](https://github.com/felixrieseberg/windows95) | Emulação completa do sistema operacional Windows 95 em Electron empacotada como app para macOS, Linux e Windows. |
| **witr** | [pranshuparmar/witr](https://github.com/pranshuparmar/witr) | CLI e TUI interativa ("Why is this running?") para rastrear qualquer processo, porta aberta, container ou arquivo até o comando raiz que o originou. |
| **Zed** | [zed-industries/zed](https://github.com/zed-industries/zed) | Editor de código multiplayer ultra-rápido construído em Rust com arquitetura focada em performance. |

---

<a id="categoria-10"></a>
### 10. ⚙️ Workflows, Orquestração & DevOps

*Ferramentas para automação de tarefas em lote, gerenciamento de infraestrutura, DAGs e pipelines.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **Activepieces** | [activepieces/activepieces](https://github.com/activepieces/activepieces) | Plataforma open-source de automação de fluxos de IA com suporte nativo a centenas de servidores MCP. |
| **AIDLC Workflows** | [awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows) | Workflows da AWS Labs para orquestração e padronização do ciclo de vida de desenvolvimento com IA (AI-DLC). |
| **arcane** | [getarcaneapp/arcane](https://github.com/getarcaneapp/arcane) | Modern Docker Management, Designed for Everyone |
| **Arr-scripts** | [RandomNinjaAtk/arr-scripts](https://github.com/RandomNinjaAtk/arr-scripts) | Scripts de automação e integração para containers e gerenciadores de mídia da família *arr. |
| **Awesome Harness Engineering** | [yenanjing/awesome-harness-engineering](https://github.com/yenanjing/awesome-harness-engineering) | Guia com mais de 80 repositórios sobre engenharia de testes, harnesses de avaliação de agentes e frameworks de CI/CD. |
| **Coolify** | [coollabsio/coolify](https://github.com/coollabsio/coolify) | Plataforma self-hosted tudo-em-um para gerenciar deploys de apps, bancos de dados e serviços (alternativa ao Heroku/Vercel). |
| **Dagu** | [dagu-org/dagu](https://github.com/dagu-org/dagu) | Orquestrador leve e database-free para rodar DAGs declarativas em YAML; alternativa direta ao Airflow e Cron. |
| **docetl** | [ucbepic/docetl](https://github.com/ucbepic/docetl) | Sistema da UC Berkeley para reescrita agêntica e execução otimizada de queries sobre documentos complexos. |
| **Evolution API** | [evolution-foundation/evolution-api](https://github.com/evolution-foundation/evolution-api) | API open-source para integração com WhatsApp com conectores nativos para Typebot, Chatwoot, Dify, n8n e OpenAI. |
| **Filee** | [KnifeLemon/Filee](https://github.com/KnifeLemon/Filee) | Free, open-source file converter. Convert 263 formats offline in your browser. |
| **Fleetbase** | [fleetbase/fleetbase](https://github.com/fleetbase/fleetbase) | Sistema operacional modular open-source para gestão de frotas, entregas e supply chain. |
| **Floci** | [floci-io/floci](https://github.com/floci-io/floci) | Emulador local de serviços AWS leve, rápido e gratuito, servindo como alternativa open-source ao LocalStack. |
| **FreeDomain** | [DigitalPlatDev/FreeDomain](https://github.com/DigitalPlatDev/FreeDomain) | Plataforma e recursos práticos para registro gratuito de domínios com suporte a nameservers customizados e guias de DNS. |
| **Homelab GitOps IaC** | [Mafyuh/iac](https://github.com/Mafyuh/iac) | Exemplo completo de Infrastructure as Code (IaC) orientada a GitOps para infraestrutura e servidores locais. |
| **leapp** | [Noovolari/leapp](https://github.com/Noovolari/leapp) | Gerenciador desktop seguro para credenciais e acessos temporários em AWS, Azure e GCP. |
| **Nango** | [NangoHQ/nango](https://github.com/NangoHQ/nango) | Plataforma de infraestrutura de integrações e autenticação OAuth unificada para conectar agentes de IA e aplicações a mais de 1.000 APIs externas. |
| **NetBox** | [netbox-community/netbox](https://github.com/netbox-community/netbox) | A principal ferramenta de documentação e fonte de verdade (DCIM/IPAM) para redes de computadores. |
| **ppt-master** | [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | AI turns documents or topics into real, native PowerPoint decks. |
| **Uniterm** | [uniterm-app/uniterm](https://github.com/uniterm-app/uniterm) | Aplicativo que suporta mais de 30 protocolos de conexão e permite que agentes de IA rodem comandos shell. |
| **unstract** | [Zipstack/unstract](https://github.com/Zipstack/unstract) | Plataforma no-code com LLMs para estruturar documentos complexos e criar pipelines de ETL sem código. |
| **WAHA** | [devlikeapro/waha](https://github.com/devlikeapro/waha) | WhatsApp HTTP API em Docker pronta para automação de mensagens e integração direta com n8n. |

---

<a id="categoria-11"></a>
### 11. 🏠 Substitutos Open-Source de Apps Pagos (Self-Hosted)

*Alternativas gratuitas e auto-hospedadas para economizar nas assinaturas de serviços e SaaS populares.*

| Projeto | Repositório Oficial | Substituto de | Descrição |
|---|---|---|---|
| **9Drive** | [zenhosta/9drive](https://github.com/zenhosta/9drive) | `Google One, Dropbox Plus` | Gateway de armazenamento web self-hosted que conecta múltiplas contas do Google Drive em um único painel virtual, unificando cotas e roteando uploads para onde houver espaço livre. |
| **Actual Budget** | [actualbudget/actual](https://github.com/actualbudget/actual) | `SaaS Proprietário` | Aplicativo de finanças pessoais e orçamento local-first com sincronização opcional (substituto open-source ao YNAB). |
| **AFFiNE** | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | `Notion / Miro` | Workspace open-source local-first que combina documentos, bases de conhecimento e quadro branco infinito. |
| **Anytype** | [anyproto/anytype-ts](https://github.com/anyproto/anytype-ts) | `` | Espaço de trabalho local e criptografado para notas, tarefas e grafos de conhecimento com arquitetura P2P. |
| **Apache Cloudberry** | [apache/cloudberry](https://github.com/apache/cloudberry) | `Greenplum, Snowflake` | Banco de dados analítico de processamento massivo paralelo (MPP) maduro e open-source para Big Data e Data Warehouses. |
| **AppFlowy** | [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | `Notion` | Espaço de trabalho seguro e local para notas, quadros Kanban e documentação. |
| **ArchiveBox** | [ArchiveBox/ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) | `Wayback Machine, Pocket, Pinboard` | Solução completa e auto-hospedada de arquivamento web (salva páginas, PDFs, HTML, mídias e capturas com replay offline). |
| **Audiobookshelf** | [advplyr/audiobookshelf](https://github.com/advplyr/audiobookshelf) | `Audible` | Servidor auto-hospedado para organizar e ouvir audiolivros e podcasts (alternativa ao Audible). |
| **BookOrbit** | [bookorbit/bookorbit](https://github.com/bookorbit/bookorbit) | `Audible / Kindle Cloud` | Biblioteca pessoal self-hosted de e-books, PDFs, HQs e audiobooks com sync Kobo/KOReader, metas de leitura e resumos por IA. |
| **Cal.com** | [calcom/cal.com](https://github.com/calcom/cal.com) | `Calendly` | Plataforma completa de agendamento de eventos e reuniões com integrações de calendário (alternativa ao Calendly). |
| **Cap** | [CapSoftware/Cap](https://github.com/CapSoftware/Cap) | `Loom` | Gravador de tela open-source leve e compartilhável instantaneamente. |
| **ChangeDetection.io** | [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) | `Visualping, Distill.io` | Ferramenta self-hosted para monitoramento contínuo de alterações em páginas web, quedas de preço e alertas de estoque em tempo real. |
| **chatwoot** | [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) | `SaaS Proprietário` | Plataforma open-source de atendimento ao cliente e live-chat omnicanal, alternativa ao Intercom e Zendesk. |
| **corteza** | [cortezaproject/corteza](https://github.com/cortezaproject/corteza) | `SaaS Proprietário` | Plataforma low-code completa para gestão empresarial e CRM, alternativa 100% open-source e privada ao Salesforce. |
| **Counterscale** | [benvinegar/counterscale](https://github.com/benvinegar/counterscale) | `Google Analytics / Plausible` | Web analytics escalável, leve e self-hosted projetado para rodar em Cloudflare Workers. |
| **Docmost** | [docmost/docmost](https://github.com/docmost/docmost) | `Notion e confluence` | Wiki e plataforma de documentação colaborativa em tempo real para times (alternativa ao Notion e Confluence). |
| **EdgeEver** | [edgeever/edgeever](https://github.com/edgeever/edgeever) | `Evernote` | Aplicativo de anotações em três colunas que roda na infraestrutura gratuita da Cloudflare. |
| **FileCodeBox** | [vastsa/FileCodeBox](https://github.com/vastsa/FileCodeBox) | `SaaS Proprietário` | Compartilhamento anônimo e temporário de arquivos e textos via código ou QR code estilo locker. |
| **Flectar Mail** | [flectar/mail](https://github.com/flectar/mail) | `Superhuman / Thunderbird` | Cliente de e-mail nativo ultraleve (~20 MB de RAM em idle) focado em velocidade extrema. |
| **Frappe CRM** | [frappe/crm](https://github.com/frappe/crm) | `HubSpot / Pipedrive` | CRM open-source moderno, completo e self-hosted para gestão de leads, funil de vendas e atendimento. |
| **Ghost** | [TryGhost/Ghost](https://github.com/TryGhost/Ghost) | `SaaS Proprietário` | Plataforma open-source profissional de publicação independente, newsletters e blogs, alternativa ao Substack e Medium. |
| **graphic-walker** | [Kanaries/graphic-walker](https://github.com/Kanaries/graphic-walker) | `Tableau` | An open source alternative to Tableau. Embeddable visual analytic |
| **Haven** | [ancsemi/Haven](https://github.com/ancsemi/Haven) | `SaaS Proprietário` | Chat privado e auto-hospedado sem nuvem, sem telemetria e sem Big Tech (alternativa ao Discord). |
| **Immich** | [immich-app/immich](https://github.com/immich-app/immich) | `Google Fotos` | Backup de fotos com reconhecimento facial, mapas e pesquisa sem custos de nuvem. |
| **inbox-zero** | [elie222/inbox-zero](https://github.com/elie222/inbox-zero) | `Superhuman` | The world's best AI personal assistant for email. Open source app to help you reach inbox zero fast. |
| **Infisical** | [Infisical/infisical](https://github.com/Infisical/infisical) | `HashiCorp Vault / Doppler` | Plataforma open-source e self-hosted para gerenciar segredos, chaves de API, certificados e variáveis de ambiente com segurança. |
| **invoiceninja** | [invoiceninja/invoiceninja](https://github.com/invoiceninja/invoiceninja) | `SaaS Proprietário` | Plataforma completa de faturamento, controle de horas e cobrança de clientes, alternativa ao FreshBooks e QuickBooks. |
| **iSponsorBlockTV** | [dmunozv04/iSponsorBlockTV](https://github.com/dmunozv04/iSponsorBlockTV) | `SaaS Proprietário` | Cliente SponsorBlock para pular anúncios e segmentos patrocinados do YouTube diretamente na Smart TV e Apple TV. |
| **Jellyfin** | [jellyfin/jellyfin](https://github.com/jellyfin/jellyfin) | `Plex, Emby` | Servidor de streaming de mídia self-hosted 100% gratuito e open-source para organizar e transmitir filmes, séries e músicas para qualquer dispositivo. |
| **Joplin** | [laurent22/joplin](https://github.com/laurent22/joplin) | `Evernote, Notion, OneNote` | Aplicativo de notas e gerenciamento de tarefas focado em privacidade, com suporte a Markdown, multimídia, sincronização em nuvem própria e criptografia E2EE. |
| **KaraKeep** | [karakeep-app/karakeep](https://github.com/karakeep-app/karakeep) | `Raindrop, Pocket, Notion Clipper` | Aplicativo self-hosted para salvar tudo (links, notas, imagens) com auto-tagging por IA e busca textual profunda. |
| **LibreChat** | [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | `ChatGPT Plus, Claude Pro, Poe` | Interface web open-source definitiva para múltiplos modelos de IA com suporte nativo a MCP (Model Context Protocol), Code Interpreter, Artifacts e autenticação multiusuário. |
| **LibreTranslate** | [LibreTranslate/LibreTranslate](https://github.com/LibreTranslate/LibreTranslate) | `Google Translate API, DeepL` | API e motor de tradução automática 100% open-source, auto-hospedável e offline, sem chaves pagas nem envio de dados para nuvem. |
| **LocalSend** | [localsend/localsend](https://github.com/localsend/localsend) | `AirDrop, WeTransfer` | Alternativa open-source, segura e multiplataforma ao AirDrop para compartilhamento direto de arquivos via rede local sem nuvem. |
| **mailflare** | [hieunc229/mailflare](https://github.com/hieunc229/mailflare) | `Google Workspace / Superhuman` | Email for professionals and teams |
| **Maybe Finance** | [maybe-finance/maybe](https://github.com/maybe-finance/maybe) | `Copilot / Monarch Money` | Aplicativo open-source e auto-hospedado de gestão financeira pessoal e controle de patrimônio. |
| **Memos** | [usememos/memos](https://github.com/usememos/memos) | `` | Ambiente leve para anotações rápidas e microblogging com total privacidade e auto-hospedagem. |
| **metabase** | [metabase/metabase](https://github.com/metabase/metabase) | `Power BI / Looker` | A ferramenta de BI open-source mais simples e poderosa para criar gráficos, painéis e consultas SQL em equipe. |
| **n8n** | [n8n-io/n8n](https://github.com/n8n-io/n8n) | `Zapier / Make` | Plataforma de automação visual de fluxos de trabalho com centenas de integrações. |
| **NocoDB** | [nocodb/nocodb](https://github.com/nocodb/nocodb) | `Airtable` | Transforma qualquer banco de dados relacional (MySQL, Postgres, etc.) em interface de planilha inteligente (alternativa ao Airtable). |
| **NZBdav** | [nzbdav/nzbdav](https://github.com/nzbdav/nzbdav) | `Armazenamento local` | Monta arquivos do Usenet como unidade virtual para streaming no Sonarr/Radarr. |
| **Open SaaS** | [wasp-lang/open-saas](https://github.com/wasp-lang/open-saas) | `SaaS Boilerplates pagos ($200+)` | Boilerplate full-stack 100% gratuito (React, NodeJS, Prisma, Stripe) com autenticação, pagamentos, tarefas em background e suporte nativo a agentes de IA. |
| **OpenPanel** | [openpanel-dev/openpanel](https://github.com/openpanel-dev/openpanel) | `Mixpanel, Amplitude` | Plataforma self-hosted de analytics de produto e tráfego web moderna e focada em privacidade, alternativa direta ao Mixpanel e Amplitude. |
| **OpenUU** | [onekb/OpenUU](https://github.com/onekb/OpenUU) | `AnyDesk / Parsec` | App de acesso remoto que faz streaming de janelas individuais de aplicativos a até 60 FPS com áudio, clipboard e transferência de arquivos. |
| **OpenWA** | [rmyndharis/OpenWA](https://github.com/rmyndharis/OpenWA) | `Twilio / Z-API` | Gateway de API do WhatsApp gratuito, auto-hospedado e de código aberto para envio e recebimento de mensagens. |
| **OpnForm** | [OpnForm/OpnForm](https://github.com/OpnForm/OpnForm) | `Typeform` | Beautiful Open-Source Form Builder |
| **Paperless-ngx** | [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | `` | Indexador e gerenciador de documentos físicos digitalizados com OCR automático e busca instantânea. |
| **Papermark** | [papermark/papermark](https://github.com/papermark/papermark) | `DocSend` | Alternativa open-source ao DocSend para compartilhamento seguro de documentos, data rooms e analytics de leitura. |
| **Pear Desktop** | [pear-devs/pear-desktop](https://github.com/pear-devs/pear-desktop) | `YouTube Music Desktop, Spotify` | Player desktop moderno para YouTube Music com bloqueador nativo de anúncios, suporte a temas, letras sincronizadas e plugins. |
| **Pi.Alert** | [leiweibau/Pi.Alert](https://github.com/leiweibau/Pi.Alert) | `SaaS Proprietário` | Monitor de rede LAN/WiFi que alerta em tempo real sobre a conexão de dispositivos não autorizados. |
| **plane** | [makeplane/plane](https://github.com/makeplane/plane) | `SaaS Proprietário` | Alternativa open-source e self-hosted ao Jira, Linear e Asana para gestão de projetos e sprints. |
| **Plausible Analytics** | [plausible/analytics](https://github.com/plausible/analytics) | `` | Analytics de sites moderno, ultraleve (<1 KB), sem cookies e em total conformidade com a LGPD/GDPR. |
| **Rallly** | [lukevella/rallly](https://github.com/lukevella/rallly) | `SaaS Proprietário` | Ferramenta open-source para agendamento de reuniões e votação de horários em grupo (substituto ao Doodle). |
| **Reactive Resume** | [reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume) | `Novoresume, Canva Resumes` | Construtor completo de currículos profissionais, gratuito, focado em privacidade, altamente customizável e exportável em PDF. |
| **RustDesk** | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | `TeamViewer, AnyDesk` | Software de acesso remoto e controle desktop auto-hospedado de alto desempenho desenvolvido em Rust, com criptografia ponta a ponta. |
| **Scira** | [zaidmukaddam/scira](https://github.com/zaidmukaddam/scira) | `Perplexity Pro` | Motor de busca open-source alimentado por IA com respostas fundamentadas e citações (antigo MiniPerplx). |
| **server** | [bitwarden/server](https://github.com/bitwarden/server) | `SaaS Proprietário` | Servidor oficial de backend do Bitwarden para gerenciamento seguro e self-hosted de senhas corporativas. |
| **Shlink** | [shlinkio/shlink](https://github.com/shlinkio/shlink) | `SaaS Proprietário` | Encurtador de links e URLs definitivo auto-hospedado no seu próprio domínio com estatísticas avançadas (substituto ao Bitly). |
| **SignuDoc** | [NYLLON-SOFTWARE/SignuDoc](https://github.com/NYLLON-SOFTWARE/SignuDoc) | `DocuSign` | Open-source document signature platform. Not affiliated with DocuSign.  |
| **Spotube** | [team-spotube/spotube](https://github.com/team-spotube/spotube) | `Spotify Premium` | Cliente open-source de música e podcasts para desktop e mobile alternativo ao Spotify, sem anúncios, sem telemetria e com download direto de playlists para ouvir offline. |
| **Standard Notes** | [standardnotes/app](https://github.com/standardnotes/app) | `SaaS Proprietário` | Aplicativo de notas e arquivos seguro com criptografia de ponta a ponta (substituto open-source ao Evernote). |
| **Stirling-PDF** | [Stirling-Tools/Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) | `Adobe Acrobat / iLovePDF` | Suíte web local completa para juntar, dividir, comprimir, converter e assinar PDFs. |
| **strapi** | [strapi/strapi](https://github.com/strapi/strapi) | `SaaS Proprietário` | Headless CMS open-source líder, alternativa self-hosted a soluções pagas como Contentful e Sanity. |
| **streambert** | [truelockmc/streambert](https://github.com/truelockmc/streambert) | `Stremio / Popcorn Time` | A cross-platform Electron Desktop App to stream and download any Movie, TV Series or Anime in the World. Zero Ads and Tracking |
| **Supabase** | [supabase/supabase](https://github.com/supabase/supabase) | `Firebase` | Plataforma de backend completa com PostgreSQL, autenticação, realtime e storage (alternativa ao Firebase). |
| **superset** | [apache/superset](https://github.com/apache/superset) | `Tableau / Power BI / Looker` | Plataforma líder da Apache para Business Intelligence, exploração interativa de grandes volumes de dados e dashboards. |
| **Suwayomi-Server** | [Suwayomi/Suwayomi-Server](https://github.com/Suwayomi/Suwayomi-Server) | `Apps pagos de leitura` | Servidor e cliente desktop multiplataforma para leitura de mangás e quadrinhos baseado na arquitetura Tachiyomi. |
| **TREK** | [liketrek/TREK](https://github.com/liketrek/TREK) | `TripIt / Notion` | Planejador de viagens e roteiros auto-hospedado com mapas interativos, colaboração em tempo real e orçamentos. |
| **Twenty** | [twentyhq/twenty](https://github.com/twentyhq/twenty) | `Salesforce / HubSpot` | CRM moderno de código aberto projetado para a era da IA, altamente customizável e auto-hospedado. |
| **Typebot** | [baptisteArno/typebot.io](https://github.com/baptisteArno/typebot.io) | `Typeform / Manychat` | Construtor visual open-source e self-hosted de chatbots conversacionais com integração a WhatsApp, webhooks e OpenAI. |
| **Umami** | [umami-software/umami](https://github.com/umami-software/umami) | `Google Analytics` | Analytics de sites simples, rápido, em conformidade com a LGPD e sem coletar dados invasivos. |
| **univer** | [dream-num/univer](https://github.com/dream-num/univer) | `Google Sheets / Microsoft Excel SDK` | Build your own AI office with Univer Office SDK. Bring editing, calculation, collaboration, and file processing into your product for people and AI agents. Built on an extensible open-source core. |
| **Uptime Kuma** | [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | `Pingdom / Better Stack / Datadog` | Monitoramento self-hosted elegante (HTTP, TCP, DNS, Docker) com páginas de status próprias e alertas em 90+ serviços. |
| **Vaultwarden** | [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) | `1Password / LastPass` | Servidor alternativo em Rust compatível com todos os clientes oficiais do Bitwarden. |
| **VERT** | [VERT-sh/VERT](https://github.com/VERT-sh/VERT) | `CloudConvert, iLovePDF` | Conversor universal de arquivos local-first em WebAssembly; converte documentos, imagens e áudio direto no navegador sem depender de nuvem. |
| **Vikunja** | [go-vikunja/vikunja](https://github.com/go-vikunja/vikunja) | `SaaS Proprietário` | Gerenciador completo de tarefas, listas e projetos auto-hospedável com visão Kanban, Gantt e tabela (substituto ao Todoist). |
| **wiki** | [requarks/wiki](https://github.com/requarks/wiki) | `SaaS Proprietário` | Wiki moderna, rápida e extensível em Node.js com suporte a múltiplos editores, alternativa ao Confluence e Notion. |
| **windows** | [dockur/windows](https://github.com/dockur/windows) | `SaaS Proprietário` | Execute o Windows completo dentro de um container Docker isolado com suporte a KVM e RDP. |
| **WordCraft** | [storytold/wordcraft](https://github.com/storytold/wordcraft) | `Microsoft Word, Google Docs` | Reimplementação open-source e de alta fidelidade do Microsoft Word em Rust puro, oferecendo processamento de texto ultrarrápido, offline e compatibilidade nativa com documentos .docx. |
| **ZapFast** | [crmne/zapfast](https://github.com/crmne/zapfast) | `SaaS Proprietário` | Cliente desktop alternativo e ultra-rápido para WhatsApp construído nativamente em Rust e egui. |

---

<a id="categoria-12"></a>
### 12. 📈 IA para Negócios, Marketing & Finanças

*Aplicações direcionadas para geração de receita, trading algorítmico, SEO, auditoria e análise de mercado.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **AI Job Search** | [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | Framework autônomo baseado no Claude Code para busca de empregos e automação de candidaturas: avalia vagas, personaliza currículos, redige cartas e prepara entrevistas. |
| **AutoHedge** | [The-Swarm-Corporation/AutoHedge](https://github.com/The-Swarm-Corporation/AutoHedge) | Framework de inteligência de enxame multi-agente para análise automatizada de mercado financeiro e trading. |
| **Awesome Quant** | [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) | Curadoria abrangente de bibliotecas, pacotes e recursos em Python, R e C++ para Finanças Quantitativas e trading algorítmico. |
| **BambooAI** | [pgalko/BambooAI](https://github.com/pgalko/BambooAI) | Workbench de análise de dados com IA transparente, mostrando passo a passo e reproduzibilidade. |
| **check-if-email-exists** | [reacherhq/check-if-email-exists](https://github.com/reacherhq/check-if-email-exists) | Validador e verificador de existência de e-mails em Rust com backend HTTP, testando MX, SMTP e sintaxe sem enviar mensagens reais. |
| **Dittofeed** | [dittofeed/dittofeed](https://github.com/dittofeed/dittofeed) | Plataforma open-source de automação de marketing, jornadas de engajamento e mensageria transacional. |
| **Fincept Terminal** | [Fincept-Corporation/FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) | Terminal financeiro desktop com dados de mercado, relatórios de pesquisa e alternativas ao Bloomberg. |
| **FinRL** | [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | Framework para treinamento de agentes de trading algorítmico usando aprendizado por reforço. |
| **GeoLibre** | [opengeos/GeoLibre](https://github.com/opengeos/GeoLibre) | Plataforma GIS cloud-native leve para visualização, exploração e análise de dados geoespaciais. |
| **Google Timeline Visualizer** | [manolotis/google-timeline-visualizer](https://github.com/manolotis/google-timeline-visualizer) | Dashboard interativo para mapear viagens e trajetos exportados do histórico do Google Maps. |
| **Lago** | [getlago/lago](https://github.com/getlago/lago) | API e plataforma open-source de billing, medição de uso e faturamento baseado em consumo (alternativa ao Stripe Billing). |
| **Open-SEO** | [every-app/open-seo](https://github.com/every-app/open-seo) | Suíte open-source para auditoria técnica de SEO, análise de palavras-chave e ranqueamento (alternativa ao Semrush). |
| **OpenTerminal** | [ErTasselli/OpenTerminal](https://github.com/ErTasselli/OpenTerminal) | Dashboard interativo de inteligência e trading financeiro no estilo terminal clássico, operando integralmente com dados públicos de mercado sem chaves pagas ou assinaturas. |
| **Social Media Agent** | [langchain-ai/social-media-agent](https://github.com/langchain-ai/social-media-agent) | Agente autônomo com LangGraph para curadoria, criação e agendamento de publicações em múltiplas redes sociais. |
| **Surprise** | [NicolasHug/Surprise](https://github.com/NicolasHug/Surprise) | Biblioteca Python de machine learning especializada em construção, avaliação e benchmarking de sistemas de recomendação. |
| **trading-terminal** | [Superior-Trade/trading-terminal](https://github.com/Superior-Trade/trading-terminal) | Terminal de trading autônomo com IA para Hyperliquid e estratégias validadas em Freqtrade. |
| **TradingAgents** | [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | Framework multi-agente para trading quantitativo onde equipes autônomas de LLMs colaboram para analisar fundamentos, gráficos técnicos e risco. |
| **Vibe-Trading** | [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Agente autônomo pessoal de trading algorítmico baseado em LLMs com análise multimodal de sentimento de mercado e execução. |

---

<a id="categoria-13"></a>
### 13. 🔒 Privacidade Digital & Anti-Rastreamento

*Extensões, bloqueadores DNS, limpeza de metadados e configurações para fechar as torneiras de coleta de dados de Big Techs.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **AdGuard Home** | [AdguardTeam/AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) | Servidor DNS local que bloqueia anúncios, rastreadores e phishing para toda a sua rede doméstica. |
| **Arkenfox user.js** | [arkenfox/user.js](https://github.com/arkenfox/user.js) | Arquivo de preferências para tornar o Firefox uma fortaleza contra fingerprinting e rastreamento. |
| **Brave Browser** | [brave/brave-browser](https://github.com/brave/brave-browser) | Navegador com bloqueador nativo de anúncios, anti-fingerprinting e proteção contra rastreadores. |
| **ExifCleaner** | [szTheory/exifcleaner](https://github.com/szTheory/exifcleaner) | Aplicativo desktop open-source para limpeza de metadados EXIF e dados sensíveis de imagens, vídeos e arquivos PDF via arrastar e soltar. |
| **Free-My-TV** | [simbasjungles/free-my-tv](https://github.com/simbasjungles/free-my-tv) | Launcher alternativo open-source, ultrarrápido e livre de anúncios e telemetria para Smart TVs com Google TV, LG webOS e Samsung Tizen, com reversão em um clique. |
| **Privacy Badger** | [EFForg/privacybadger](https://github.com/EFForg/privacybadger) | Extensão da Electronic Frontier Foundation que aprende a bloquear rastreadores invisíveis. |
| **SearXNG** | [searxng/searxng](https://github.com/searxng/searxng) | Metabuscador de internet livre e auto-hospedável que agrega resultados de dezenas de serviços sem rastrear nem traçar perfis. |
| **Syncthing** | [syncthing/syncthing](https://github.com/syncthing/syncthing) | Sincronização contínua e criptografada de arquivos entre dispositivos de ponta a ponta sem servidores centrais. |
| **uBlock Origin** | [gorhill/uBlock](https://github.com/gorhill/uBlock) | Bloqueador de elementos e propagandas altamente eficiente em uso de memória e CPU. |

---

<a id="categoria-14"></a>
### 14. 🦾 Robótica, Hardware, IoT & Automação Residencial

*Frameworks de robótica, simulação física, firmwares embarcados (ESP32/Arduino), design de PCB e automação residencial open-source.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **ALOHA Sim** | [google-deepmind/aloha_sim](https://github.com/google-deepmind/aloha_sim) | Coleção de tarefas de manipulação bimanual de mesa (tabletop) simuladas em MuJoCo para pesquisa de robótica. |
| **Arduino ESP32** | [espressif/arduino-esp32](https://github.com/espressif/arduino-esp32) | Core oficial da Espressif para programar toda a família de microcontroladores ESP32 (Wi-Fi/BLE) no ecossistema Arduino. |
| **Arduino IDE** | [arduino/arduino-ide](https://github.com/arduino/arduino-ide) | IDE open-source oficial Arduino 2.x para desenvolvimento, depuração e upload de firmware em placas embarcadas. |
| **core** | [openremote/core](https://github.com/openremote/core) | Plataforma 100% open-source de IoT com gestão de dispositivos, automação por regras e dashboards. |
| **Cubian** | [cubieplayer/Cubian](https://github.com/cubieplayer/Cubian) | Distribuição Linux otimizada para placas de computação embarcada Cubieboard com suporte a módulos de hardware. |
| **dm_control** | [google-deepmind/dm_control](https://github.com/google-deepmind/dm_control) | Stack de software do Google DeepMind para simulação física e ambientes de aprendizado por reforço baseados em MuJoCo. |
| **Gemini Robotics SDK** | [google-deepmind/gemini-robotics-sdk](https://github.com/google-deepmind/gemini-robotics-sdk) | SDK oficial do Google DeepMind para integrar modelos Gemini Robotics em workflows de controle e percepção robótica. |
| **Home Assistant** | [home-assistant/core](https://github.com/home-assistant/core) | O principal ecossistema de automação residencial de código aberto focado em controle local e privacidade. |
| **KiCad** | [KiCad/kicad-source-mirror](https://github.com/KiCad/kicad-source-mirror) | Suíte open-source profissional de automação de design eletrônico (EDA) para esquemáticos e placas de circuito impresso (PCB). |
| **LeRobot** | [huggingface/lerobot](https://github.com/huggingface/lerobot) | Biblioteca da Hugging Face que democratiza IA para robótica com modelos, datasets e pipelines ponta a ponta para robôs reais. |
| **LocalThings** | [mbillow/localthings](https://github.com/mbillow/localthings) | Controle local de eletrodomésticos Samsung via Home Assistant sem depender da nuvem SmartThings. |
| **MicroPython** | [micropython/micropython](https://github.com/micropython/micropython) | Implementação enxuta e eficiente de Python 3 projetada para rodar diretamente em microcontroladores e sistemas embarcados. |
| **MuJoCo** | [google-deepmind/mujoco](https://github.com/google-deepmind/mujoco) | Motor de simulação física multi-juntas de alta precisão do Google DeepMind, referência global em robótica e controle. |
| **MuJoCo Menagerie** | [google-deepmind/mujoco_menagerie](https://github.com/google-deepmind/mujoco_menagerie) | Coleção oficial de modelos 3D e descrições físicas de alta qualidade de robôs comerciais e acadêmicos para o MuJoCo. |
| **MuJoCo MPC** | [google-deepmind/mujoco_mpc](https://github.com/google-deepmind/mujoco_mpc) | Ferramenta interativa para síntese de comportamento robótico em tempo real com controle preditivo (MPC) no MuJoCo. |
| **MuJoCo Playground** | [google-deepmind/mujoco_playground](https://github.com/google-deepmind/mujoco_playground) | Biblioteca open-source do Google DeepMind para treinar e transferir políticas de robótica em simulação acelerada por GPU (sim-to-real). |
| **MuJoCo Warp** | [google-deepmind/mujoco_warp](https://github.com/google-deepmind/mujoco_warp) | Versão acelerada por GPU do simulador MuJoCo usando NVIDIA Warp para treinamento massivamente paralelo de robôs. |
| **Oomwoo** | [makerspet/oomwoo](https://github.com/makerspet/oomwoo) | Aspirador robô totalmente open-source com navegação LiDAR SLAM, ROS2, ESP32, Raspberry Pi e integração nativa com o Home Assistant para automação residencial livre de nuvem proprietária. |
| **Open X-Embodiment** | [google-deepmind/open_x_embodiment](https://github.com/google-deepmind/open_x_embodiment) | Iniciativa e datasets abertos do Google DeepMind reunindo demonstrações de múltiplos robôs para modelos generalistas de robótica. |
| **ROS 2** | [ros2/ros2](https://github.com/ros2/ros2) | Robot Operating System 2: meta-sistema operacional padrão da indústria para arquitetura, comunicação e controle de robôs. |
| **Scrypted** | [koush/scrypted](https://github.com/koush/scrypted) | Plataforma de alto desempenho para integrar e automatizar câmeras de segurança com detecção de objetos por IA, NVR e HomeKit. |
| **SimpleFOC** | [simplefoc/Arduino-FOC](https://github.com/simplefoc/Arduino-FOC) | Biblioteca Arduino de controle orientado por campo (FOC) para motores BLDC e de passo em projetos de robótica. |
| **SO-ARM100** | [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) | Braço robótico open-source de baixo custo (impressão 3D + servos) amplamente usado com LeRobot para treinar políticas de IA. |

---

<a id="categoria-15"></a>
### 15. 🎮 Game Dev, Engines & Física 3D

*Motores de física, terrenos, otimização de malhas, VFX, sprites e agentes voltados ao desenvolvimento de jogos.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **Claude Code Game Studios** | [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | Transforma o Claude Code em um estúdio completo de desenvolvimento de jogos com 49 agentes de IA e 72 workflow skills. |
| **Effekseer** | [effekseer/Effekseer](https://github.com/effekseer/Effekseer) | Ferramenta visual de criação de efeitos de partículas (VFX) 2D/3D em tempo real para jogos e simulações. |
| **JoltPhysics** | [jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics) | A multi core friendly rigid body physics and collision detection library. Written in C++. Suitable for games and VR applications. Used by Horizon Forbidden West and Death Stranding 2. |
| **meshoptimizer** | [zeux/meshoptimizer](https://github.com/zeux/meshoptimizer) | Mesh optimization library that makes meshes smaller and faster to render |
| **opengame** | [nexu-io/opengame](https://github.com/nexu-io/opengame) | The Super Game Agent — ship your first $100K game with AI. Unity & Unreal for 20+ coding agents (Claude Code, Codex, DeepSeek) with 100+ viral games to remix. Publish 3D & mini-games to TapTap, WeChat, Douyin, Telegram & itch.io, and playable ads to 9 networks (AppLovin, Meta, TikTok & more). |
| **Pixel-art Gaussian Splat** | [cobanov/pixelart-gaussiansplat](https://github.com/cobanov/pixelart-gaussiansplat) | Visualizador e conversor de modelos 3D para Gaussian Splatting em estética pixel-art diretamente no navegador com Three.js. |
| **recastnavigation** | [recastnavigation/recastnavigation](https://github.com/recastnavigation/recastnavigation) | Industry-standard navigation-mesh toolset for games |
| **reference-to-game** | [gokayfem/reference-to-game](https://github.com/gokayfem/reference-to-game) | Input-agnostic reference-to-game skill: preserve style and colors while building playable games. Includes tools, fal asset workflows and four Three.js examples. |
| **spritefusion-sprite-normals** | [Hugo-Dz/spritefusion-sprite-normals](https://github.com/Hugo-Dz/spritefusion-sprite-normals) | Ferramenta em Rust para geração automática de normal maps com iluminação dinâmica para sprites 2D e spritesheets de jogos. |
| **Terrain3D** | [TokisanGames/Terrain3D](https://github.com/TokisanGames/Terrain3D) | A high performance, editable terrain system for Godot 4. |

---

<a id="categoria-16"></a>
### 16. 🧩 Skills, Plugins & Servidores MCP

*Extensões, bibliotecas de skills, plugins e servidores Model Context Protocol (MCP) prontos para turbinar Claude Code, Cursor, Codex e outros agentes.*

| Projeto | Repositório Oficial | Descrição |
|---|---|---|
| **Agent-Skills** | [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Biblioteca padronizada de habilidades de engenharia prontas para produção para agentes de código (Claude Code, Cursor, Antigravity). |
| **AI Marketing Skills** | [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills) | Conjunto de skills de marketing com IA para experimentos de crescimento, pipelines de vendas e copy. |
| **Anatomy** | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | Agent Skill especializada em gerar ilustrações isométricas interativas e detalhadas de arquiteturas complexas, diagramas de sistemas e máquinas em SVG e WebGL. |
| **Anthropic Cybersecurity Skills** | [liptonj-eng/anthropic-cybersecurity-skills](https://github.com/liptonj-eng/anthropic-cybersecurity-skills) | Mais de 730 skills estruturadas de cibersegurança e pentest mapeadas pelo MITRE ATT&CK para agentes autônomos. |
| **Archify** | [tt-a1i/archify](https://github.com/tt-a1i/archify) | Skill de agente para geração de diagramas de arquitetura, fluxo e ciclo de vida em HTML interativo com animações. |
| **Billion Context** | [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context) | Plugin de compressão extrema de contexto para sessões de meses com bilhões de tokens em coding assistants. |
| **BlendRelay MCP** | [shefq/blendrelay-mcp](https://github.com/shefq/blendrelay-mcp) | Add-on e servidor MCP para Blender que permite rabiscar ideias na viewport e guiar edições 3D com prompts e referências. |
| **Book-to-Skill** | [virgiliojr94/book-to-skill](https://github.com/virgiliojr94/book-to-skill) | Converte livros e manuais extensos em skills estruturadas e acionáveis para agentes de IA. |
| **Caveman** | [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Compressão e redução viral de tokens de contexto para coding agents (why use many token when few token do trick). |
| **Claude Ads** | [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) | Skill para o Claude auditar contas de anúncios (Google, Meta, etc.), detectar desperdícios e sugerir melhorias. |
| **Claude-BugHunter** | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Pacote com 85 skills de bug bounty e red-team para Claude Code construído a partir de 681 relatórios reais de vulnerabilidades. |
| **claude-trading-skills** | [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development. |
| **Context Mode** | [mksglu/context-mode](https://github.com/mksglu/context-mode) | Otimizador de janela de contexto para agentes via MCP e hooks, reduzindo drasticamente o consumo de tokens de ferramentas. |
| **Diagram Design** | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Design editorial e estruturado de 42 tipos de diagramas em HTML + SVG nativo para Claude Code, Codex, Cursor e agentes de IA sem depender de Mermaid. |
| **Elephant-Goldfish Model (EGM)** | [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Plugin open-source do Google para design e revisão de arquitetura com agentes: o Elefante retém o contexto do projeto enquanto os revisores Peixinho-Dourado avaliam sem viés histórico para expor premissas ocultas e pontos cegos. |
| **Expo Skills** | [expo/skills](https://github.com/expo/skills) | Coleção de skills oficiais para coding agents (Claude Code, Cursor) desenvolverem e depurarem projetos Expo e React Native. |
| **Founder Skill** | [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) | 11 skills para Claude testarem modelos de negócio antes do lançamento. |
| **GitHub Security Lab Skills** | [GitHubSecurityLab/skills](https://github.com/GitHubSecurityLab/skills) | Skills oficiais do GitHub Security Lab para pesquisa de segurança e descoberta automatizada de vulnerabilidades. |
| **hallmark** | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Anti-AI-slop design skill for Claude Code, Cursor, and Codex. |
| **HexStrike AI** | [0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) | Servidor MCP avançado que conecta agentes de IA diretamente a ferramentas de segurança ofensiva e pentest. |
| **Home Assistant MCP** | [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) | Servidor MCP para configurar e automatizar o Home Assistant via Claude, ChatGPT e assistentes de IA. |
| **humanizer** | [blader/humanizer](https://github.com/blader/humanizer) | Agent skill that removes signs of AI-generated writing from text |
| **last30days-skill** | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | AI agent skill that researches any topic across Reddit, X, YouTube, HN, Polymarket, and the web - then synthesizes a grounded summary |
| **Marketing Skills** | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Coleção de skills de marketing (CRO, copywriting, SEO e growth) para Claude Code e agentes de IA. |
| **MCP for Blender** | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | Plugin e servidor MCP para controlar o Blender 3D diretamente via LLMs (criação de cenas, materiais e renderização por prompt). |
| **Motion Educator** | [zeative/motion-educator](https://github.com/zeative/motion-educator) | Skill de agente e motor de renderização para criação de vídeos educativos técnicos estilo teardown 3D via código. |
| **Ponytail** | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Harness e prompt de sistema para agentes de codificação pensarem com minimalismo e evitar complexidade excessiva. |
| **Rea** | [morluto/rea](https://github.com/morluto/rea) | Engenharia reversa automatizada com agentes de IA, capaz de dissecar desde comportamento de aplicações até descompilação de binários nativos. |
| **Repowise** | [repowise-dev/repowise](https://github.com/repowise-dev/repowise) | Inteligência e saúde de base de código via MCP: detecção de código morto, métricas git e documentação automática. |
| **Reverse Skill** | [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | Pacote de habilidades de engenharia reversa e pentest com roteamento de IA para Claude Code, Cursor, Cline e Kiro. |
| **Robotics Antigravity Plugin** | [google-deepmind/robotics-antigravity-plugin](https://github.com/google-deepmind/robotics-antigravity-plugin) | Plugin oficial do Google DeepMind com skills para fluxos agênticos de robótica em simulação e hardware real. |
| **Scientific Agent Skills** | [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | Biblioteca líder com mais de 170 skills e 100+ bases de dados científicas (biologia, química, medicina) para transformar agentes em pesquisadores autônomos. |
| **Security Audit Skill** | [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | Agent skill oficial da Cloudflare para coding agents realizarem auditorias automatizadas de segurança de ponta a ponta com achados estruturados e verificáveis. |
| **Skills for Engineers** | [mattpocock/skills](https://github.com/mattpocock/skills) | Conjunto de skills e workflows diretos para coding agents mantidos no diretório .agents. |
| **Skills Janitor** | [khendzel/skills-janitor](https://github.com/khendzel/skills-janitor) | Utilitário estilo Tinder para Claude Code e Codex: detecta skills e MCP servers não utilizados que poluem o contexto e remove com segurança. |
| **Social Media Research Skills** | [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | Skills para agentes de IA realizarem pesquisa de mercado, análise de tendências e mineração de comentários em redes sociais. |
| **Superpowers** | [obra/superpowers](https://github.com/obra/superpowers) | Framework de fluxos disciplinados para coding agents (planejamento, TDD e revisão sistemática). |
| **ui-ux-pro-max-skill** | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | An AI skill that provides design intelligence for building professional UI/UX across multiple platforms. |
| **unslop** | [heydamir/unslop](https://github.com/heydamir/unslop) | A Claude skill that turns vibecoded, AI-looking UI into a designed interface |
| **Video Shotcraft** | [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | AI video skill para Claude Code & Codex — vídeos de produto cinematográficos com Remotion. |

---

## 🤝 Contribuições

Contribuições são muito bem-vindas! Sinta-se à vontade para abrir uma issue ou enviar um Pull Request com novas ferramentas open-source relevantes.
