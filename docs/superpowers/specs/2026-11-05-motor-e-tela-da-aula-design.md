# Motor da aula e tela da TV — design

> Subprojeto 1 de 4 da aula de cycling do GymHeart.
> Brainstorm em 05/11/2026 e 06/11/2026. Origem: `NOTAS_SESSAO_2026-11-05.md`.
> Status: **aguardando revisão**.

## 1. Objetivo

Construir o **motor da aula** (regras de zona, ranking, calorias e alerta) e as **telas da TV** (configuração, monitoramento, ranking e resumo), alimentados por um **simulador** de pulseiras e por um **JSON local** de alunos.

O subprojeto está pronto quando uma aula completa de 60 min roda no Windows com 20 alunos simulados, as quatro telas funcionam e todas as regras deste documento têm testes no Core.

### Fora deste subprojeto

- Bluetooth real (subprojeto 4; depende da TV física).
- Backend, `GymSettings`, cadastro de aluno e consentimentos (subprojeto 2).
- Sincronização TV ↔ backend, outbox e SQLite (subprojeto 3).
- Modo "contra você mesmo", meta coletiva, pausa da aula e ícone de bateria.

## 2. Regras de produto

### 2.1 Zonas

- `%FCmáx = bpm / hrMax`. O `hrMax` vem pronto para cada aluno (ver 3.3).
- Zonas padrão:

| Zona | Faixa |
|---|---|
| Z1 | < 60% |
| Z2 | 60–70% |
| Z3 | 70–80% |
| Z4 | 80% até a entrada do limite (92%) |
| Acima | ≥ entrada do limite |

- Os limites de faixa seguem a configuração da academia (seção 2.7). Cada limite é inclusivo embaixo e exclusivo em cima.
- **"Acima" nunca conta como zona certa**, em nenhum modo.
- A contagem de tempo usa a **zona instantânea**, não o estado do alerta. Um aluno que está em "Limite" mas já caiu para 90% está em Z4 e conta como zona certa.

### 2.2 Consistência (métrica do ranking)

- `consistência = tempo na zona certa / tempo decorrido da aula`.
- O tempo decorrido conta a partir do início da aula, que é quando o instrutor aperta "Iniciar". Quem chega atrasado começa perdendo o tempo que faltou.
- **Sem sinal conta como fora da zona.** Isso impede a trapaça de tirar a pulseira.
- **Desempate:** maior tempo em Z4. Se empatar de novo, vence o menor número de pulseira (determinístico).

### 2.3 Modos de aula

O instrutor escolhe o modo na SetupPage:

| Modo | Zona certa | Ranking | Desempate |
|---|---|---|---|
| **Consistência** (padrão) | As zonas "boas" da configuração (padrão Z3 + Z4) | % individual | Tempo em Z4 |
| **Zona-alvo** | Uma zona Z1–Z4 escolhida pelo instrutor, que pode trocá-la pelo controle durante a aula. Começa em Z3. | % individual | Tempo em Z4 |
| **Times** (2 ou 3 times) | As zonas "boas" | Média dos % dos membros | Maior % individual do time |

- **Zona-alvo:** cada intervalo é avaliado com a zona-alvo vigente naquele instante.
- **Times:** cada aluno é atribuído ao time com **menos membros** no momento da primeira leitura válida. Em caso de empate, vai para o time de menor índice. Isso equivale a alternar na entrada, e os atrasados completam o time menor. A atribuição não muda durante a aula.

### 2.4 Opt-out do ranking

- `showInRanking = false`: o card aparece normalmente na tela de monitoramento, mas o apelido não entra na lista do ranking.
- No modo Times, o % do aluno **conta** para a média do time.

### 2.5 Alerta de limite

É uma máquina de estados por aluno:

```
Normal --(≥ 10 s seguidos com %FCmáx ≥ 92%)--> Limite
Limite --(%FCmáx < 88%)--> Normal
Limite --(≥ 60 s contínuos em Limite)--> Escalado
Escalado --(%FCmáx < 88%)--> Normal
```

