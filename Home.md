# Para que serve esta wiki

Ela guarda os **textos e as imagens do site de ajuda do MC Consultas**, para o repositório do app não encher de
arquivos. Não é a ajuda em si: quem usa o app deve abrir o site de ajuda.

| O quê | Onde fica |
|---|---|
| Prints das telas | Aqui, na pasta `images/` |
| Textos das páginas e mensagens de erro | Aqui, na pasta `docs/` |
| O que transforma tudo em site | `tools/docs_site`, no [repositório do app](https://github.com/Maria-Cacau/Maria-Cacau-App) |
| Site pronto | Montado a partir daqui; ainda não publicado |

## Como uma mudança entra aqui

1. O PR no app que precisa da mudança tem um número, por exemplo 123.
2. O texto ou a imagem vai na branch `pr-123` desta wiki.
3. No merge do PR, a branch entra sozinha na wiki e é apagada.

**Não mudar nada direto na `master`:** o site publicado é montado a partir dela.

## Regras dos textos

- Marcas como `{faixa}` e `!!! info` são do visual do site; aqui elas aparecem como texto.
- Página nova entra também no `docs/site.yml`.

## Regras das imagens

- Nome em inglês, com a tela, o número do passo e o que aparece: `products-2-query.png`.
- Seta e quadrado vermelho só nos passo a passo. Na página inicial e em Novidades a imagem mostra a tela limpa: `screen-*.png`.
- Só dados fictícios. Nunca nome, telefone, e-mail ou endereço de cliente.
- Imagem que nenhuma página usa deve ser apagada.
