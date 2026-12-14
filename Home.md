# Para que serve esta wiki

Ela guarda as **imagens do site de ajuda do MC Consultas**, para o repositório do app não encher de
arquivos. Não é a ajuda em si: quem usa o app deve abrir o site de ajuda.

| O quê | Onde fica |
|---|---|
| Prints das telas | Aqui, na pasta `images/` |
| Textos das páginas e mensagens de erro | Pasta `docs/` do [repositório do app](https://github.com/Maria-Cacau/Maria-Cacau-App) |
| Site pronto | Montado a partir dos dois; ainda não publicado |

## Como uma imagem entra aqui

1. O PR no app que precisa da imagem tem um número, por exemplo 123.
2. A imagem vai na branch `pr-123` desta wiki, dentro de `images/`.
3. No merge do PR, a branch entra sozinha na wiki e é apagada.

**Não mudar nada direto na `master`:** o site publicado é montado a partir dela.

## Regras das imagens

- Nome em inglês, com a tela, o número do passo e o que aparece: `products-2-query.png`.
- Só dados fictícios. Nunca nome, telefone, e-mail ou endereço de cliente.
- Imagem que nenhuma página usa deve ser apagada.
