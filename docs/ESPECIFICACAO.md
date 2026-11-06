# GymHeart TV — Especificação técnica e roteiro

> **Status:** planejamento do MVP, 29/10/2026. Este documento cobre apenas o repositório `gymheart-tv`.
> O backend, o painel da recepção e o contrato oficial da API vivem em `gymheart-backend`.

## 1. Visão e fluxo

O **GymHeart** lê a frequência cardíaca de alunos de academia por pulseiras BLE, a partir de uma **TV Android da própria academia**, e envia os dados ao servidor para vincular cada aluno ao instrutor e à aula.

| Papel | Função |
|---|---|
| Pulseira | Sensor BLE de frequência cardíaca (COOSPO HW807 observado; MOOVZ T2 a validar) |
| TV Android (este repositório) | Detecta, conecta, lê e exibe o BPM; guarda localmente e sincroniza |
| Recepção (painel web, no backend) | Vincula cada pulseira ao aluno |
| Backend | Guarda alunos, instrutores, aulas, vínculos e amostras |

### Fluxo

1. Cadastro único: cada pulseira da academia é registrada no inventário, ligando **uma de cada vez** com a TV em modo cadastro: a recepção informa o número gravado no aparelho (ex.: 52) e o sistema guarda o identificador BLE detectado (o sinal mais forte ajuda a escolher a pulseira certa). O nome BLE é igual em todas as unidades, então o número não vem do anúncio. Depois disso, a recepção identifica a pulseira por esse número.
2. A pulseira é **ligada** e a TV a detecta e **conecta automaticamente** (somente pulseiras do inventário).
3. A TV informa ao servidor que a pulseira nº X está conectada e livre.
4. A **recepção** vincula a pulseira nº X ao aluno (e à aula) no painel web.
5. A TV recebe o vínculo ativo, passa a atribuir o BPM ao aluno, exibe na tela e grava localmente.
6. A TV envia lotes de amostras ao backend (com idempotência). No fim da aula o vínculo é liberado.

### Princípios

- A TV continua funcionando **sem internet**; sincroniza quando a conexão voltar.
- A API não lê nem controla Bluetooth. Todo o BLE acontece na TV.
- Pulseira **sem vínculo** não gera registro persistente (privacidade; dados de saúde só com aluno identificado e consentimento).
- "Vincular por Bluetooth" aqui significa **conexão GATT automática**, não pareamento obrigatório: no teste com nRF Connect, o COOSPO HW807 conectou sem bond.

### Objetivos do MVP (TV)

1. Instalar o app em uma TV Android física.
2. Solicitar permissões BLE e detectar pulseiras próximas.
3. Conectar automaticamente a pulseiras do inventário assim que forem ligadas.
4. Receber e mostrar o BPM de várias pulseiras ao mesmo tempo (número a medir no spike).
5. Ler a bateria de cada pulseira quando disponível.
6. Aplicar os vínculos pulseira ↔ aluno e gravar amostras com timestamp só para pulseiras vinculadas.
7. Sincronizar com o backend sem perda nem duplicação.
8. Manter a lógica BLE separada da interface e coberta por testes do parser.

**Fora do MVP:** painel do instrutor, relatórios avançados, várias TVs/salas coordenadas, outros sensores.

## 2. Evidências BLE (resumo)

Observadas com **nRF Connect** no `COOSPO HW807`, em um celular. **Não** foram observadas em TV nem representam homologação do MOOVZ T2.

