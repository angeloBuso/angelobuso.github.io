# AGENTS.md — instruções para agentes neste repositório

Este repositório é o site pessoal e acadêmico de Angelo Buso (https://angelobuso.github.io), feito com [Quarto](https://quarto.org) e publicado no GitHub Pages por GitHub Actions a cada push na branch `main`.

## Objetivo do site
1. **Visibilidade acadêmica:** pesquisa em aprendizado de máquina causal aplicado à precificação de crédito (mestrado PPCA/UnB).
2. **Presença pessoal:** a seção *Fazendo & Aprendendo* (`notas/`), um diário de bordo sobre como o autor usa agentes de IA para pesquisar, escrever e publicar.

## Regras inegociáveis
- **Nunca** mencionar a instituição onde o autor trabalha, nem que a pesquisa usa dados de um banco ou de qualquer instituição financeira. Também não citar números, volumes, nomes de convênios, regras internas, taxas reais ou qualquer detalhe da base de dados. Sobre a pesquisa, publicar **apenas o tema e a abordagem metodológica**.
- **Nunca** publicar direto. Todo post novo nasce com `draft: true`. Só o autor muda para publicado.
- Não inventar resultados, métricas, citações ou publicações. Se faltar informação, deixar um comentário `<!-- TODO: ... -->`.
- Não listar trabalhos rejeitados ou em revisão como publicações.

## Como criar uma nota (post)
1. Crie a pasta `notas/AAAA-MM-slug-curto/` com um `index.qmd`.
2. Use este cabeçalho:
   ```yaml
   ---
   title: "Título claro, em português"
   description: "Uma frase que resume a nota (aparece na listagem e no compartilhamento)."
   date: AAAA-MM-DD
   author: "Angelo Buso"
   categories: [agentes, ...]
   draft: true
   ---
   ```
3. Estrutura sugerida: **o problema → o que fiz → o que aprendi → próximos passos**.
4. Imagens da nota ficam na própria pasta da nota.
5. Categorias recomendadas: `agentes`, `organização`, `escrita`, `código`, `mestrado`, `ferramentas`, `inferência causal`.

## Estilo de escrita
- Português do Brasil, primeira pessoa, tom de diário técnico: direto, concreto e honesto sobre o que deu errado.
- Frases curtas. Explique siglas na primeira vez. Prefira exemplos reais do fluxo de trabalho a generalidades.
- Notas de 600 a 1.200 palavras. Código em blocos com linguagem indicada.
- Deixe em `<!-- -->` as partes que dependem da opinião ou experiência do autor, para ele preencher.

## Verificar antes de pedir revisão
```bash
quarto render                    # precisa terminar sem erros
quarto preview --profile preview # mostra rascunhos localmente
```

## Estrutura
| Caminho | Conteúdo |
|---|---|
| `index.qmd` | Página inicial |
| `pesquisa.qmd` | Tema e abordagem da pesquisa (só tema, sem dados) |
| `publicacoes.qmd` | Artigos, trabalhos acadêmicos, divulgação |
| `projetos.qmd` | Projetos em destaque + arquivo |
| `cv.qmd` | Currículo resumido |
| `notas/` | Seção Fazendo & Aprendendo |
| `styles.scss` | Visual do site |
