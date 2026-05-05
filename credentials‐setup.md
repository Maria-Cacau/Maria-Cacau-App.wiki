# Configurando as credenciais

- [Sobre](#sobre)
- [Quando](#quando)
- [Como](#como)
- [Troubleshooting](#troubleshooting)

<br/>

## Sobre
Como a aplicação agora está integrada diretamente com o Google Sheets, é necessário passar a autenticação para o projeto. Essa autenticação no fim das contas acaba sendo um arquivos do tipo `.json`, onde tem todos os dados necessário para fazer o processo de autenticação e autorização.

> [!IMPORTANT]
> Esse fluxo só vai ser feito uma única vez **por máquina**. Não é necessário fazer mais de uma vez.

<br/>

## Quando
Para saber se é necessário fazer a configuração do certificado, vai mostrar uma mensagem com fundo amarelo na _status bar_ dizendo: "Credenciais não configuradas"

<p align="center">
    <img width=80% alt="cred-01" src="https://github.com/user-attachments/assets/365f3915-efa4-4321-addb-b62e52fbd1dd"/>
</p>

<br/>



## Como

### 1. Segurança > Configurar certificado

<p align="center">
    <img width=80% alt="cred-02" src="https://github.com/user-attachments/assets/5c969431-c8eb-446c-85d3-e757c3e24570"/>
</p>

### 2. Escolher o certificado

> [!WARNING]
> Peça a um administrador o arquivo com as credenciais para completar essa etapa.

<p align="center">
    <img width=60% alt="cred-03" src="https://github.com/user-attachments/assets/9913e4af-7ae9-46a2-a92b-1ddfd648f84c"/>
</p>

### 3. Sucesso
Popup **e** mensagem de sucesso é mostrado.

<p align="center">
    <img width=80% alt="cred-04" src="https://github.com/user-attachments/assets/d7b84a5b-94a2-4198-a495-4eaf75fa48ef"/>
</p>

<br/>

----
## Troubleshooting
Caso tenha dado algum erro nessa etapa:
- Certifique de que foi selecionado o arquivo correto
- O arquivo correto é do tipo `.json`

Caso ainda não tenha funcionado, veja mais sobre o processo de [reportar um problema](https://github.com/Gui25Reis/Maria-Cacau-Contagem/wiki/troubleshooting).