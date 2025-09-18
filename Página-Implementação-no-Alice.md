# Implementação no Alice

## Estrutura do projeto
- **Objetos**: `Ana`, `Kadu`, `EngBia`, `Ze`, `Tamandua`, `Jaguatirica`, `Tatu`, `Carro`, `Caminhao`, `SinalBicho`, `SemaforoFauna`, `Ecoduto`, `CercaGuia`, `PainelContagem`, `Ambiente`.
- **Diretor de cenas**: objeto `DiretorCena` com métodos `Cena01_Abertura()` … `Cena10_Fecho()`.
- **Singleton** `EstadoParque`: `travessiasDia`, `ativacoes`, `calibracaoAtual`.

## Convenções
- Tempos curtos (0.3–1.0 s) para gestos e fal falas.  
- Use **Do together / In parallel** sempre que houver fala + movimento + UI.  
- Freio do caminhão com easing (interpolação suave).

## Esqueleto (pseudocódigo)
