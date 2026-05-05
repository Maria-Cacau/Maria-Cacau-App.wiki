# Funcionalidade: Validação de CPF

- [Sobre](#sobre)
- [Processo](#quando)
- [Troubleshooting](#troubleshooting)

<br/>

## Sobre
A área de **CPF** tem como objetivo verificar **matematicamente** se um determinado CPF é válido. **Não é aceito esse CNPJ, apenas CPF.**

Todos CPF, para que seja válido, precisa seguir uma [regra matemática](https://clubes.obmep.org.br/blog/a-matematica-nos-documentos-a-matematica-dos-cpfs/). Dessa forma é possível verificar se o CPF recebido é minimamente válido.

Essa funcionalidade **não depende** de uma **planilha** ou conexão.
 
> [!WARNING]
> A validação **não é** feita pelo Governo (Receita Federal). Pode ser que um determinado número seja válido matematicamente mas que não exista ele oficialmente.


<br/>


## Processo

Apenas digital o CPF no campo. 
Não importa se ele vem com as máscara (dígitos). Vai ser verificado apenas os números apenas os números.

#### Válido
<p align="center">
    <img width=80% alt="feature-cpf-01" src="https://github.com/user-attachments/assets/7119b826-07d0-4ee5-abe9-799017cf06bc"/>
</p>

### Inválido

<p align="center">
    <img width=80% alt="feature-cpf-02" src="https://github.com/user-attachments/assets/7b68c791-4496-4bfc-9503-64a6dbdfb8b0"/>
</p>

> [!IMPORTANT]
> O **CPF válido** mostrado na imagem **foi pedido pela IA**. Não foi extraído de nenhuma base de dados ou algo do tipo
<details><summary>Pedido do CPF para IA</summary>
<p align="center">
    <img width=80% alt="feature-cpf-03" src="https://github.com/user-attachments/assets/761dfd15-c27c-48da-a32c-bb6635c9f7b5"/>
</p>
</details>

<br/>

----
## Troubleshooting
Caso ainda não tenha funcionado, veja mais sobre o processo de [reportar um problema](https://github.com/Gui25Reis/Maria-Cacau-Contagem/wiki/troubleshooting).