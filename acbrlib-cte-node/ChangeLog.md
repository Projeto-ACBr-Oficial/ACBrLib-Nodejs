# Changelog - @projetoacbr/acbrlib-cte-node

Todas as mudanças notáveis neste pacote são documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

> As entradas refletem o **diff líquido publicado** entre versões — não commits intermediários revertidos ou não publicados.

## [1.0.5] - 2026-12-18

### Build

- Publicação passa a ser feita pelo GitHub Actions com trusted publishing (OIDC) do npm, sem token de acesso e com provenance

## [1.0.4] - 2026-12-18

### Build

- `typedoc` atualizado de `^0.26.7` para `^0.28.20` e `typedoc-plugin-rename-defaults` de `^0.7.1` para `^0.7.3`, versão compatível com o typedoc 0.28
- Script `local-release` adicionado (`npm run build && npx yalc publish`)
- Campo `repository` adicionado ao `package.json`, apontando para o repositório no GitHub; necessário para publicar com trusted publishing (OIDC) e provenance

## [1.0.3] - 2026-06-18

### Documentação

- `ChangeLog.md` adicionado com histórico completo de versões publicadas
- `README.md` atualizado com seção de Changelog, badge de versão `1.0.3` e exemplos de inicialização com `path` e `os` para resolução cross-platform da DLL/SO e do arquivo de configuração

## [1.0.2] - 2026-04-24

### Correções

- Parâmetro `AcUFAutor` de `CTE_DistribuicaoDFePorUltNSU` no bridge alterado de `string` para `number`, alinhando com a assinatura FFI (`int`)

### Build

- Dependência `@projetoacbr/acbrlib-dfe-node` fixada em `^1.0.11` (antes `latest`)

## [1.0.1] - 2026-04-24

### Correções

- Parâmetro `ufAutor` de `LIB_DistribuicaoDFePorUltNSU` em `ACBrLibCTeMT` alterado de `string` para `number`

### Documentação

- `README.md` corrigido: referências a MDFe substituídas por CTe (título, exemplos, nomes de bibliotecas nativas e métodos)

## [1.0.0] - 2026-03-11

### Novidades

- Lançamento experimental do pacote com classe `ACBrLibCTeMT` estendendo `ACBrLibDFeMT`, bridge FFI via `koffi` e bindings para os métodos da ACBrLibCTe (envio, cancelamento, distribuição DFe, inutilização, impressão e e-mail)
