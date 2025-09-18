# Planejamento

> **Objetivo desta sprint:** entregar uma animação de **3:00** (Corte A) no Alice + Wiki completa + vídeo explicativo (UML).

## Cronograma (D1–D12)

| Dia | Entrega principal | Tarefas | Responsáveis |
|---|---|---|---|
| D1 | Estrutura do repo e Wiki | criar páginas, README, pastas `docs/images`, `alice`, `uml` | Thiago |
| D2 | Storyboard textual fechado | revisar falas (6–8 palavras), tempos por cena | Roteiro Thiago e Lorenzo |
| D3 | Thumbnails Cenas 1–4 | quadros simples com setas; salvar em `docs/images/` | Arte Lorenzo |
| D4 | Modelos no Alice | importar estrada, veículos, 1 animal, passarela, cerca, semáforo | Alice (personagens) Thiago |
| D5 | Cena 1–3 no Alice | câmera+fala; maquete; sensor básico | Alice (personagens) Lorenzo |
| D6 | Cena 4–6 no Alice | teste do sensor; conflito; guiar à passarela | Alice (personagens)Lorenzo |
| D7 | Núcleo 7–8 | **Clímax** (travessia) + **Alívio** (verde volta) | Alice (personagens) + UI loreanzo |
| D8 | Cena 9–10 + polimento | placar/contador e tela final | UI/Placar Thiago |
| D9 | Acessibilidade | legendas, volume ok, contraste, sem picos | Arte & Som Thiago |
| D10 | UML + Wiki | páginas **Design OO (UML)** e **Implementação no Alice** | Documentação Thiago|
| D11 | Gravação do Vídeo (3–5 min) | cortes do Alice + narração | Documentação Thiago |
| D12 | Revisão final | checagem edital, tempo 3:00, links, changelog | Thiago e LOre |

### Gantt (Mermaid)
```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title Sprint — A Passagem Verde (12 dias)
    section Roteiro
    Storyboard textual      :done,    s1, 2025-09-05, 2d
    Thumbnails 1–4          :active,  s2, 2025-09-15, 1d
    section Alice
    Setup + assets          :        a1, 2025-09-21, 1d
    Cenas 1–6               :        a2, 2025-09-22, 2d
    Núcleo 7–8              :        a3, 2025-09-24, 1d
    Cenas 9–10 + polir      :        a4, 2025-09-25, 1d
    section Documentação
    UML + Wiki              :        d1, 2025-09-26, 1d
    Vídeo                   :        d2, 2025-09-27, 1d
    Revisão final           :        d3, 2025-09-28, 1d
