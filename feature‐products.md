# Funcionalidade: Resumo dos Produtos

- [Sobre](#sobre)
- [Processo](#quando)
- [Outros](#como)
  - [Chamadas cacheadas](#chamadas-cacheadas)
  - [Selecionar outra planilha](#selecionar-outra-planilha)
- [Troubleshooting](#troubleshooting)

<br/>

## Sobre
A área de produtos tem como objetivo pegar o resumo dos produtos em um intervalo de datas. Esse resumo acaba sendo gerado com três informações:
- Soma de todos os produtos do período
- Soma dos produtos de cada dia (do período)
- Resumo por pedido

> [!WARNING]
> Para realizar a consulta do resumo, é necessário ue tenha feito as [configurações iniciais]() (configuração do certificado e planilha).


<br/>


## Processo

### 1. Selecione o período
Por padrão está pegando a data de inicio e fim da semana atual.

<p align="center">
    <img width=80% alt="feature-product-01" src="https://github.com/user-attachments/assets/4c26515f-f8a2-4b54-af3d-6279d677176a"/>
</p>

### 2. OK 
Uma vez feito a consulta, a barra de status fica laranja, indicando que a consulta está em andamento!

<p align="center">
    <img width=80% alt="feature-product-02" src="https://github.com/user-attachments/assets/b2c08135-5fa6-43ed-87e5-54514f4a4315"/>
</p>

> [!IMPORTANT]
> - Não é possível fazer duas consultas ao mesmo tempo -- os botões ficam desativados até q um consulta seja finalizada.
> - A primeira consulta pode demorar um pouco mais; As outras acabam sendo mais rápidas. :)


### 3. Sucesso
- O resumo + gráfico é gerado
- _status bar_ fica verde, podendo realizar novas consultas

<p align="center">
    <img width=80% alt="feature-product-03" src="https://github.com/user-attachments/assets/8054caec-9dc7-4f44-9fb7-be60e40faa57"/>
</p>


<br/>

## Outros

### Chamadas cacheadas
Para evitar consultas desnecessárias, o resulta da consulta realizada no intervalo de datas é salvo. Assim, se caso é pedido novamente o mesmo período, vai ser retornado o mesmo resultado.

Se necessário, é possível fazer a limpeza do cache.

<p align="center">
    <img width=80% alt="feature-product-04" src="https://github.com/user-attachments/assets/2d2223c4-9205-40b9-a0bd-3bc4a7f9c78d"/>
</p>


### Selecionar outra planilha
A partir da versão 4.0 é possível cadastrar mais de uma planilha. Antes de fazer a consulta, é possível fazer a seleção da planilha desejada. A planilha que vai ser usada na consulta e mostrada na barra de status.

> [!NOTE]
> Por padrão a última planilha adicionada fica pré selecionada.

<p align="center">
    <img width=80% alt="feature-product-05" src="https://github.com/user-attachments/assets/a03de3d8-390e-4c38-bd86-5c764e02d278"/>
</p>

<br/>


----
## Troubleshooting
Caso tenha dado algum erro nessa etapa:
- Feche o app, abre novamente e tente realizar uma nova consulta.

Caso ainda não tenha funcionado, veja mais sobre o processo de [reportar um problema](https://github.com/Gui25Reis/Maria-Cacau-Contagem/wiki/troubleshooting).