- A contagem dos 10 s zera quando o `%FCmáx` cai abaixo da entrada do limite.
- Leituras sem sinal não avançam o alerta. Depois de 10 s sem sinal, o aluno volta para Normal.
- **Escalado:** o card sobe para a primeira posição da grade. Se houver vários escalados, o mais antigo fica primeiro.
- O texto na tela é o configurado (padrão "Limite"). Nunca usar "perigo" nem termos médicos.

### 2.6 Calorias (estimativa)

- `kcal/min = kcalCoefA + kcalCoefB · bpm`. Os coeficientes vêm prontos (Keytel 2005, calculados no backend).
- A caloria só é acumulada quando `%FCmáx > 50%`. Um resultado negativo é tratado como zero.
- Sem coeficientes (`null`), o card não mostra kcal.
- A tela sempre trata o valor como estimativa (rótulo "kcal (est.)" no resumo).
- O Core **não** contém a fórmula de Keytel, porque a TV nunca recebe idade, peso nem sexo. A fórmula existe só num helper de testes e do simulador, para gerar coeficientes realistas.

### 2.7 Configurações da aula

| Configuração | Padrão | Faixa permitida |
|---|---|---|
| Limites Z1/Z2, Z2/Z3, Z3/Z4 | 60 / 70 / 80% | 50–95%, estritamente crescentes e menores que a entrada do limite |
| Zonas "boas" | Z3 + Z4 | qualquer combinação não vazia de Z1–Z4 |
| Entrada do limite | 92% | 85–100% |
| Saída do limite | 88% | de 2 a 10 pontos abaixo da entrada |
| Confirmação do alerta | 10 s | 5–30 s |
| Escalar após | 60 s | 30–300 s |
| FCmáx sem idade | 185 bpm | 160–210 (aplicada pelo backend; a TV só recebe `hrMax`) |
| Duração padrão da aula | 60 min | 15–120 min, de 5 em 5 |
| Modo padrão | Consistência | consistência / zona-alvo / times |
| Tamanho do ranking | Top 5 | 3–10 |
| Mostrar calorias | Sim | sim / não |
| Texto do alerta | "Limite" | 1–12 caracteres |

- **Snapshot:** as configurações ficam congeladas ao iniciar a aula.
- **Configuração inválida**, em qualquer campo: a TV descarta a configuração inteira, usa todos os padrões e mostra um aviso na SetupPage. Não há mistura campo a campo.
- Ficam fixos no código: BPM válido entre 30 e 230, teto de 5 s entre leituras e 10 s para considerar "sem sinal".

## 3. Arquitetura

### 3.1 Projetos

```
gymheart-tv/
├── GymHeart.Tv.sln
├── src/GymHeart.Tv.Core/          ← C# puro (net10.0), sem dependência de MAUI
│   ├── Settings/      ClassSettings, ClassSettingsDefaults, ClassSettingsValidator
│   ├── Participants/  Participant
│   ├── Metrics/       ZoneCalculator, ConsistencyTracker, CalorieAccumulator, LimitAlertDetector
│   ├── Ranking/       IRankingMode, ConsistencyMode, TargetZoneMode, TeamsMode, TeamAssigner
│   ├── Session/       ClassSession, DashboardSnapshot, ClassSummary, LiveScreenState
│   ├── Layout/        GridLayoutCalculator
│   ├── Sources/       IHeartRateSource, HeartRateReading, SimulatedHeartRateSource, SimulationProfiles
│   └── Abstractions/  IClock, SystemClock, IClassDataProvider
├── src/GymHeart.Tv/               ← app MAUI (net10.0-android; net10.0-windows10.0.19041.0)
│   ├── Views/         SetupPage, LivePage (monitoramento + ranking), SummaryPage
│   ├── Drawing/       ParticipantCardDrawable, GaugeDrawable, RankingDrawable, Palette
│   ├── ViewModels/    SetupViewModel, LiveViewModel, SummaryViewModel
│   ├── Input/         RemoteCommand, mapeamento de teclas/controle
│   └── Data/          LocalClassDataProvider + Resources/Raw/class-data.json
└── tests/GymHeart.Tv.UnitTests/   ← xUnit, referencia só o Core
```