| Elemento | Observação | Estado |
|---|---|---|
| Comunicação | BLE; conexão GATT sem vínculo/bond obrigatório no teste | Observado |
| Serviço Heart Rate | `0x180D` | Observado |
| Heart Rate Measurement | `0x2A37`, `Notify`; leituras de exemplo 80 e 76 BPM; flags indicam *Sensor Contact Not Supported* | Observado |
| Body Sensor Location | `0x2A38`, `Read`; valor `Hand` | Observado |
| Serviço Battery / Battery Level | `0x180F` / `0x2A19` (`Read`, `Notify`); 100% na captura | Observado |
| Device Information | `0x180A`; fabricante `COOSPO`, modelo `HW807`, hardware `V3.1.0`, firmware `V1.0`, software `V2.9.7` | Observado |
| Serviços proprietários | `0xFD00` (a spec original dizia `0xED00`; as capturas mostram `0xFD00`); `0xFD09`/`0xFD19` (`Notify`), `0xFD0A`/`0xFD1A` (`Write Without Response`) | Observados, **protocolo desconhecido** |
| Nome anunciado | `COOSPO HW807`, igual ao *Device Name* (`0x2A00`); **não contém o número impresso** (ex.: 52) | Observado em 1 unidade |
| Anúncio | *Legacy*, *General Discoverable*, BR/EDR não suportado, lista o serviço `0x180D`, intervalo medido pelo nRF de ~493 ms; *Company ID* `0x0000` com dado do fabricante que **muda entre capturas na mesma unidade** (`0x00006458` às 22:10, `0x0C006400` às 22:28), significado desconhecido; **não serve como identificador** | Observado |
| Endereço BLE | Parece endereço aleatório estático; o mesmo endereço apareceu em duas capturas com 18 min de intervalo; falta testar após desligar/ligar a pulseira | Parcialmente observado |
| System ID | `05-04-03-02-01-03-02-01`; aparenta valor fixo de fábrica, não identificador único | Observado (2 leituras, mesmo valor); comparar com outra unidade |
| Appearance | `0x2A01` = *Cycling: Power Sensor* (valor incomum para pulseira) | Observado; não usar como filtro |
| Parâmetros de conexão preferidos | Intervalo 500–1000 ms, latência 0, *supervision timeout* de 4 s | Observado |
| Device Name | `0x2A00` com `Read, Write`; efeito de gravar o nome | **Não testado** |
| `0xFD19` | Pacote de 12 bytes `FF-00-0C-00-02-05-10-01-01-01-01-26` com notificações habilitadas; significado desconhecido | Observado, **não interpretar** |
| MOOVZ T2 = COOSPO HW807 | Hipótese | **Não comprovado** |
| Várias pulseiras ao mesmo tempo numa TV | Comportamento real | **Não testado** |
| Auto-conexão ao ligar a pulseira | Depende de a pulseira anunciar ao ligar | **Não testado** |
| Receptor Intelbras | Comportamento real | **Não testado** |

> **Regra:** nunca escrever em características proprietárias com base apenas em UUIDs. Não fixar MAC no código.

### Decodificação de `0x2A37`

O primeiro byte são *flags*; o bit 0 define o formato:

- `0`: BPM em 8 bits (`UInt8`) no byte seguinte;
- `1`: BPM em 16 bits (`UInt16`, little-endian) nos dois bytes seguintes.

Validar o tamanho do payload antes de ler. Ignorar com segurança campos opcionais (contato do sensor, energia, intervalos RR).

**Casos mínimos de teste do parser:** `00 50` → 80 BPM; `01 50 00` → 80 BPM; payload vazio/incompleto → resultado inválido, sem exceção descontrolada.

## 3. Riscos técnicos a validar no spike

