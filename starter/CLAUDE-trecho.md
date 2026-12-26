# Trecho para o CLAUDE.md (ou AGENTS.md) do seu projeto

Cole no arquivo de instruções do agente. Ele reforça as regras em toda sessão, sem você precisar repetir o prompt.

```
## Padrão visual
Leia e siga o PADRAO-VISUAL.md. Use apenas os tokens de espaçamento, raios, tipografia e cores por papel.
Proibidos: valores arbitrários (p-[13px], rounded-[10px], text-[22px]), controles nativos sem estilo
(<select>, <input type="date|time">), <div> clicável, "transition: all" e z-index acima de 200.
Em caso de conflito ou dúvida, siga o Plano B do PADRAO-VISUAL.md; se não resolver, pergunte antes.
Se não conseguir abrir o navegador para testar, escreva "não testei no navegador".

## Ritmo de trabalho
Se houver PRD.md, siga-o: o que está fora da versão 1 não entra sem eu pedir.
Uma funcionalidade por vez, com plano antes e meu OK (retoque pequeno de visual não precisa).
Se faltar informação, pergunte; não invente tabela, campo nem rota.
Ao terminar: build e testes (inclusive acesso sem permissão), como conferir na tela e commit (push só se eu pedir).
Se algo falhar, não faça o commit. Se não houver testes ou git, diga.
```
