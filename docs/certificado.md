---
abertura: O certificado é o arquivo que autoriza o app a acessar a planilha. Só precisa ser feito **uma vez por computador**.
---

## Quando fazer {faixa indice ao-lado}

Quando o rodapé mostrar **Credenciais não configuradas**.

!!! alerta "Importante"
    Peça o arquivo a quem administra a planilha. Trate como uma senha: não mande em grupo nem deixe em pasta compartilhada.

![Rodapé com o aviso de credenciais não configuradas](certificate-1-status.png)

## Como fazer

### 1. Menu > Configurações

![Menu com Configurações em destaque](certificate-2-settings.png)

### 2. Segurança > Selecionar certificado

![Botão Selecionar certificado](certificate-3-select.png)

### 3. Escolha o arquivo e clique em Abrir

É o arquivo que termina em `.json`.

![Janela de escolha do arquivo](certificate-4-file.png)

### 4. Pronto

O **Status** muda para **Configurado**, e o aviso some do rodapé.

![Certificado configurado](certificate-5-done.png)

Agora [conecte a planilha](conectar.html).

## Trocar ou remover

**Selecionar certificado** troca pelo arquivo novo. **Limpar certificado** remove o atual.

![Botões para trocar e remover o certificado](certificate-6-change.png)

!!! alerta "Cuidado"
    O acesso à Meta vem no mesmo arquivo. Se o certificado novo não tiver os dados da Meta, o envio de vendas para de funcionar.

## Não funcionou?

Veja [problemas com o certificado](erros.html#certificado).

erros: Certificado