| Risco | Por que importa | Como validar |
|---|---|---|
| A TV tem BLE? | Algumas TVs/boxes não têm Bluetooth LE | Checar a feature `android.hardware.bluetooth_le` na TV real |
| Limite de conexões simultâneas | O Android limita conexões BLE (varia com o chip e a versão); uma aula tem muitos alunos | Conectar 1, 2, 4, 8... pulseiras e registrar o máximo estável |
| Pulseira aceita só uma conexão | Se outro aparelho (celular do aluno) estiver conectado, a TV não conecta | Testar com e sem outro cliente conectado |
| Auto-conexão ao ligar | Depende de a pulseira começar a anunciar ao ser ligada/ativada | Testar HW807 e MOOVZ T2 ligando/desligando |
| Identificação estável da pulseira | O vínculo exige reconhecer a mesma pulseira sempre | Verificar nome anunciado, sufixo único e endereço entre reconexões, e se o endereço se mantém após desligar/ligar. **Observado:** o nome anunciado é igual em todas e não contém o número impresso (ex.: 52), então o inventário precisa mapear número ↔ identificador BLE |
| Pulseiras de fora da academia | Podem aparecer no scan e consumir conexões | Filtrar por serviço `0x180D` e por inventário cadastrado |
| UI na TV | MAUI foi pensado para celular/tablet; TV exige navegação por controle remoto e manifesto Android TV (leanback) | Spike de UI: MAUI vs app Android nativo em .NET |
| Internet instável | A academia pode ficar sem conexão no meio da aula | Testar queda e retomada com outbox |
| Receptor Intelbras | Pode ser alternativa ao limite de conexões | Avaliar só se o limite medido for insuficiente |

O **limite de pulseiras simultâneas** define o tamanho viável da aula por TV. Ele deve ser medido antes de investir no restante.

## 4. Decisões arquiteturais

| Responsabilidade | Tecnologia | Motivo |
|---|---|---|
| Plataforma | **Android TV** | A TV é o leitor da academia |
| Linguagem | **C# / .NET 10** | Consistência com o backend |
| UI | **A decidir no spike**: .NET MAUI ou .NET para Android nativo | MAUI não é desenhado para TV; validar foco/D-pad |
| Dados offline | **SQLite** | Gravar e sincronizar mesmo sem internet |
| Comunicação com a API | **HTTPS / JSON** | Simples e compatível |
| Injeção de dependências | `Microsoft.Extensions.DependencyInjection` | Isolamento e testabilidade |
| Testes | **xUnit** + mocks/fakes | Cobrir parser, regras de vínculo e serviços |

**Biblioteca BLE:** *spike* para avaliar uma biblioteca mantida e compatível; isolar atrás de `IBleAdapter`. Como serão várias conexões, avaliar também o suporte a múltiplos dispositivos.

### Projeto `GymHeart.Tv.Core` (recomendado, a confirmar na Fase 0)

Um projeto de teste comum (`net10.0`) não referencia facilmente um projeto Android. Para que parser e regras fiquem testáveis sem workload, extrair para um class library puro:

- `GymHeart.Tv.Core`: `IHeartRateParser` e implementação, modelos, interfaces (`IBleAdapter`), estados por pulseira, regras de vínculo e de gravação.
- `GymHeart.Tv`: UI, adaptador BLE concreto, SQLite, cliente HTTP, plataforma Android.

## 5. Estrutura de pastas

```text
gymheart-tv/
├── AGENTS.md
├── README.md
├── .agents/skills/
├── docs/ESPECIFICACAO.md
├── src/
│   ├── GymHeart.Tv.Core/
│   └── GymHeart.Tv/
│       ├── Ui/                   # Telas e estado da UI (tecnologia a decidir)
│       ├── Services/
│       │   ├── Ble/              # Adaptador GATT, scan, conexões, parser
│       │   ├── Api/              # Cliente HTTP (Fase 3)
│       │   └── Sync/             # Outbox e sincronização (Fase 3)
│       ├── Storage/              # SQLite e repositórios locais
│       ├── Platforms/Android/    # Permissões, manifesto Android TV
│       ├── Resources/
│       └── GymHeart.Tv.csproj
├── tests/
│   └── GymHeart.Tv.UnitTests/
├── GymHeart.Tv.sln
├── .gitignore
└── .editorconfig
```

## 6. Fluxo de dados