- **Toda regra fica no Core.** A UI só desenha o `DashboardSnapshot` e envia comandos.
- `IBleAdapter` (da spec geral) fica para o subprojeto 4. O adaptador BLE vai implementar `IHeartRateSource`.

### 3.2 Costuras

```csharp
public readonly record struct HeartRateReading(int WristbandNumber, int Bpm, DateTimeOffset TimestampUtc);

public interface IHeartRateSource
{
    IAsyncEnumerable<HeartRateReading> ReadAllAsync(CancellationToken ct);
}

public interface IClock { DateTimeOffset UtcNow { get; } }

public interface IClassDataProvider
{
    Task<ClassDataResult> LoadAsync(CancellationToken ct); // settings (ou null) + participantes
}
```

- `ClassDataResult` traz `ClassSettings?` e a lista de `Participant`. A validação acontece no Core; se ela falhar, entram os padrões com `SettingsWarning = true`.
- Hoje `IClassDataProvider` é um JSON local. Depois será o cliente HTTP dos endpoints `settings` e `assignments`.

### 3.3 Participant

Espelha o contrato previsto do backend:

```csharp
public sealed record Participant(
    Guid AssignmentId, int WristbandNumber, string Nickname,
    bool ShowInRanking, int HrMax, double? KcalCoefA, double? KcalCoefB);
```

`KcalCoefA` e `KcalCoefB` são nulos juntos ou preenchidos juntos. Se só um vier preenchido, os dois são tratados como nulos.

### 3.4 ClassSession

- `ClassSession(ClassSettings snapshot, ClassMode mode, TimeSpan duration, IReadOnlyList<Participant> participants, IClock clock)`.
- `Start()`, `OnReading(HeartRateReading)`, `SetTargetZone(Zone)` (só no modo Zona-alvo), `Tick()` (chamado ~4×/s pela UI), `End()` e `GetSnapshot()`.
- Leituras de pulseira sem vínculo são ignoradas e não criam estado.
- Um participante só passa a existir na sessão (e ganha card) na **primeira leitura válida**.
- `Tick()` cuida do relógio: detecta "sem sinal", encerra a aula quando o tempo acaba e atualiza o tempo decorrido.
- Depois de `End()`, a sessão congela: novas leituras são ignoradas e `GetSummary()` fica disponível.
- Não é thread-safe por design. A UI serializa as chamadas na thread principal, ou por um `Channel`.

### 3.5 Cálculo a cada leitura

1. Leituras com BPM fora de 30–230 são descartadas.
2. Considera-se `Δt` desde a leitura válida anterior do aluno. Se `Δt ≤ 5 s`, o BPM **anterior** vale para o intervalo inteiro. Se for maior, o buraco conta como fora da zona e sem calorias.
3. A zona do intervalo é calculada pelo BPM anterior (2.1).
4. Acumula o tempo na zona certa do modo vigente e o tempo em Z4.
5. Acumula as calorias (2.6).
6. Atualiza o alerta com o BPM atual (2.5).
7. O tempo depois do fim da aula não é contado.

O tempo decorrido (denominador) vem do relógio da sessão, não das leituras.

## 4. Telas

Resolução de referência: 1920×1080. O desenho é feito com `GraphicsView`, e as dimensões escalam proporcionalmente.

**Identidade visual própria do GymHeart.** A referência de layout (cards coloridos pela zona, com medidor em arco) é genérica. Não copiamos marca, ícones nem cores exatas de nenhum produto.

### 4.1 SetupPage

- Modo da aula, número de times (2 ou 3, só no modo Times), duração (15–120 min, de 5 em 5; padrão vem da configuração) e o botão "Iniciar".
- Em build de desenvolvimento: velocidade do simulador (1×, 10× ou 60×).
- Se a configuração for inválida, aparece um aviso: "Configurações inválidas — usando o padrão".

### 4.2 Monitoramento (tela principal da aula)

