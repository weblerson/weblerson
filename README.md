<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:00bfbf&height=180&section=header&text=William%20Silva&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=Engenheiro%20de%20Software%20%E2%80%A2%20Sistemas%2C%20Backend%20%26%20Embarcados&descSize=16&descAlignY=58" alt="William Silva Header" />
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/williamyrl">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <img src="https://img.shields.io/badge/Eldorado-Instituto%20de%20Pesquisas-0f172a?style=for-the-badge&logo=briefcase&logoColor=00bfbf" alt="Instituto de Pesquisas Eldorado" />
  <img src="https://img.shields.io/badge/Manaus%2C%20AM-Brasil-1e293b?style=for-the-badge&logo=googlemaps&logoColor=00bfbf" alt="Manaus, AM" />
  <img src="https://komarev.com/ghpvc/?username=weblerson&color=00bfbf&style=for-the-badge&label=VISITAS" alt="Visitas ao perfil" />
</div>

<br />

Desenvolvedor de Software no **Instituto de Pesquisas Eldorado** e graduando em Engenharia da Computação (Manaus, AM). Atuo na construção de sistemas de ponta a ponta — desde **aplicações desktop nativas com simulação física 3D em Rust** e **hardware/firmware embarcado (ESP32, ESP-NOW, UWB)** até **APIs backend resilientes (Go, Java/Spring, Python)** e **pipelines de IA/RAG**.

---

## Em Desenvolvimento Agora

Projetos principais em que venho trabalhando ativamente:

### 1. Amigurumi Studio — CAD 3D & Pattern IDE em Rust
> **Status:** `v0.2.0` · **Repositório privado** (`LicenseRef-Proprietary`)

Aplicação desktop nativa e multiplataforma (Linux, Windows e macOS) para criação de receitas de crochê/amigurumi com **simulação física 3D em tempo real** e **autoria bidirecional (`Modelagem 3D ⇄ Receita`)**, construída em **100% Rust** sem overhead de Chromium/WebView.

- **Arquitetura em 6 crates:** `amigurumi-ir` (`Amigurumi IR v0.4` multi-peça, histórico `Undo/Redo`, diagnósticos `AMG-*`), `amigurumi-syntax` (lexer/parser/transpiler `EN-US`, `EN-UK` e `PT-BR` com fuzzing via `proptest`), `amigurumi-inverse` (motor inverso `3D → Receita` com splines Fritsch-Carlson e quantizador DP), `amigurumi-physics` (solver XPBD assíncrono com `criterion` e repulsão espacial `O(V)`), `amigurumi-io` (persistência atômica `.amig` ZIP e cache binário `AMIGSC01` `< 50 ms`) e `amigurumi-app` (`Bevy 0.20` + `egui_dock`).
- **Capacidades implementadas:** criação freeform de personagens multi-peça, espelhamento `Make 2`, gizmos 3D de escultura/montagem, pincel de cores e bordado 3D, painéis planos (`FlatRows`) e scrubber de construção ponto a ponto.

---

### 2. [V2V Proximity System](https://github.com/weblerson/v2v) — Comunicação Veículo-a-Veículo
> **Stack:** `C++ (ESP32 / PlatformIO)` · `Go (Bubble Tea TUI)` · `KiCad PCB` · `ESP-NOW` · `UWB DWM1000`

Plataforma embarcada para detecção de proximidade e frenagem entre veículos em tempo real, operando diretamente por rádio de curto alcance **sem depender de nuvem, roteadores ou rede celular**.

- **Hardware dedicado (`pcb/`):** placa projetada em **KiCad** integrando `ESP32 DevKit V1`, IMU `MPU6050` (I²C) e barramento para GPS `NEO-6M` / módulo UWB `DWM1000`.
- **Firmware em tempo real (`firmware/`):** difusão via **ESP-NOW**, classificação de movimento (`IDLE`, `ACCELERATING`, `BRAKING`) com média móvel e histerese, e arquitetura intercambiável `PositionHandler` evoluindo de GPS (Haversine) para **UWB *Two-Way Ranging*** (~10 cm de precisão).
- **Monitor Radar 360° (`monitor/`):** aplicação TUI em **Go** (`Bubble Tea` + `Lipgloss`) que consome telemetria NDJSON via USB serial (ou `--mock`) e classifica vizinhos em zonas de risco (`< 5 m`, `5–20 m`, `> 20 m`).

---

### 3. [Xingoligor](https://github.com/weblerson/xingoligor-stack) — Microblogging Full-Stack
> **Stack:** `Java 25` · `Spring Boot 4.2` · `Angular 22` · `Tailwind CSS v4` · `PostgreSQL` · `Flyway`

Aplicação web estilo microblogging em que cada publicação dispara um e-mail correspondente, construída propositalmente **sem assistência de IA** para exercitar domínio direto de arquitetura, integrações e modelagem de dados.

- **Backend (`xingoligor/`):** Spring Boot 4.2, Spring Security, Spring Data JPA, Validation, Actuator, migrações com Flyway e PostgreSQL.
- **Frontend (`xingoligor-app/`):** Angular 22, Tailwind CSS v4, Vitest e modelagem de entidades documentada em Draw.io.