```text
[Pulseiras BLE (GATT 0x180D / 0x2A37)]
                  |
                  v
          [App Android TV]
   Scan / auto-conexão / Notify (N pulseiras)
   Parser de Heart Rate, regras de vínculo
                  |
                  v
          [SQLite local]
   Inventário (cache) / Vínculos (cache) / Amostras / Outbox
                  |
             HTTPS (Fase 3)
                  v
          [gymheart-backend]  <---- painel web da recepção
```

## 7. Lógica do leitor

### Estados por pulseira (cada pulseira tem o seu)

`Detectada -> Conectando -> Conectada (livre) -> Vinculada (gravando) -> Liberada`, com `Desconectada / Reconectando / Falha` a partir de qualquer estado conectado. Reconexão com backoff e número máximo de tentativas.

### Interfaces centrais (conceituais)

```csharp
public interface IBleAdapter
{
    IAsyncEnumerable<DiscoveredDevice> ScanAsync(ScanFilter filter, CancellationToken ct);
    Task<IWristbandConnection> ConnectAsync(string deviceId, CancellationToken ct);
}

public interface IWristbandConnection : IAsyncDisposable
{
    string DeviceId { get; }
    IAsyncEnumerable<ReadOnlyMemory<byte>> ObserveHeartRateAsync(CancellationToken ct);
    Task<int?> ReadBatteryPercentAsync(CancellationToken ct);
    IAsyncEnumerable<ConnectionState> ObserveStateAsync(CancellationToken ct);
}

public interface IHeartRateParser
{
    bool TryParse(ReadOnlySpan<byte> payload, out int bpm);
}
```

*São contratos de referência, não implementação pronta: eventos, lifetimes e APIs devem ser definidos no spike.* A identificação do dispositivo é controlada pelo adaptador.

### Regras de auto-conexão

- Scan filtrado pelo serviço `0x180D`.
- Conectar **apenas** a pulseiras do inventário da academia; as desconhecidas aparecem como "não cadastradas" (para a equipe registrar), sem conexão.
- Limite de conexões simultâneas **configurável** (`MaxConcurrentConnections`), definido pelo resultado do spike.
- Cancelar o scan quando o limite for atingido; liberar assinaturas ao desconectar.

### Vínculo e gravação

- O vínculo vem do backend (feito pela recepção). A TV mantém um **cache** dos vínculos ativos para funcionar offline.
- Amostras só são gravadas com vínculo ativo. Pulseira livre: sem registro persistente. Mostrar BPM de pulseira livre na tela é uma decisão de UX (a definir).
- O que aparece na TV sobre o aluno (nome, primeiro nome, apelido, número) é decisão de UX/LGPD: a TV está em ambiente coletivo.
- O sensor informa *Sensor Contact Not Supported*: a TV não sabe se a pulseira está no pulso. Leituras 0 ou fora de uma faixa plausível (a definir) devem ser tratadas como inválidas e não gravadas.
- Pelos parâmetros preferidos da pulseira (*timeout* de 4 s), perceber que ela sumiu pode levar alguns segundos; a UI deve tolerar isso.

### Permissões Android

- Android 12+: `BLUETOOTH_SCAN` e `BLUETOOTH_CONNECT`, declaradas no Manifest e solicitadas em tempo de execução.
- Versões anteriores: revisar `BLUETOOTH` / `BLUETOOTH_ADMIN` e permissões de localização para scan.
- Só declarar `neverForLocation` quando for verdade que o app não usa resultados de scan para inferir localização; validar o impacto.
- `BLUETOOTH_ADVERTISE` **não é necessário**.
- Declarar suporte a Android TV (leanback) no manifesto e validar o fluxo de permissões **com controle remoto**, na TV real.

## 8. Dados locais (SQLite)

