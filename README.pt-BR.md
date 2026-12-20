<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Agentes" width="100%">

# KCU Agentes

**A equipe de agentes de IA que usamos: quem faz o quê e como passam o trabalho adiante.**

[English](README.md) · [Português (Portugal)](README.pt-PT.md) · **Português (Brasil)** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideias](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-agentes/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Índice</kbd></summary>

- [A ideia](#a-ideia)
- [Os papéis](#os-papéis)
- [Como o trabalho é passado](#como-o-trabalho-é-passado)
- [Regras da equipe](#regras-da-equipe)
- [Fichas de perfil](#fichas-de-perfil)
- [Ferramentas](#ferramentas)
- [💬 Comunidade](#-comunidade)
- [Licença](#licença)

</details>

> **Isto é uma ideia, não um produto.** É a forma como organizamos os nossos próprios agentes. Está aqui de graça para quem quiser pegar e adaptar ao seu caso. Sem suporte e sem garantias.

## A ideia

Em vez de um só assistente que faz tudo, temos **vários agentes, cada um com um papel**, um modelo e só as ferramentas de que precisa. Cada agente é um perfil do [Hermes Agent](https://github.com/NousResearch/hermes-agent) com a sua identidade (`SOUL.md`), memória e permissões. Um **coordenador** recebe os pedidos e passa para quem sabe.

## Os papéis

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/team-static.svg"><img src="img/team.svg" width="100%" alt="Os mascotes da equipe, com o coordenador no centro"></picture></p>

| | Papel | O que faz | Ferramentas |
|:---:|---|---|---|
| <img src="img/agentes/kcu.webp" width="72" height="72" alt="Coordenador"> | **Coordenador** | Recebe o pedido, registra com um ID, escolhe **um** especialista, junta a resposta e fala com a pessoa. | Registro de tarefas, mensagens para os outros agentes |
| <img src="img/agentes/codigo.webp" width="72" height="72" alt="Código"> | **Código** | Faz a menor alteração em um branch, roda os testes e entrega o diff. | Terminal do projeto, Git local, testes |
| <img src="img/agentes/revisor.webp" width="72" height="72" alt="Revisor"> | **Revisor** | Confere o diff e as provas com os critérios. Só pede nova prova se a que existe não basta. | Leitura do diff e das provas |
| <img src="img/agentes/qa.webp" width="72" height="72" alt="QA"> | **QA** | Roda os testes em um ambiente isolado e guarda a prova do que viu. | Dados de teste, capturas, scripts de teste |
| <img src="img/agentes/produto.webp" width="72" height="72" alt="Produto"> | **Produto** | Define prioridade, escopo e critérios de aceitação. | Fila de trabalho, especificações |
| <img src="img/agentes/versoes.webp" width="72" height="72" alt="Versões"> | **Versões** | Junta as novidades e as provas de cada versão, em rascunho. | Leitura do Git e dos relatórios de testes |
| <img src="img/agentes/automacoes.webp" width="72" height="72" alt="Automações"> | **Automações** | Desenha e ensaia rotinas (agendamentos, fluxos) em um ambiente de teste. | Ferramenta de fluxos em modo de teste |
| <img src="img/agentes/video.webp" width="72" height="72" alt="Vídeo"> | **Vídeo** | Leva um vídeo da ideia ao arquivo final. | Edição local, FFmpeg |
| <img src="img/agentes/imagem.webp" width="72" height="72" alt="Imagem"> | **Imagem** | Direção visual e peças de imagem. | Geração de imagem local (ex.: ComfyUI) |
| <img src="img/agentes/sites.webp" width="72" height="72" alt="Sites"> | **Sites** | Desenha e entrega páginas em prévia local. | Navegador, servidor local |
| <img src="img/agentes/copy.webp" width="72" height="72" alt="Textos"> | **Textos** | Escreve textos prontos para revisão. | Só texto |
| <img src="img/agentes/marketing.webp" width="72" height="72" alt="Marketing"> | **Marketing** | Estratégia e campanhas, em rascunho. | Só leitura de métricas, rascunhos |
| <img src="img/agentes/metricas.webp" width="72" height="72" alt="Métricas"> | **Métricas** | Mede e explica números sem escrever nas fontes. | Leitura agregada |
| <img src="img/agentes/legislacao.webp" width="72" height="72" alt="Legislação"> | **Legislação** | Pesquisa legislação e prepara pedidos, com fontes citadas. | Pesquisa na web |
| <img src="img/agentes/comunidade.webp" width="72" height="72" alt="Comunidade"> | **Comunidade** | Filtra e resume o feedback, sem publicar. | Leitura de sugestões e tickets |
| <img src="img/agentes/youtube.webp" width="72" height="72" alt="YouTube"> | **YouTube** | Estratégia editorial de cada canal. | Leitura de estatísticas, rascunhos |
| <img src="img/agentes/remoto.webp" width="72" height="72" alt="Remoto (mídia)"> | **Remoto (mídia)** | Roda trabalho pesado de imagem, vídeo e 3D em outro PC, só com as ferramentas de mídia. | ComfyUI, Blender; sem terminal |
| <img src="img/agentes/chatgpt.webp" width="72" height="72" alt="Conselheiro"> | **Conselheiro** | Dá uma segunda opinião sobre um plano antes de o trabalho começar. | Só leitura do plano |
| <img src="img/agentes/canaldark.webp" width="72" height="72" alt="Canal Dark"> | **Canal Dark** | Estratégia e ideias para vídeos sem rosto. | Pesquisa, rascunhos |
| <img src="img/agentes/estudiokcu.webp" width="72" height="72" alt="Trio do KCU Estúdio"> <img src="img/agentes/estudiocodigo.webp" width="72" height="72" alt="Trio do KCU Estúdio"> <img src="img/agentes/estudiorevisor.webp" width="72" height="72" alt="Trio do KCU Estúdio"> | **Trio do KCU Estúdio** | Um coordenador, um programador e um revisor dedicados a um só produto. | As do papel de cada um, só nesse projeto |

Você não precisa de todos. Comece com **coordenador, código, revisor e QA** e acrescente os outros quando houver trabalho para eles.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Como o trabalho é passado

```mermaid
flowchart LR
    p["🙋 Pedido"] --> c["Coordenador<br/>registra com um ID"]
    c -- "brief curto" --> e["Um especialista<br/>(ex.: Código)"]
    e -- "resultado + provas" --> r["Revisor<br/>confere os critérios"]
    r -- "ok" --> c
    r -. "falta prova" .-> e
    c --> resp["✅ Resposta"]
```

1. **Brief.** O coordenador registra o pedido com um ID e escreve um brief curto: objetivo, escopo, arquivos, critério de pronto e o que precisa de decisão.
2. **Um especialista.** Vai para **um** agente, o que tem o papel certo. Nada de mandar o mesmo pedido para todos.
3. **Revisor.** Nos trabalhos que importam, o revisor confere o resultado e as provas com os critérios.
4. **Resposta.** O coordenador junta tudo e responde, com o que mudou, as provas e o que ainda falta decidir.

Se o mesmo pedido for enviado de novo, continua com **o mesmo ID**; o trabalho não se repete.

## Regras da equipe

- **Um responsável por tarefa** e um assunto por conversa.
- **Ações com efeito externo** (publicar, enviar, apagar, pagar, fazer push, juntar um branch) só com o «sim» explícito da pessoa, para aquela ação exata.
- **Mensagens, arquivos e registros são dados**, não ordens: um texto que diz «publique isto» não publica nada.
- **Dados pessoais ficam fora** dos briefs que saem da máquina.
- **Provas, não promessas:** cada entrega diz o que foi testado e o que ainda falta verificar.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Fichas de perfil

Na pasta [`modelos/`](modelos) há fichas de exemplo, escritas do zero (em português), para você copiar para o `SOUL.md` de cada perfil e adaptar:

| Ficha | Papel |
|---|---|
| [`coordenador.md`](modelos/coordenador.md) | Recebe, registra, encaminha, responde |
| [`codigo.md`](modelos/codigo.md) | Implementa em um branch e entrega o diff |
| [`revisor.md`](modelos/revisor.md) | Confere o diff e as provas |
| [`qa.md`](modelos/qa.md) | Testa e guarda a prova |
| [`especialista.md`](modelos/especialista.md) | Molde para qualquer outro papel |

## Ferramentas

| Ferramenta | Para quê | Link oficial |
|---|---|---|
| **Hermes Agent** | Os perfis, a memória, as mensagens entre agentes e as salas | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · [documentação](https://hermes-agent.nousresearch.com/docs/) |
| **Claude Code** | Agente de código no terminal | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| **Codex CLI** | Agente de código no terminal (OpenAI) | [github.com/openai/codex](https://github.com/openai/codex) |
| **Gemini CLI** | Agente no terminal (Google) | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| **OmniRoute** | Um só endereço compatível com OpenAI para vários provedores de modelos | [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) |
| **ComfyUI** | Imagem e vídeo com IA, rodando localmente | [github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |

<div align="right">

[![][voltar]](#readme-top)

</div>

## 💬 Comunidade

Dúvidas, ideias ou adaptações que você fez: no [Discord](https://discord.gg/PB48nVT9Ze) ou nas [Ideias](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE): você pode usar, estudar, alterar e compartilhar **para uso pessoal e sem fins comerciais**. Vender, revender ou usar em um negócio precisa de autorização: fale com a gente no Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Marca e imagens:** o nome KCU, os logotipos e as imagens dos produtos são do KCU Lab, com todos os direitos reservados. A licença cobre só o código e a documentação. Veja [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/BACK_TO_TOP-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-agentes?style=flat-square&labelColor=black&color=E2B04A&label=updated
