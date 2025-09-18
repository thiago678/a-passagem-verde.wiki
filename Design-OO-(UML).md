# Design OO (UML)

> **Conceitos exigidos:** Encapsulamento • Herança • Polimorfismo • Modularização • Concorrência • Persistência de Estado

## Classes e membros (resumo)

| Classe | Atributos (privados) | Métodos (públicos) | Observações |
|---|---|---|---|
| Character (base) | — | `falar(msg)`, `mover(destino)`, `gesticular()` | Base para humanos |
| Ana : Character | — | `falar()`, `motivarEquipe()` | Fala calma |
| Kadu : Character | — | `falar()`, `ajustarSensor()` | Humor e protótipos |
| EngBia : Character | — | `falar()`, `explicar()` | Mentora |
| Ze : Character | — | `falar()`, `orientarTransito()` | Caminhoneiro |
| Animal (abstrata) | — | `moverPorHabito()`, `reagirAAlerta()` | Base animal |
| Tamandua : Animal | — | `moverPorHabito()`, `reagirAAlerta()` | Notívago, anda lento |
| Jaguatirica : Animal | — | `moverPorHabito()`, `reagirAAlerta()` | Ágil, cautelosa |
| Tatu : Animal | — | `moverPorHabito()`, `reagirAAlerta()` | Faz pausas |
| Veiculo (base) | `velocidade:int` | `setVelocidade(v)`, `frear()` | Encapsula velocidade |
| Carro : Veiculo | — | `frear()` | Frenagem curta |
| Caminhao : Veiculo | — | `frear()` | Frenagem longa (polimor.) |
| SinalBicho | `sensibilidade:float` | `calibrar(s)`, `detectar(animal):bool` | Encapsula sensibilidade |
| SemaforoFauna | — | `vermelho()`, `amarelo()`, `verde()` | Controla fluxo |
| PainelContagem | `total:int` | `registrarTravessia()`, `getTotal():int` | Get-only do total |
| Ecoduto | — | `permitirPassagem(animal)` | Passarela verde |
| CercaGuia | — | `conduzir(animal)` | Direciona para o ecoduto |
| Ambiente | — | `carregarCenario(nome)` | Estrada, parque etc. |
| DiretorCena | — | `Cena01_Abertura()` … `Cena10_Fecho()` | Modularização por cena |
| EstadoParque (singleton) | `travessiasDia:int`, `ativacoes:int`, `calibracaoAtual:float` | `zerar()`, `salvar()`, `carregar()` | **Persistência** |
| FluxoRodovia | — | `moverVeiculos()`, `frearVeiculos()` | Utilitário |
| GestorFauna | — | `guiarParaEcoduto(animal)` | Utilitário |
| UIPlacar | — | `atualizar()` | Mostra `EstadoParque` |

## Relações (texto UML)
- **Herança:**  
  `Character → {Ana, Kadu, EngBia, Ze}`  
  `Animal → {Tamandua, Jaguatirica, Tatu}`  
  `Veiculo → {Carro, Caminhao}`
- **Associação:** `SinalBicho → SemaforoFauna` (aciona) • `SinalBicho … Animal` (observa)  
- **Composição do cenário:** `Ambiente` contém `Ecoduto`, `CercaGuia`, `SemaforoFauna`.
- **Dependências utilitárias:** `DiretorCena` usa `FluxoRodovia`, `GestorFauna`, `UIPlacar`.
- **Persistência:** `EstadoParque` é lido pelo `UIPlacar` em várias cenas.

## Polimorfismo (exemplos práticos)
- `Veiculo.frear()` → **Carro** reduz rápido; **Caminhao** usa easing e distância maior.  
- `Animal.reagirAAlerta()` → tamanduá aguarda; jaguatirica avança cauta; tatu faz pausa.  
- `Character.falar()` → tempos/entonações diferentes.

## Encapsulamento (exemplos)
- `Veiculo.velocidade` só altera por `setVelocidade(v)` (clamp ≤ limite).  
- `SinalBicho.sensibilidade` ajustada via `calibrar(s)`.  
- `PainelContagem.total` só cresce por `registrarTravessia()`.

## Sequência resumida (Cenas 7–8: travessia)
1. `FluxoRodovia.moverVeiculos()` roda continuamente.  
2. `SinalBicho.detectar(animal)` retorna verdadeiro → `SemaforoFauna.vermelho()`.  
3. **Em paralelo:** `FluxoRodovia.frearVeiculos()` • `GestorFauna.guiarParaEcoduto(animal)`.  
4. `PainelContagem.registrarTravessia()` e `UIPlacar.atualizar()`.  
5. Aguardar 2s → `SemaforoFauna.verde()` → fluxo retoma.
