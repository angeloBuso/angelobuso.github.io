# angelobuso.github.io

Site pessoal e acadêmico de Angelo Buso, feito com [Quarto](https://quarto.org) e publicado no GitHub Pages.

## Colocar no ar (uma vez só)

1. No GitHub, crie um repositório público chamado **`angelobuso.github.io`**. Com esse nome, o site fica em `https://angelobuso.github.io`. O seu `ppca-aedi` continua funcionando em `/ppca-aedi/`.
2. Na pasta deste projeto:
   ```bash
   git init && git add . && git commit -m "Site inicial"
   git branch -M main
   git remote add origin https://github.com/angeloBuso/angelobuso.github.io.git
   git push -u origin main
   ```
3. Publique pela primeira vez localmente. Isso cria a branch `gh-pages`:
   ```bash
   quarto publish gh-pages
   ```
4. No GitHub, vá em **Settings → Pages** e confira se a fonte é a branch `gh-pages`, pasta `/ (root)`.

Depois disso, todo `git push` na `main` republica o site sozinho (`.github/workflows/publish.yml`).

## Dia a dia

```bash
quarto preview                    # visualiza o site enquanto edita
quarto preview --profile preview  # idem, mostrando os rascunhos (draft: true)
```

- **Nova nota:** peça ao agente ("crie uma nota sobre X"). As regras estão em `AGENTS.md`. Toda nota nasce como rascunho.
- **Publicar uma nota:** no cabeçalho dela, troque `draft: true` por `draft: false` e dê push.

## Pendências (preencher quando puder)

- [ ] Foto: salvar em `img/foto.jpg` e trocar o "AB" em `index.qmd`.
- [ ] Links do Lattes e do ORCID em `index.qmd` e `cv.qmd`. Estão comentados.
- [ ] CV em PDF em `files/cv.pdf`. A linha está comentada em `cv.qmd`.
- [ ] Instituições da graduação e do MBA em Gestão Bancária, em `cv.qmd`.
- [x] Trocar os links bit.ly dos projetos pelos endereços diretos do GitHub, porque links encurtados podem quebrar.
- [ ] Republicar os apps que estavam no Heroku (dashboard do "É seguro voar?", nuvem de palavras, manipulação de imagens) e recolocar os links em `projetos.qmd`.
- [ ] Revisar a nota-rascunho em `notas/2026-12-um-repositorio-dois-agentes/`.
