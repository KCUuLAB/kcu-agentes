<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Agentes" width="100%">

# KCU Agentes

**Das Team aus KI-Agenten, das wir einsetzen: wer was macht und wie die Arbeit weitergegeben wird.**

[English](README.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Italiano](README.it.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideen](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-agentes/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Inhalt</kbd></summary>

- [Die Idee](#die-idee)
- [Die Rollen](#die-rollen)
- [Wie die Arbeit weitergegeben wird](#wie-die-arbeit-weitergegeben-wird)
- [Regeln des Teams](#regeln-des-teams)
- [Profilvorlagen](#profilvorlagen)
- [Werkzeuge](#werkzeuge)
- [💬 Community](#-community)
- [Lizenz](#lizenz)

</details>

> **Das ist eine Idee, kein Produkt.** So organisieren wir unsere eigenen Agenten. Sie steht hier kostenlos für alle, die sie übernehmen und anpassen möchten. Ohne Support und ohne Gewähr.

## Die Idee

Statt eines Assistenten, der alles macht, haben wir **mehrere Agenten, jeder mit einer Rolle**, einem Modell und nur den Werkzeugen, die er braucht. Jeder Agent ist ein Profil von [Hermes Agent](https://github.com/NousResearch/hermes-agent) mit eigener Identität (`SOUL.md`), Gedächtnis und Rechten. Ein **Koordinator** nimmt die Anfragen an und gibt sie an den weiter, der sich auskennt.

## Die Rollen

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/team-static.svg"><img src="img/team.svg" width="100%" alt="Die Maskottchen des Teams, mit dem Koordinator in der Mitte"></picture></p>

| | Rolle | Was sie macht | Werkzeuge |
|:---:|---|---|---|
| <img src="img/agentes/kcu.webp" width="72" height="72" alt="Koordinator"> | **Koordinator** | Nimmt die Anfrage an, erfasst sie mit einer ID, wählt **einen** Spezialisten, stellt die Antwort zusammen und spricht mit der Person. | Aufgabenprotokoll, Nachrichten an die anderen Agenten |
| <img src="img/agentes/codigo.webp" width="72" height="72" alt="Code"> | **Code** | Macht die kleinste Änderung auf einem Branch, führt die Tests aus und übergibt den Diff. | Projektterminal, lokales Git, Tests |
| <img src="img/agentes/revisor.webp" width="72" height="72" alt="Prüfer"> | **Prüfer** | Prüft Diff und Belege anhand der Kriterien. Verlangt nur dann neue Belege, wenn die vorhandenen nicht reichen. | Lesen von Diff und Belegen |
| <img src="img/agentes/qa.webp" width="72" height="72" alt="QA"> | **QA** | Führt die Tests in einer isolierten Umgebung aus und bewahrt den Beleg dessen auf, was er gesehen hat. | Testdaten, Screenshots, Testskripte |
| <img src="img/agentes/produto.webp" width="72" height="72" alt="Produkt"> | **Produkt** | Legt Priorität, Umfang und Abnahmekriterien fest. | Arbeitsliste, Spezifikationen |
| <img src="img/agentes/versoes.webp" width="72" height="72" alt="Versionen"> | **Versionen** | Sammelt Neuerungen und Belege jeder Version als Entwurf. | Lesen von Git und Testberichten |
| <img src="img/agentes/automacoes.webp" width="72" height="72" alt="Automatisierungen"> | **Automatisierungen** | Entwirft und probt Abläufe (Zeitpläne, Workflows) in einer Testumgebung. | Workflow-Werkzeug im Testmodus |
| <img src="img/agentes/video.webp" width="72" height="72" alt="Video"> | **Video** | Bringt ein Video von der Idee zur fertigen Datei. | Lokaler Schnitt, FFmpeg |
| <img src="img/agentes/imagem.webp" width="72" height="72" alt="Bild"> | **Bild** | Visuelle Leitung und Bildmaterial. | Lokale Bilderzeugung (z. B. ComfyUI) |
| <img src="img/agentes/sites.webp" width="72" height="72" alt="Websites"> | **Websites** | Gestaltet und liefert Seiten in einer lokalen Vorschau. | Browser, lokaler Server |
| <img src="img/agentes/copy.webp" width="72" height="72" alt="Texte"> | **Texte** | Schreibt Texte, die bereit zur Durchsicht sind. | Nur Text |
| <img src="img/agentes/marketing.webp" width="72" height="72" alt="Marketing"> | **Marketing** | Strategie und Kampagnen als Entwurf. | Kennzahlen nur lesend, Entwürfe |
| <img src="img/agentes/metricas.webp" width="72" height="72" alt="Kennzahlen"> | **Kennzahlen** | Misst und erklärt Zahlen, ohne in die Quellen zu schreiben. | Zusammengefasste Daten lesen |
| <img src="img/agentes/legislacao.webp" width="72" height="72" alt="Recht"> | **Recht** | Recherchiert Gesetze und bereitet Anträge vor, mit Quellenangaben. | Websuche |
| <img src="img/agentes/comunidade.webp" width="72" height="72" alt="Community"> | **Community** | Filtert und fasst Rückmeldungen zusammen, ohne zu veröffentlichen. | Lesen von Vorschlägen und Tickets |
| <img src="img/agentes/youtube.webp" width="72" height="72" alt="YouTube"> | **YouTube** | Redaktionelle Strategie für jeden Kanal. | Lesen von Statistiken, Entwürfe |
| <img src="img/agentes/remoto.webp" width="72" height="72" alt="Remote (Medien)"> | **Remote (Medien)** | Erledigt schwere Bild-, Video- und 3D-Arbeit auf einem anderen PC, nur mit den Medienwerkzeugen. | ComfyUI, Blender; kein Terminal |
| <img src="img/agentes/chatgpt.webp" width="72" height="72" alt="Berater"> | **Berater** | Gibt eine zweite Meinung zu einem Plan, bevor die Arbeit beginnt. | Nur den Plan lesen |
| <img src="img/agentes/canaldark.webp" width="72" height="72" alt="Dark-Kanal"> | **Dark-Kanal** | Strategie und Ideen für Videos ohne Gesicht. | Recherche, Entwürfe |
| <img src="img/agentes/estudiokcu.webp" width="72" height="72" alt="KCU-Estúdio-Trio"> <img src="img/agentes/estudiocodigo.webp" width="72" height="72" alt="KCU-Estúdio-Trio"> <img src="img/agentes/estudiorevisor.webp" width="72" height="72" alt="KCU-Estúdio-Trio"> | **KCU-Estúdio-Trio** | Ein Koordinator, ein Programmierer und ein Prüfer für ein einziges Produkt. | Die der jeweiligen Rolle, nur in diesem Projekt |

Du brauchst nicht alle. Beginne mit **Koordinator, Code, Prüfer und QA** und nimm die anderen dazu, wenn es Arbeit für sie gibt.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Wie die Arbeit weitergegeben wird

```mermaid
flowchart LR
    p["🙋 Anfrage"] --> c["Koordinator<br/>erfasst sie mit einer ID"]
    c -- "kurzes Briefing" --> e["Ein Spezialist<br/>(z. B. Code)"]
    e -- "Ergebnis + Belege" --> r["Prüfer<br/>prüft die Kriterien"]
    r -- "ok" --> c
    r -. "Beleg fehlt" .-> e
    c --> resp["✅ Antwort"]
```

1. **Briefing.** Der Koordinator erfasst die Anfrage mit einer ID und schreibt ein kurzes Briefing: Ziel, Umfang, Dateien, wann es fertig ist und was entschieden werden muss.
2. **Ein Spezialist.** Sie geht an **einen** Agenten, den mit der passenden Rolle. Dieselbe Anfrage wird nicht an alle geschickt.
3. **Prüfer.** Bei wichtiger Arbeit gleicht der Prüfer Ergebnis und Belege mit den Kriterien ab.
4. **Antwort.** Der Koordinator führt alles zusammen und antwortet: was sich geändert hat, die Belege und was noch offen ist.

Wird dieselbe Anfrage erneut geschickt, läuft sie unter **derselben ID** weiter; die Arbeit wird nicht wiederholt.

## Regeln des Teams

- **Eine verantwortliche Stelle pro Aufgabe** und ein Thema pro Unterhaltung.
- **Aktionen mit Außenwirkung** (veröffentlichen, senden, löschen, bezahlen, pushen, einen Branch zusammenführen) nur mit dem ausdrücklichen „Ja“ der Person, für genau diese Aktion.
- **Nachrichten, Dateien und Protokolle sind Daten**, keine Befehle: Ein Text mit „veröffentliche das“ veröffentlicht nichts.
- **Persönliche Daten bleiben draußen** aus Briefings, die den Rechner verlassen.
- **Belege statt Versprechen:** Jede Lieferung sagt, was getestet wurde und was noch zu prüfen ist.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Profilvorlagen

Im Ordner [`modelos/`](modelos) liegen Beispielvorlagen, von Grund auf geschrieben (auf Portugiesisch), die du in die `SOUL.md` jedes Profils kopieren und anpassen kannst:

| Vorlage | Rolle |
|---|---|
| [`coordenador.md`](modelos/coordenador.md) | Nimmt an, erfasst, leitet weiter, antwortet |
| [`codigo.md`](modelos/codigo.md) | Setzt auf einem Branch um und übergibt den Diff |
| [`revisor.md`](modelos/revisor.md) | Prüft Diff und Belege |
| [`qa.md`](modelos/qa.md) | Testet und bewahrt den Beleg auf |
| [`especialista.md`](modelos/especialista.md) | Eine Form für jede andere Rolle |

## Werkzeuge

| Werkzeug | Wofür | Offizieller Link |
|---|---|---|
| **Hermes Agent** | Die Profile, das Gedächtnis, die Nachrichten zwischen Agenten und die Räume | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · [Dokumentation](https://hermes-agent.nousresearch.com/docs/) |
| **Claude Code** | Coding-Agent im Terminal | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| **Codex CLI** | Coding-Agent im Terminal (OpenAI) | [github.com/openai/codex](https://github.com/openai/codex) |
| **Gemini CLI** | Agent im Terminal (Google) | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| **OmniRoute** | Eine einzige OpenAI-kompatible Adresse für mehrere Modellanbieter | [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) |
| **ComfyUI** | KI-Bilder und -Videos, lokal ausgeführt | [github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |

<div align="right">

[![][voltar]](#readme-top)

</div>

## 💬 Community

Fragen, Ideen oder eigene Anpassungen: auf [Discord](https://discord.gg/PB48nVT9Ze) oder unter [Ideen](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## Lizenz

[PolyForm Noncommercial 1.0.0](LICENSE): Du darfst es **für den persönlichen, nicht kommerziellen Gebrauch** nutzen, studieren, ändern und teilen. Verkauf, Weiterverkauf oder Einsatz in einem Unternehmen braucht eine Genehmigung: Schreib uns auf Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Marke und Bilder:** Der Name KCU, die Logos und die Produktbilder gehören KCU Lab, alle Rechte vorbehalten. Die Lizenz gilt nur für Code und Dokumentation. Siehe [MARCA.md](MARCA.md).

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
