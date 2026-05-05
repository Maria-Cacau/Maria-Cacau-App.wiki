# Funcionalidade: Resumo das Entregas

- [Sobre](#sobre)
- [Processo](#quando)
- [Outros](#como)
  - [Chamadas cacheadas](#chamadas-cacheadas)
- [Troubleshooting](#troubleshooting)

<br/>

## Sobre
A área de **entregas** tem como objetivo pegar o resumo dos tipos de entrega do dia. Além disso acaba mostrando se alguma dessas entregas tem alguma pendência de pagamento, para que possa acionar o cliente com antecedência antes de enviar o produto sem estar pago.

> [!WARNING]
> Para realizar a consulta do resumo, é necessário ue tenha feito as [configurações iniciais]() (configuração do certificado e planilha).


<br/>


## Processo

### 1. Selecione o data
Por padrão está pegando a data do dia.

<p align="center">
    <img width=80% alt="feature-delivery-01" src="https://github.com/user-attachments/assets/e5e6776e-84d3-43d2-9b1b-6d2043c1f804"/>
</p>

### 2. OK 
Uma vez feito a consulta, a barra de status fica laranja, indicando que a consulta está em andamento!

<p align="center">
    <img width=80% alt="feature-delivery-02" src="https://github.com/user-attachments/assets/468580da-dffd-4ce2-b64a-bcff5f7854ae"/>
</p>

> [!IMPORTANT]
> - Não é possível fazer duas consultas ao mesmo tempo -- os botões ficam desativados até q um consulta seja finalizada.
> - A primeira consulta pode demorar um pouco mais; As outras acabam sendo mais rápidas. :)


### 3. Sucesso
- O resumo + gráfico é gerado
- _status bar_ fica verde, podendo realizar novas consultas

<p align="center">
    <img width=80% alt="feature-delivery-03" src="https://github.com/user-attachments/assets/e1b4e96b-cff2-497d-b8a1-138436e6a273"/>
</p>


<br/>

## Outros

### Chamadas cacheadas
Para evitar consultas desnecessárias, o resulta da consulta realizada da datas é salvo em cache. Assim, se caso é pedido novamente a mesma data, vai ser retornado o mesmo resultado já realizado.

Se necessário, é possível fazer a limpeza do cache.

<p align="center">
    <img width=80% alt="feature-product-04" src="https://github.com/user-attachments/assets/2d2223c4-9205-40b9-a0bd-3bc4a7f9c78d"/>
</p>

<br/>


----
## Troubleshooting
Caso tenha dado algum erro nessa etapa:
- Feche o app, abre novamente e tente realizar uma nova consulta.

Caso ainda não tenha funcionado, veja mais sobre o processo de [reportar um problema](https://github.com/Gui25Reis/Maria-Cacau-Contagem/wiki/troubleshooting).