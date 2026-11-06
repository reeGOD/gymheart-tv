# gymheart-tv

App **Android TV** do GymHeart. Fica na TV da academia, detecta e conecta sozinho às pulseiras de frequência cardíaca (BLE) que forem ligadas, mostra o BPM de cada aluno na tela e envia os dados ao `gymheart-backend`.

- Especificação deste repositório: [`docs/ESPECIFICACAO.md`](docs/ESPECIFICACAO.md)
- Instruções para o Codex: [`AGENTS.md`](AGENTS.md)
- Backend, painel da recepção e contrato da API: repositório `gymheart-backend`

## Fluxo resumido

1. A pulseira é ligada e a TV a detecta e conecta automaticamente.
2. A recepção, pelo painel web, vincula a pulseira a um aluno (e à aula).
3. A TV passa a atribuir o BPM a esse aluno, exibe na tela e sincroniza com o servidor.

A TV continua funcionando sem internet; os dados ficam guardados localmente e são enviados depois.

## Estrutura

```text
gymheart-tv/
├── AGENTS.md
├── README.md
├── .agents/skills/              # ble-gatt-dotnet, UI da TV, quality-tests
├── docs/ESPECIFICACAO.md
├── src/
│   ├── GymHeart.Tv.Core/        # parser, interfaces, modelos, regras (net10.0 puro)
│   └── GymHeart.Tv/             # app Android TV
├── tests/
│   └── GymHeart.Tv.UnitTests/
├── GymHeart.Tv.sln
├── .gitignore
└── .editorconfig
```

## Verificação de ambiente

```bash
dotnet --info
dotnet workload list
dotnet --list-sdks
```

Compilar para Android exige workload e Android SDK instalados.