---

## Projetos Publicados em Destaque

### Sistemas, IA & Backend

| Projeto | Stack | Descrição |
| :--- | :--- | :--- |
| **[auraflow](https://github.com/weblerson/auraflow)** | `Go 1.25` · `Redis` · `Telegram API` | Bot no Telegram para organização e consulta segura de boletos, com estado em Redis e armazenamento criptografado. |
| **[legal-assistant](https://github.com/weblerson/legal-assistant)** | `Python` · `Flask async` · `Google ADK` · `RAGFlow` · `PostgreSQL` · `Redis` · `Aiogram` | Assistente jurídico baseado em agentes e RAG, com servidor assíncrono, cliente Telegram e stack Docker/Nginx/Nix. |
| **[based-rag](https://github.com/weblerson/based-rag)** | `Go 1.25` · `Docker` · `MinerU` | Engine CLI experimental em Go para ingestão e parsing documental voltada a pipelines de RAG. |
| **[picpay-desafio-backend](https://github.com/weblerson/picpay-desafio-backend)** | `Java` · `Spring` · `PostgreSQL` · `H2` · `Docker` · `Swagger` | Resolução do desafio técnico de transferências do PicPay com perfis Docker Compose isolados para testes e desenvolvimento. |
| **[lapassion-service](https://github.com/weblerson/lapassion-service)** & **[app](https://github.com/weblerson/lapassion-app)** | `Python` · `Flask` · `Gunicorn` · `Nginx` · `Android (Java)` | Serviço backend containerizado integrado a aplicativo Android nativo. |

### Full-Stack, Sistemas Distribuídos & IoT

| Projeto | Stack | Descrição |
| :--- | :--- | :--- |
| **[Vue-DRF](https://github.com/weblerson/Vue-DRF)** ★4 | `Vue.js` · `Django REST Framework` · `Nginx` · `Docker` | Monorepo full-stack desacoplado servindo API DRF e SPA Vue.js atrás de proxy reverso Nginx. |
| **[bra-back](https://github.com/weblerson/bra-back)** ★1 & **[premens-app](https://github.com/weblerson/premens-app)** | `Python` · `Django Ninja` · `Celery` · `Redis` · `PostgreSQL` · `Flutter/Dart` | Backend autenticado via JWT + filas assíncronas e app mobile do projeto BRA Premens (monitoramento de prensa eletromecânica). |
| **[CertificateGen](https://github.com/weblerson/CertificateGen)** | `Python` · `Django` · `Celery` · `Redis` | Geração assíncrona de documentos para prática de processamento distribuído com filas. |
| **[TurnLED-IoT](https://github.com/weblerson/TurnLED-IoT)** & **[demomanager](https://github.com/weblerson/demomanager)** | `C++ (IoT)` · `Java 17` · `JavaFX` | Controle remoto de hardware IoT e aplicação desktop para apresentações comerciais. |

### Base Acadêmica & Engenharia de Sistemas

| Projeto | Stack | Descrição |
| :--- | :--- | :--- |
| **[analisador_lexico](https://github.com/weblerson/analisador_lexico)** | `C` | Implementação de analisador léxico em C puro para a disciplina de Compiladores. |
| **[testes_de_software](https://github.com/weblerson/testes_de_software)** | `Python` · `pytest` · `Web` | Suítes de testes unitários/integração e geração de relatórios automatizados de QA. |
| **[banco_do_abreu](https://github.com/weblerson/banco_do_abreu)** ★1 & **[TRPL-Ex](https://github.com/weblerson/TRPL-Ex)** ★1 | `Rust` | Primeiros projetos e exercícios práticos de sistemas em Rust (2023). |

---

## Stack Tecnológica

| Domínio | Tecnologias |
| :--- | :--- |
| **Sistemas, 3D & Embarcados** | ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) ![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32%20%2F%20PlatformIO-E7352C?style=flat-square&logo=espressif&logoColor=white) ![KiCad](https://img.shields.io/badge/KiCad-314CB0?style=flat-square&logo=kicad&logoColor=white) `Bevy` `egui` `proptest` `criterion` |
| **Backend & APIs** | ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![Django](https://img.shields.io/badge/Django%20%2F%20DRF-092E20?style=flat-square&logo=django&logoColor=white) |
| **Frontend & Mobile** | ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) ![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) |
| **Dados, IA & Infra** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) `Google ADK` `RAGFlow` |

---

## Evolução Técnica

```text
2022–2023  ▸  Fundações Web, IoT & Filas Assíncronas (BRA Premens, Vue-DRF, PicPay Backend, Rust)
2025       ▸  IA Aplicada, Agentes/RAG & Mobile (legal-assistant, lapassion)
2026       ▸  Sistemas Nativos, Embarcados & Baixo Nível (Amigurumi Studio, V2V, auraflow, based-rag, xingoligor)
```

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00bfbf,100:0f172a&height=100&section=footer" alt="William Silva Footer" />
</div>