- **Barra superior:** marca GymHeart, cronômetro regressivo (`mm:ss`), modo da aula, zona certa vigente (ex.: "Zona boa: Z3–Z4" ou "Alvo: Z2") e a dica "▲ Ranking".
- **Grade (`GridLayoutCalculator`):**

| Alunos com card | Colunas × linhas |
|---|---|
| 1–6 | 3 × 2 |
| 7–12 | 4 × 3 |
| 13–20 | 5 × 4 |
| 21–36 | 6 × ⌈n/6⌉ (encolhe para caber) |

- **Ordem:** primeiro os escalados (o mais antigo antes); depois todos os outros pelo número da pulseira, em ordem crescente.
- **Card:**
  - cabeçalho com o nº da pulseira, o indicador de sinal e o **apelido**;
  - à esquerda, kcal (só se houver coeficientes e "mostrar calorias" estiver ligado) e BPM;
  - à direita, o **medidor em arco**: `%FCmáx` grande no centro e "Zona N" embaixo. A faixa da zona certa vigente fica marcada no arco.
- **Cor de fundo do card:**

| Estado | Cor |
|---|---|
| Z1 | azul |
| Z2 | verde-água |
| Z3 | verde |
| Z4 e "Acima" ainda sem alerta confirmado | laranja |
| Limite / Escalado | vermelho, borda pulsando, ⚠ + texto do alerta |
| Sem sinal (> 10 s) | cinza, "sem sinal", sem medidor |

- **"Aguardando pulseiras…":** aparece no centro da tela enquanto nenhum aluno tem sinal. O cronômetro continua correndo.

### 4.3 Ranking (sobreposta ao monitoramento, aberta só pelo controle)

- **Individual:** posição, apelido, % na zona (inteiro) e tempo em Z4 — Top N, sem quem fez opt-out.
- **Times:** os times em ordem pela média, com a média de cada um e o número de membros.
- A barra superior continua visível.
- **Alertas com o ranking aberto:**
  - se houver alguém em Limite, uma faixa vermelha no topo lista os apelidos ("⚠ Gabi · Limite");
  - quando alguém fica **Escalado**, a TV fecha o ranking sozinha e volta ao monitoramento. O instrutor pode reabrir o ranking em seguida.

### 4.4 Resumo (SummaryPage)

- No modo individual, pódio com os 3 primeiros; no modo Times, o time vencedor com a média.
- Lista dos apelidos que passaram por Limite durante a aula, inclusive quem fez opt-out (a lista é para o instrutor).
- Com "OK", a TV volta para a SetupPage.

### 4.5 Comandos do controle

| Comando | Windows (teclado) | Android TV (controle) |
|---|---|---|
| Abrir/fechar o ranking | `R` | botão central (OK) |
| Zona-alvo +/− | `↑` / `↓` | D-pad ↑ / ↓ |
| Encerrar aula (pede confirmação) | `Esc` | Voltar |

O mapeamento fica isolado em `Input/`. O Core só recebe `SetTargetZone` e `End`.

## 5. Simulador

- `SimulatedHeartRateSource(profiles, IClock, seed)` gera uma leitura a cada ~1 s por aluno, com ruído de ±3 bpm.
- **Curva da aula** (frações da duração): aquecimento nos primeiros 10%, blocos alternados de tiro e recuperação até 85%, e desaquecimento até o fim.
- **20 perfis** em `SimulationProfiles` e em `class-data.json`:
  - 7 iniciantes (picam em Z2–Z3);
  - 7 intermediários (Z3–Z4);
  - 4 avançados (Z4 com tiros perto de 90%);
  - 1 **forçador** (passa de 92% por mais de 60 s nos tiros);
  - 1 com **quedas de sinal** (buracos de 8–20 s);
  - e uma variação aplicada sobre esses perfis: 1 **sem coeficientes de kcal**, 1 **fora do ranking** e 2 **atrasados** (primeira leitura em ~5 e ~12 min).
- Velocidade 1×, 10× ou 60× por meio de um `IClock` acelerado.
- Com o mesmo seed, a sequência de leituras é sempre idêntica (base dos testes).

