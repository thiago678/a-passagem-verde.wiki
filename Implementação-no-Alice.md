
## Estrutura do projeto
- **Objetos**: `Ana`, `Kadu`, `EngBia`, `Ze`, `Tamandua`, `Jaguatirica`, `Tatu`, `Carro`, `Caminhao`, `SinalBicho`, `SemaforoFauna`, `Ecoduto`, `CercaGuia`, `PainelContagem`, `Ambiente`.
- **Diretor de cenas**: objeto `DiretorCena` com métodos `Cena01_Abertura()` … `Cena10_Fecho()`.
- **Singleton** `EstadoParque`: `travessiasDia`, `ativacoes`, `calibracaoAtual`.

## Convenções
- Tempos curtos (0.3–1.0 s) para gestos e fal falas.  
- Use **Do together / In parallel** sempre que houver fala + movimento + UI.  
- Freio do caminhão com easing (interpolação suave).

## Esqueleto (pseudocódigo)
EventoLoopRodovia():
doTogether:
FluxoRodovia.moverVeiculos()
if (SinalBicho.detectar(Animal)) then
doTogether:
SemaforoFauna.vermelho()
FluxoRodovia.frearVeiculos()
GestorFauna.guiarParaEcoduto(Animal)
PainelContagem.registrarTravessia()
EstadoParque.travessiasDia++
UIPlacar.atualizar()
esperar(2s)
SemaforoFauna.verde()


## Cena 1 (checklist de aceitação)
- [ ] Câmera apresenta rodovia + mata (2–3 s).  
- [ ] **Ana** pergunta; **EngBia** responde (fal falas curtas).  
- [ ] Carros ao fundo em loop suave (**Do together**).  
- [ ] Duração da cena ≈ **16 s**.

## Sensor (prova de conceito)
- `SinalBicho.calibrar(0.6)`  
- **Teste:** disparo por tempo/trigger invisível → semáforo vermelho 2 s → verde.  
- UI: `PainelContagem` no canto direito superior.

## Persistência
- Ao iniciar `Cena10_Fecho()`: ler `EstadoParque.travessiasDia` e exibir no placar final.

## Acessibilidade
- Legendas de fala e SFX principais (ex.: “[bipe do semáforo]”).  
- Volume sem picos; contraste de textos do placar.

## Organização de pastas
- `alice/` (projeto .a3p)  
- `docs/images/` (thumbnails `cena01.png` … `cena10.png`)  
- `uml/` (diagramas exportados ou o próprio `.md`)

## Cena 1 (checklist de aceitação)
- [ ] Câmera apresenta rodovia + mata (2–3 s).  
- [ ] **Ana** pergunta; **EngBia** responde (fal falas curtas).  
- [ ] Carros ao fundo em loop suave (**Do together**).  
- [ ] Duração da cena ≈ **16 s**.

## Sensor (prova de conceito)
- `SinalBicho.calibrar(0.6)`  
- **Teste:** disparo por tempo/trigger invisível → semáforo vermelho 2 s → verde.  
- UI: `PainelContagem` no canto direito superior.

## Persistência
- Ao iniciar `Cena10_Fecho()`: ler `EstadoParque.travessiasDia` e exibir no placar final.

## Acessibilidade
- Legendas de fala e SFX principais (ex.: “[bipe do semáforo]”).  
- Volume sem picos; contraste de textos do placar.

## Organização de pastas
- `alice/` (projeto .a3p)  
- `docs/images/` (thumbnails `cena01.png` … `cena10.png`)  
- `uml/` (diagramas exportados ou o próprio `.md`)
