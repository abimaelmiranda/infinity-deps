# infinity-deps

[English](README.md) · **Português**

O catálogo de emuladores e recompilações do [Infinity](https://github.com/abimaelmiranda/infinity). O app baixa o
`catalog.json` daqui ao abrir, a partir da versão 1.0.0-beta.6, então um jogo novo aparece sem atualizar o app.

Aqui só há receitas: de onde baixar cada projeto, na página oficial dele, e como instalar. Nenhum jogo, BIOS ou firmware
vem junto.

| Onde | O que é |
| --- | --- |
| `recomps` | uma ficha por jogo recompilado |
| `emulators` | uma ficha por console |
| `translator.json` | de onde vem o tradutor da Mozilla, com o SHA-256 de cada arquivo |
| `texts` | as traduções dos textos das fichas; o português é a chave |
| `catalog.json` | tudo junto, gerado; é o único arquivo que o app baixa |

## Publicar uma mudança

1. Mude ou copie uma ficha. O nome do arquivo é o identificador, e não muda depois de publicado.
2. Traduza os textos novos em `texts/en.json` e `texts/es.json`.
3. Na pasta do Infinity, ao lado desta, rode `cargo run --example catalogo -- ../infinity-deps`. Ele diz o que estiver
   errado e, com tudo certo, grava o `catalog.json`.
4. Envie. O app usa o novo na próxima vez que abrir.

## Versão mínima

Se a ficha usa algo que só uma versão nova do Infinity entende, ponha essa versão:

```json
"requires": "1.0.0-beta.7"
```

Nas versões anteriores, o jogo aparece com "atualize o Infinity". Se elas já tinham a ficha antiga, continuam com ela.

## Uma recompilação

Copie um dos arquivos de `recomps` e troque os dados. `title` é o nome na biblioteca, quando é outro. `proof` é onde está
dito que alguém foi do começo ao fim; sem ele, o jogo aparece como "Entra no jogo". `needs` completa a frase "Precisa
de…". Atualize `checked` com o dia em que conferiu.

`install` é a receita. Sem ela, só aparece a página do projeto:

```json
"install": {
  "steps": [
    { "do": "download", "package": "opengoal-windows" },
    { "do": "run", "program": "extractor.exe", "args": ["{jogo}", "--extract", "--game", "jak1"] }
  ],
  "file": ["iso"],
  "program": "gk.exe",
  "args": "--game jak1 --portable"
}
```

| Passo | O que faz |
| --- | --- |
| `download` | baixa o .zip da última versão que tenha `package` no nome, confere e abre na pasta do jogo; `sha256` é para versões antigas, em que o GitHub não informa um, `beta` aceita versões de teste e `keep` são os arquivos de ajustes do pacote que uma atualização não troca |
| `setup` | baixa o instalador .exe do projeto, abre e espera a pessoa terminar; `into` é a pasta que ele sugere, a partir da pasta pessoal |
| `copy` | copia o arquivo que a pessoa escolheu para `to` |
| `settings` | escreve os valores de `set` no `file` .json de ajustes do projeto, sem tocar nos outros |
| `run` | roda um programa ou script `.ps1` que veio no pacote e espera; o que ele escreve fica em `instalacao.log` |

`file` são as extensões do arquivo que a pessoa escolhe, e `{jogo}` é o caminho dele. `program` e `args` abrem o jogo.
Os caminhos partem da pasta do jogo e não saem dela. O trabalho mostrado na tela ("um toque", "pede a sua cópia do
jogo", "abre o instalador do projeto") vem dos passos. `shares` aponta outro jogo que já vem no mesmo programa.

`folder` aceita uma pasta como cópia do jogo e lista os arquivos que ela precisa ter; uma lista vazia aceita qualquer
uma. Quando `run` tem `problems`, o programa deve contar o que faz em linhas de JSON: `fraction`, de 0 a 1, move a
barra, e cada `error` mostra o texto escrito ali. `again` são os argumentos de uma atualização, quando o projeto guarda
a cópia e não precisa que ela seja escolhida de novo.

`launcher` é o programa, na mesma pasta, que abre a janela de opções do projeto.

`tuning` são os ajustes rápidos. `file` parte da pasta do jogo ou, com `base`, de `roaming` (`%APPDATA%`) ou `local`
(`%LOCALAPPDATA%`). `format` é `ini` (também para TOML), `compact` (`chave=valor`), `words` (`chave valor`) ou `json`, em
que `section` é o caminho até o objeto. `needs_file` espera o projeto criar o arquivo. Cada opção lista os valores do
arquivo e como aparecem na tela, que precisam de tradução. Confira os nomes e o padrão no código do projeto.

## Um emulador

| Campo | O que é |
| --- | --- |
| `name`, `emulator` | o console e o nome do emulador |
| `origin` | `{ "github": { "repository", "package", "end" } }`, com um pedaço do nome do pacote e como ele termina, ou `"dolphin"` |
| `program`, `args` | como começa o nome do programa e como ele abre um jogo; `{}` é o caminho do jogo |
| `portable` | como ele guarda tudo na própria pasta: `"already"`, `{ "file" }` ou `{ "folder" }`, que o app cria |
| `firmware` | `"none"`, `"ps3"` ou `{ "bios": "pasta" }` |
| `setup` | um arquivo de configuração já pronto, com as linhas dele |
| `games` | `{ "files": [extensões] }` ou `{ "folder": { "program", "info" } }`, para jogos que são uma pasta |
| `tuning` | os ajustes rápidos, como os de uma recompilação |

## Licença

[MIT](LICENSE). Cada projeto e cada jogo pertence aos seus donos.