## 6. Erros e casos de borda

| Situação | Comportamento |
|---|---|
| Configuração inválida ou ausente | Padrões + aviso na SetupPage |
| JSON de alunos ilegível | SetupPage mostra erro e não deixa iniciar |
| Nenhum aluno com sinal | "Aguardando pulseiras…" |
| Pulseira sem vínculo | Ignorada, sem estado |
| BPM fora de 30–230 | Descartado |
| Aluno com `hrMax` ≤ 0 | Participante rejeitado no carregamento, com aviso |
| Tempo da aula termina | Encerra sozinha, congela e abre o resumo |
| Escalado com o ranking aberto | Volta ao monitoramento |

## 7. Testes

O xUnit roda em `GymHeart.Tv.UnitTests`, com `FakeClock` e leituras sintéticas. Todos os testes são determinísticos.

- **Zonas:** limites exatos (60/70/80/92), "Acima" e configuração personalizada.
- **Consistência:** % com atraso; buracos ≤ 5 s e > 5 s; sem sinal; "Acima" fora da zona certa; alerta em Limite com o aluno já em Z4 contando como zona certa.
- **Alerta:** 9,9 s não dispara e 10 s dispara; histerese 92/88; a contagem zera ao cair; escalar após 60 s; ordem de vários escalados; volta a Normal depois de 10 s sem sinal.
- **Calorias:** acumulação com coeficientes; nada abaixo de 50%; coeficiente nulo; negativo vira zero.
- **Modos:** Zona-alvo com troca no meio da aula; Times com distribuição pelo time menor, atrasados e média com opt-out; desempates (Z4 e depois pulseira; nos times, maior % individual).
- **Opt-out:** ausente do Top N e presente na média do time.
- **Validação:** cada faixa da tabela 2.7, com casos válidos e inválidos, e o fallback inteiro para os padrões.
- **Layout:** `GridLayoutCalculator` para 1, 6, 7, 12, 13, 20, 21 e 36 alunos; ordem com escalados primeiro.
- **Ranking aberto:** a regra de fechar o ranking ao escalar, testada num `LiveScreenState` do Core.
- **Aula completa:** 60 min com os 20 perfis, seed fixo e relógio falso. Ao fim, a aula encerra, o forçador aparece no resumo como quem passou pelo limite, os atrasados têm % menor que o de colegas de perfil igual, o aluno sem coeficientes fica com kcal nulo e o fora do ranking não aparece no Top N.

## 8. Critérios de aceite

1. `dotnet test` passa com todos os testes da seção 7.
2. `dotnet build` passa para `net10.0-windows10.0.19041.0` e `net10.0-android`.
3. No Windows, uma aula simulada a 60× percorre Setup → Monitoramento ↔ Ranking → Resumo → Setup, com os 20 cards, a cor por zona, o alerta do forçador, o card cinza do aluno com quedas de sinal e a volta automática do ranking no Escalado.
4. No Android, **só a compilação** foi validada (não há emulador). Isso fica registrado como não validado em execução.

## 9. Impacto em outros documentos (fazer junto com este subprojeto)

- `gymheart-tv/docs/ESPECIFICACAO.md`: registrar a decisão pelo MAUI, a aula de cycling, as telas e as novas costuras (`IHeartRateSource`, `IClassDataProvider`).
- `gymheart-backend/docs/ESPECIFICACAO.md`: atualizar a seção 6 ("calorias fora do MVP") e prever `GymSettings`, os campos opcionais do aluno e o consentimento de exibição na TV. Os detalhes ficam para o subprojeto 2.

## 10. Riscos que continuam abertos

- Quantas pulseiras a TV lê ao mesmo tempo (**maior risco**). Se o limite for baixo, o modo Times pode virar o principal.
- Se a TV tem BLE e se o endereço da pulseira é estável.
- A frequência real das quedas de Bluetooth, que muda quanto o "sem sinal" pesa na consistência. Medir no spike.
- O desempenho do `GraphicsView` com 20 cards animados no hardware da TV.
