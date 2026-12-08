# Como atualizar sem perder nossas mexidas

Este repositório é um fork do original (`matheusmongarde/zapflow`). A ideia é:

- A branch **`main`** fica sempre igual ao repositório original (upstream) — nunca mexemos nela diretamente.
- A branch **`nossa-base`** é onde ficam as nossas mudanças. É nela que trabalhamos no dia a dia.

Remotos configurados:

```
origin   -> https://github.com/felipekfaria/zapflow.git   (nosso fork)
upstream -> https://github.com/matheusmongarde/zapflow.git (repositório original)
```

## Quando o Matheus lançar uma atualização

1. Buscar as novidades do repositório original:
   ```bash
   git fetch upstream
   ```

2. Atualizar a `main` local para ficar igual à dele:
   ```bash
   git checkout main
   git merge upstream/main
   ```

   Se der erro de "divergent branches" (ele reescreveu o histórico, como já aconteceu uma vez),
   use isto em vez do merge — é seguro porque a `main` nunca tem mudanças nossas:
   ```bash
   git reset --hard upstream/main
   ```

3. Mandar a `main` atualizada pro nosso fork no GitHub:
   ```bash
   git push origin main --force-with-lease
   ```

4. Trazer essa atualização para a nossa branch de trabalho:
   ```bash
   git checkout nossa-base
   git rebase main
   ```

   Se houver conflito, o Git para e mostra o(s) arquivo(s). Resolva, depois:
   ```bash
   git add <arquivo-resolvido>
   git rebase --continue
   ```

5. Mandar a `nossa-base` atualizada pro GitHub (precisa de `--force` porque o rebase reescreve os commits):
   ```bash
   git push origin nossa-base --force-with-lease
   ```

6. Reinstalar dependências e gerar o build de novo, já com a base nova:
   ```bash
   cp -r data data-backup
   npm ci
   npm run build
   npm start
   ```

## No dia a dia

- Trabalhe e dê commit normalmente na `nossa-base`.
- Nunca commite direto na `main`.