| Entidade | Campos principais | Notas |
|---|---|---|
| `KnownWristband` | Id (UUID do servidor), Number, BleIdentifier, LastSeenAtUtc | Cache do inventário |
| `ActiveAssignment` | Id (UUID do servidor), WristbandId, MemberId, ClassSessionId?, AssignedAtUtc, ReleasedAtUtc | Cache dos vínculos |
| `HeartRateSample` | Id (UUID), AssignmentId, RecordedAtUtc, Bpm | Índice por vínculo e tempo |
| `SyncOutbox` | Id, AggregateId, Payload, CreatedAtUtc, AttemptCount, SyncedAtUtc | Só quando a sincronização existir |

Timestamps em UTC. Não inventar amostras para períodos sem notificação. Definir retenção e exclusão. Os UUIDs são gerados na TV e enviados ao backend como identificadores estáveis. O BLE identifier é transitório e não identifica pessoa.

Na **Fase 2** (sem backend), usar vínculos locais de teste para exercitar o fluxo.

## 9. Contrato da API (snapshot, Fase 3)

> Cópia **proposta** do contrato mantido em `gymheart-backend/docs/ESPECIFICACAO.md`. Se divergir, o do backend prevalece. Não implemente o cliente HTTP antes da Fase 3.

Rotas usadas pela TV:

| Método | Rota | Propósito |
|---|---|---|
| `GET` | `/health` | Verificar funcionamento da API |
| `GET` | `/api/v1/readers/{readerId}/wristbands` | Inventário de pulseiras da academia |
| `GET` | `/api/v1/readers/{readerId}/assignments?active=true` | Vínculos ativos pulseira ↔ aluno |
| `POST` | `/api/v1/readers/{readerId}/detections` | Informar pulseiras detectadas/conectadas e livres (para o painel da recepção) |
| `POST` | `/api/v1/assignments/{id}/samples:batch` | Enviar lote de amostras com chave de idempotência |

Lado cliente: reenvio após falha sem duplicar (IDs estáveis + chave idempotente), retry com backoff, outbox persistida. Autenticação da TV e formato dos DTOs **ainda não definidos**. Não crie credenciais.

## 10. Roadmap com critérios de aceite

### Fase 0 — Fundação do repositório

- [ ] Criar `GymHeart.Tv.sln`, projeto Android, `GymHeart.Tv.Core` (se confirmado) e projeto de testes.
- [ ] Conferir SDK .NET 10, workload Android e ambiente de build.
- [ ] Configurar `.editorconfig`, `.gitignore`, DI e logging básico.
- [ ] Confirmar que os projetos compilam (registrar impossibilidades ambientais).

**Aceite:** solução organizada, sem lógica de negócio, com build reproduzível.

### Fase 1 — Spike BLE na TV (prioridade máxima)

- [ ] Rodar o app mínimo na **TV física** e confirmar a feature BLE.
- [ ] Pedir permissões com controle remoto e listar dispositivos BLE.
- [ ] Conectar ao COOSPO HW807, inscrever-se em `0x2A37` e validar o payload bruto.
- [ ] Testar auto-conexão ao ligar a pulseira, desligar/religar e reconexão.
- [ ] Verificar se o endereço BLE se mantém após desligar/ligar e comparar duas unidades (endereço, *System ID*, `0xFD19`) para achar algo que as diferencie. O dado do fabricante muda com o tempo e não serve como identificador. O número impresso **não** aparece no nome.
- [ ] **Medir o limite de pulseiras simultâneas** (1, 2, 4, 8...) e registrar o resultado.
- [ ] Testar o comportamento com outro cliente já conectado à pulseira.
- [ ] Validar separadamente o **MOOVZ T2** com logs reais; não presumir compatibilidade.
- [ ] Spike de UI: MAUI vs app Android nativo em .NET na TV.
- [ ] Registrar bugs, limitações do Android e escolha de biblioteca/adaptador.

**Aceite:** BPM de ao menos 2 pulseiras ao mesmo tempo na TV física, com o limite máximo medido e documentado. Teste com MOOVZ T2 só conta se realizado nesse dispositivo.

### Fase 2 — App da TV offline

