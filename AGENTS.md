# AGENTS.md — gymheart-tv

## Contexto

App **Android TV** em C# que fica na TV da academia: detecta e conecta automaticamente a várias pulseiras BLE de frequência cardíaca, mostra o BPM de cada aluno e sincroniza com o backend. Leia `docs/ESPECIFICACAO.md` antes de qualquer tarefa.

## Escopo deste repositório

- Somente o app da TV e seus testes.
- O backend, o painel da recepção e o contrato oficial da API vivem em `gymheart-backend`. **Você não tem acesso a ele.** Use o snapshot da seção "Contrato da API" de `docs/ESPECIFICACAO.md`; não invente rotas fora dele.
- O vínculo pulseira ↔ aluno é feito pela recepção no painel web, **não** nesta TV. A TV apenas recebe os vínculos ativos e os aplica.
- Não referencie projetos do servidor. A comunicação com a API é apenas HTTP/JSON.

## Regras

- Trabalhe em incrementos pequenos. Ao terminar cada tarefa, liste arquivos alterados, comandos executados, testes e pendências.
- Não implemente fases futuras sem pedido explícito. Siga o roadmap da especificação.
- Não finja que houve teste em hardware real. BLE só se valida em TV física com pulseiras reais; informe o que não pôde ser validado.
- Isole a biblioteca BLE atrás de `IBleAdapter`. Não acople regras de negócio a uma biblioteca específica.
- O número de pulseiras simultâneas **não é uma premissa**: é um limite a medir no spike (Fase 1). Mantenha-o configurável.
- **Nunca** escreva em características proprietárias (`0xFD00`, `0xFD09`, `0xFD0A`, `0xFD19`, `0xFD1A`) sem documentação ou experimento controlado aprovado.
- Só conecte a pulseiras cadastradas no inventário da academia. Não use o MAC como identidade da pessoa nem como identificador universal.
- **Só grave amostras de BPM enquanto a pulseira estiver vinculada a um aluno.** Pulseira livre não gera registro persistente.
- Use `CancellationToken` em operações BLE; reconexão com limite de tentativas e backoff, sem loops infinitos.
- Timestamps em UTC no armazenamento; converta para horário local só na UI.
- Não registre payloads BLE nem dados de saúde em logs de produção. Não crie credenciais nem segredos no repositório.
- Não declare o app como dispositivo médico nem prometa precisão clínica.

## Skills locais

Em `.agents/skills/`: `ble-gatt-dotnet`, uma skill de UI da TV (a antiga `maui-mvvm` deve ser adaptada ou renomeada conforme a decisão do spike) e `quality-tests`. São instruções personalizadas do projeto, não pacotes NuGet. Este arquivo traz as regras globais; evite duplicá-las nas skills.

## Comandos

```bash
dotnet restore GymHeart.Tv.sln
dotnet build GymHeart.Tv.sln
dotnet test GymHeart.Tv.sln
```

Se o workload Android não estiver disponível, valide apenas `GymHeart.Tv.Core` e `GymHeart.Tv.UnitTests` e informe explicitamente o que ficou sem validação.
