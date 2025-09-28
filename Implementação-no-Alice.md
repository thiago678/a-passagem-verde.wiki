
## Estrutura do projeto
- **Objetos**: `Ana`, `Kadu`, `EngBia`, `Ze`, `Vaca`, `Jaguatirica`, `Gato`, `Carro`, `Caminhao`, `SinalBicho`, `SemaforoFauna`, `Ecoduto`, `CercaGuia`, `PainelContagem`, `Ambiente`.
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
- `uml/` (diagramas d proprio git)

## 🧠 Aplicação dos Conceitos de Orientação a Objetos na Animação (Alice)

- **Encapsulamento:** Cada objeto (carro, animal, alienígena) tem seus próprios métodos e atributos, como `andar()`, `mudarCor()` ou `voar()`, controlando suas ações de forma independente.  
- **Herança:** Todos os carros herdaram o método `andar_carro()` da classe `Automobilismo`, compartilhando o mesmo comportamento.  
- **Polimorfismo:** O mesmo método (`andar`) foi usado por diferentes objetos, mas com ações diferentes, dependendo do tipo de objeto.  
- **Modularização:** A animação foi dividida em partes (módulos) com funções específicas, como travessia da ponte ou fala do alienígena, facilitando a organização.  
- **Concorrência:** Alguns objetos realizaram ações ao mesmo tempo, como carros andando juntos ou animais mudando de cor simultaneamente.  
- **Persistência de Estado:** As mudanças feitas nos objetos (como a velocidade constante dos carros) foram mantidas até o final da animação.  

