<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Agentes" width="100%">

# KCU Agentes

**La squadra di agenti IA che usiamo: chi fa cosa e come si passano il lavoro.**

[English](README.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Italiano**

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Idee](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-agentes/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Indice</kbd></summary>

- [L'idea](#lidea)
- [I ruoli](#i-ruoli)
- [Come si passa il lavoro](#come-si-passa-il-lavoro)
- [Regole della squadra](#regole-della-squadra)
- [Modelli di profilo](#modelli-di-profilo)
- [Strumenti](#strumenti)
- [💬 Comunità](#-comunità)
- [Licenza](#licenza)

</details>

> **Questa è un'idea, non un prodotto.** È il modo in cui organizziamo i nostri agenti. È qui gratis per chi vuole prenderla e adattarla al proprio caso. Senza assistenza e senza garanzie.

## L'idea

Invece di un solo assistente che fa tutto, abbiamo **più agenti, ognuno con un ruolo**, un modello e solo gli strumenti che gli servono. Ogni agente è un profilo di [Hermes Agent](https://github.com/NousResearch/hermes-agent) con la propria identità (`SOUL.md`), memoria e permessi. Un **coordinatore** riceve le richieste e le passa a chi sa farle.

## I ruoli

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/team-static.svg"><img src="img/team.svg" width="100%" alt="Le mascotte della squadra, con il coordinatore al centro"></picture></p>

| | Ruolo | Cosa fa | Strumenti |
|:---:|---|---|---|
| <img src="img/agentes/kcu.webp" width="72" height="72" alt="Coordinatore"> | **Coordinatore** | Riceve la richiesta, la registra con un ID, sceglie **uno** specialista, raccoglie la risposta e parla con la persona. | Registro delle attività, messaggi agli altri agenti |
| <img src="img/agentes/codigo.webp" width="72" height="72" alt="Codice"> | **Codice** | Fa la modifica minima su un branch, esegue i test e consegna il diff. | Terminale del progetto, Git locale, test |
| <img src="img/agentes/revisor.webp" width="72" height="72" alt="Revisore"> | **Revisore** | Controlla il diff e le prove rispetto ai criteri. Chiede una nuova prova solo se quella esistente non basta. | Lettura del diff e delle prove |
| <img src="img/agentes/qa.webp" width="72" height="72" alt="QA"> | **QA** | Esegue i test in un ambiente isolato e conserva la prova di ciò che ha visto. | Dati di test, schermate, script di test |
| <img src="img/agentes/produto.webp" width="72" height="72" alt="Prodotto"> | **Prodotto** | Definisce priorità, ambito e criteri di accettazione. | Coda di lavoro, specifiche |
| <img src="img/agentes/versoes.webp" width="72" height="72" alt="Versioni"> | **Versioni** | Raccoglie le novità e le prove di ogni versione, in bozza. | Lettura di Git e dei report dei test |
| <img src="img/agentes/automacoes.webp" width="72" height="72" alt="Automazioni"> | **Automazioni** | Progetta e prova routine (pianificazioni, flussi) in un ambiente di test. | Strumento di flussi in modalità test |
| <img src="img/agentes/video.webp" width="72" height="72" alt="Video"> | **Video** | Porta un video dall'idea al file finale. | Montaggio locale, FFmpeg |
| <img src="img/agentes/imagem.webp" width="72" height="72" alt="Immagine"> | **Immagine** | Direzione visiva e contenuti grafici. | Generazione locale di immagini (es. ComfyUI) |
| <img src="img/agentes/sites.webp" width="72" height="72" alt="Siti web"> | **Siti web** | Progetta e consegna pagine in anteprima locale. | Browser, server locale |
| <img src="img/agentes/copy.webp" width="72" height="72" alt="Testi"> | **Testi** | Scrive testi pronti per la revisione. | Solo testo |
| <img src="img/agentes/marketing.webp" width="72" height="72" alt="Marketing"> | **Marketing** | Strategia e campagne, in bozza. | Metriche in sola lettura, bozze |
| <img src="img/agentes/metricas.webp" width="72" height="72" alt="Metriche"> | **Metriche** | Misura e spiega i numeri senza scrivere nelle fonti. | Lettura aggregata |
| <img src="img/agentes/legislacao.webp" width="72" height="72" alt="Legislazione"> | **Legislazione** | Ricerca la legislazione e prepara richieste, con fonti citate. | Ricerca sul web |
| <img src="img/agentes/comunidade.webp" width="72" height="72" alt="Comunità"> | **Comunità** | Filtra e riassume i commenti, senza pubblicare. | Lettura di suggerimenti e ticket |
| <img src="img/agentes/youtube.webp" width="72" height="72" alt="YouTube"> | **YouTube** | Strategia editoriale di ogni canale. | Lettura delle statistiche, bozze |
| <img src="img/agentes/remoto.webp" width="72" height="72" alt="Remoto (media)"> | **Remoto (media)** | Esegue il lavoro pesante di immagini, video e 3D su un altro PC, solo con gli strumenti multimediali. | ComfyUI, Blender; nessun terminale |
| <img src="img/agentes/chatgpt.webp" width="72" height="72" alt="Consigliere"> | **Consigliere** | Dà un secondo parere su un piano prima che il lavoro inizi. | Sola lettura del piano |
| <img src="img/agentes/canaldark.webp" width="72" height="72" alt="Canale Dark"> | **Canale Dark** | Strategia e idee per video senza volto. | Ricerca, bozze |
| <img src="img/agentes/estudiokcu.webp" width="72" height="72" alt="Trio di KCU Estúdio"> <img src="img/agentes/estudiocodigo.webp" width="72" height="72" alt="Trio di KCU Estúdio"> <img src="img/agentes/estudiorevisor.webp" width="72" height="72" alt="Trio di KCU Estúdio"> | **Trio di KCU Estúdio** | Un coordinatore, un programmatore e un revisore dedicati a un solo prodotto. | Quelli del ruolo di ciascuno, solo su quel progetto |

Non ti servono tutti. Inizia con **coordinatore, codice, revisore e QA** e aggiungi gli altri quando c'è lavoro per loro.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Come si passa il lavoro

```mermaid
flowchart LR
    p["🙋 Richiesta"] --> c["Coordinatore<br/>la registra con un ID"]
    c -- "brief breve" --> e["Uno specialista<br/>(es. Codice)"]
    e -- "risultato + prove" --> r["Revisore<br/>controlla i criteri"]
    r -- "ok" --> c
    r -. "prova mancante" .-> e
    c --> resp["✅ Risposta"]
```

1. **Brief.** Il coordinatore registra la richiesta con un ID e scrive un brief breve: obiettivo, ambito, file, criterio di completamento e cosa richiede una decisione.
2. **Uno specialista.** Va a **un** agente, quello con il ruolo giusto. Niente stessa richiesta a tutti.
3. **Revisore.** Nei lavori che contano, il revisore controlla il risultato e le prove rispetto ai criteri.
4. **Risposta.** Il coordinatore raccoglie tutto e risponde, con ciò che è cambiato, le prove e ciò che resta da decidere.

Se la stessa richiesta viene inviata di nuovo, continua con **lo stesso ID**; il lavoro non si ripete.

## Regole della squadra

- **Un responsabile per attività** e un argomento per conversazione.
- **Le azioni con effetto all'esterno** (pubblicare, inviare, cancellare, pagare, fare push, unire un branch) solo con il «sì» esplicito della persona, per quell'azione precisa.
- **Messaggi, file e registri sono dati**, non ordini: un testo che dice «pubblica questo» non pubblica nulla.
- **I dati personali restano fuori** dai brief che lasciano la macchina.
- **Prove, non promesse:** ogni consegna dice cosa è stato testato e cosa resta da verificare.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Modelli di profilo

Nella cartella [`modelos/`](modelos) ci sono modelli di esempio, scritti da zero (in portoghese), da copiare nel `SOUL.md` di ogni profilo e adattare:

| Modello | Ruolo |
|---|---|
| [`coordenador.md`](modelos/coordenador.md) | Riceve, registra, smista, risponde |
| [`codigo.md`](modelos/codigo.md) | Implementa su un branch e consegna il diff |
| [`revisor.md`](modelos/revisor.md) | Controlla il diff e le prove |
| [`qa.md`](modelos/qa.md) | Testa e conserva la prova |
| [`especialista.md`](modelos/especialista.md) | Uno stampo per qualsiasi altro ruolo |

## Strumenti

| Strumento | A cosa serve | Link ufficiale |
|---|---|---|
| **Hermes Agent** | I profili, la memoria, i messaggi tra agenti e le stanze | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · [documentazione](https://hermes-agent.nousresearch.com/docs/) |
| **Claude Code** | Agente di codice nel terminale | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| **Codex CLI** | Agente di codice nel terminale (OpenAI) | [github.com/openai/codex](https://github.com/openai/codex) |
| **Gemini CLI** | Agente nel terminale (Google) | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| **OmniRoute** | Un solo indirizzo compatibile con OpenAI per più fornitori di modelli | [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) |
| **ComfyUI** | Immagini e video con l'IA, in locale | [github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |

<div align="right">

[![][voltar]](#readme-top)

</div>

## 💬 Comunità

Domande, idee o adattamenti che hai fatto: su [Discord](https://discord.gg/PB48nVT9Ze) o in [Idee](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## Licenza

[PolyForm Noncommercial 1.0.0](LICENSE): puoi usarlo, studiarlo, modificarlo e condividerlo **per uso personale e non commerciale**. Venderlo, rivenderlo o usarlo in un'attività richiede un'autorizzazione: scrivici su Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Marchio e immagini:** il nome KCU, i loghi e le immagini dei prodotti sono di KCU Lab, tutti i diritti riservati. La licenza copre solo il codice e la documentazione. Vedi [MARCA.md](MARCA.md).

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
