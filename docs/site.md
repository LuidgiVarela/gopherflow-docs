# Gerar e visualizar este site

O site usa **MkDocs com Material for MkDocs**. O conteúdo está em `docs/`, a navegação em `mkdocs.yml` e a dependência de documentação em `requirements-docs.txt`. O HTML gerado é estático; não executa programas GopherFlow no navegador.

## Preparar um ambiente isolado

Instale Python e `pip`, entre na raiz do repositório e crie um ambiente virtual. No **Windows (PowerShell)**:

```powershell
python -m venv .venv-docs
.\.venv-docs\Scripts\python -m pip install -r requirements-docs.txt
.\.venv-docs\Scripts\python -m mkdocs serve
```

No **Linux ou macOS**:

```sh
python3 -m venv .venv-docs
.venv-docs/bin/python -m pip install -r requirements-docs.txt
.venv-docs/bin/python -m mkdocs serve
```

Abra `http://127.0.0.1:8000/`. O servidor atualiza a página quando os arquivos Markdown mudam. Pressione `Ctrl+C` para encerrá-lo. O ambiente virtual é usado apenas para documentação; o interpretador Go não depende de Python.

## Gerar HTML estático

No PowerShell:

```powershell
.\.venv-docs\Scripts\python -m mkdocs build --strict
```

Em Linux ou macOS:

```sh
.venv-docs/bin/python -m mkdocs build --strict
```

O resultado fica em `site/` e pode ser servido por qualquer hospedagem de arquivos estáticos. A configuração `site_url` aponta para o endereço do GitHub Pages deste repositório: `https://luidgivarela.github.io/gopherflow-docs/`. O subcaminho `/gopherflow-docs/` vem do nome do repositório; o MkDocs gera links e recursos relativos a essa base.

## Publicação pelo GitHub Pages

O workflow `.github/workflows/docs-pages.yml` publica este repositório de documentação a partir de um **push em `main`**: instala as dependências de `requirements-docs.txt`, executa `python -m mkdocs build --strict`, envia apenas `site/` como artefato e, se o build passar, tenta publicar esse artefato no ambiente `github-pages`. Os arquivos gerados e o ambiente virtual permanecem ignorados pelo Git.

O envio dos arquivos à `main` não confirma, por si só, que o site esteja acessível. A publicação depende das configurações de **LuidgiVarela/gopherflow-docs** em **Settings → Pages → Build and deployment → Source: GitHub Actions** e do ambiente `github-pages` em **Settings → Environments**, preferencialmente restrito à branch `main`. Se uma execução falhar, consulte o registro do GitHub Actions para identificar a configuração pendente antes de alterar o workflow.

## Antes de publicar

Execute o build estrito para detectar referências internas quebradas, navegue pelo índice e pela busca, e revise links externos e exemplos. O arquivo `docs/GopherFlow-guia-de-estudo.pdf` é copiado para o site, mas foi redigido para uma revisão anterior do código. Se o grupo escolher outro domínio ou caminho, atualize `site_url` em `mkdocs.yml` antes de integrar e publicar.
