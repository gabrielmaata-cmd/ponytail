# Alterações do Gabriel (fork)

- Remoção anterior do hook `UserPromptSubmit` em `hooks/claude-codex-hooks.json` (motivo: atraso a cada mensagem no Windows).
- 5 skills marcadas como manuais (`disable-model-invocation: true`): `ponytail-review`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`. A skill `ponytail` segue automática.
- Versão em `.claude-plugin/plugin.json`: `5.3.3` -> `5.3.3-gabriel.1` -> `5.3.3-gabriel.2` (após sync de 01/12/2026, para o Claude Code baixar as correções do autor).
- 10/12/2026: sync com o original (14 correções do autor, incl. hooks no PowerShell/cmd do Windows). Conflito em `hooks/claude-codex-hooks.json` resolvido: mantido o formato novo do autor, removido de novo o `UserPromptSubmit`. Versão -> `5.3.3-gabriel.3`.

> Ao sincronizar com o original (Sync fork), verificar se estas alterações continuam aplicadas.