- [ ] Tela com várias pulseiras (nº, BPM, bateria, estado), navegável por controle remoto.
- [ ] Auto-conexão apenas às pulseiras do inventário (cache local de teste).
- [ ] Vínculos locais de teste; gravar amostras no SQLite só para pulseiras vinculadas.
- [ ] Tratar falha de conexão, permissão negada, pulseira indisponível e retomada.
- [ ] Testes unitários do parser (8/16 bits, truncamento, flags extras) e das regras de vínculo.

**Aceite:** aula simulada com várias pulseiras, dados persistidos sem internet.

### Fase 3 (lado TV) — Sincronização e vínculos reais

Depende do backend (`gymheart-backend`).

- [ ] Cliente HTTP conforme o contrato; baixar inventário e vínculos ativos.
- [ ] Informar detecções para o painel da recepção.
- [ ] Outbox/sync incremental, idempotência e retry com backoff.
- [ ] Testar queda de internet, reenvio e sincronização sem duplicidade.

**Aceite:** pulseira ligada aparece no painel da recepção, é vinculada ao aluno e os dados chegam ao banco sem perda nem duplicação.

### Fase 4 — Expansão (fora do MVP)

- [ ] Várias TVs/salas; painel do instrutor na TV.
- [ ] Avaliar receptor Intelbras se o limite de conexões for insuficiente.
- [ ] Outros sensores Bluetooth Heart Rate.

## 11. Qualidade e segurança

- Incrementos pequenos, com testes e evidências por etapa.
- Parser testado com bytes estáticos; BLE testado apenas em TV física com pulseiras reais.
- `CancellationToken` e reconexão com limites.
- Sem MAC como identificador universal; sem payloads sensíveis em logs de produção.
- Dados de saúde ligados a uma pessoa identificada (LGPD): minimização, consentimento (coletado pela recepção no vínculo), exclusão, controle de acesso e retenção.
- Cuidado com a exibição de dados de alunos em TV de ambiente coletivo.
- Não declarar o app como dispositivo médico nem prometer precisão clínica.
- Para cada tarefa: arquivos alterados, comandos, testes e pendências.

## 12. Skills locais do Codex

Em `.agents/skills/<nome>/SKILL.md`:

1. **`ble-gatt-dotnet`**: scan, conexões GATT (inclusive múltiplas), notificações, parser, permissões, reconexão, teste em hardware.
2. **Skill de UI da TV**: a `maui-mvvm` deve ser adaptada ou renomeada conforme a decisão de UI do spike (foco/D-pad, estados, DI, armazenamento offline).
3. **`quality-tests`**: testes unitários, build e matriz de testes com TV e pulseiras reais.

São instruções personalizadas do projeto, não pacotes oficiais nem dependências NuGet.

## 13. Comandos

```bash
dotnet --info
dotnet workload list
dotnet --list-sdks

dotnet restore GymHeart.Tv.sln
dotnet build GymHeart.Tv.sln
dotnet test GymHeart.Tv.sln
```

Em ambientes sem o workload Android, testar apenas `GymHeart.Tv.Core` e os testes unitários, informando o que não pôde ser validado.

## 14. Prompt inicial para o Codex

> Leia `AGENTS.md` e `docs/ESPECIFICACAO.md`. Primeiro analise o repositório e proponha o plano da **Fase 0**, sem implementar fases posteriores. Crie a solução `GymHeart.Tv.sln` em .NET 10 com o projeto Android TV, `GymHeart.Tv.Core` (se a especificação confirmar) e `GymHeart.Tv.UnitTests`, com referências corretas. Não implemente Bluetooth ainda, não crie credenciais e não finja que houve teste em TV física. Ao finalizar, liste arquivos, comandos, testes e pontos pendentes.

Depois, avance para a **Fase 1** e peça ao Codex para aplicar a skill `ble-gatt-dotnet`, começando por medir o limite de pulseiras simultâneas.

*Documento vivo. Atualizar decisões e evidências sempre que houver teste em hardware real.*
