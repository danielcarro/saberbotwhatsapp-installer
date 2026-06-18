# SaberBotWhatsapp - Instalador Windows

Repositorio publico exclusivo para disponibilizar o instalador do SaberBotWhatsapp.

O codigo-fonte do aplicativo fica em outro repositorio. Este repositorio existe apenas para facilitar o download da versao instalavel para Windows.

## Download

Baixe a versao mais recente pela pagina de Releases:

https://github.com/danielcarro/saberbotwhatsapp-installer/releases/latest

Download direto da versao v1.0.0:

https://github.com/danielcarro/saberbotwhatsapp-installer/releases/download/v1.0.0/SaberBotWhatsapp_v1.0.0_Installer.exe

## Sobre o SaberBotWhatsapp

SaberBotWhatsapp e um aplicativo desktop para Windows que auxilia no envio de campanhas pelo WhatsApp Web, com interface grafica, preparacao de listas CSV, controle de campanhas, relatorios e conexao persistente via Chrome.

Principais recursos:

- Interface desktop para Windows
- Importacao e preparacao de listas CSV
- Campanhas com mensagem personalizada
- Envio via WhatsApp Web
- Leitura de QR Code pela interface
- Sessao persistente do WhatsApp
- Delays e limites de envio configuraveis
- Relatorios locais de envios

## Requisitos

- Windows 10 ou superior
- Google Chrome instalado
- Conta WhatsApp ativa
- Conexao com a internet

Nao e necessario instalar Python para usar a versao distribuida pelo instalador.

## Instalacao

1. Baixe o arquivo `SaberBotWhatsapp_v1.0.0_Installer.exe`.
2. Execute o instalador.
3. Siga as etapas exibidas na tela.
4. Abra o SaberBotWhatsapp pelo atalho criado no Windows.

Na primeira execucao, o aplicativo pode precisar abrir a tela de conexao do WhatsApp para leitura do QR Code.

## Primeiro uso

1. Abra o aplicativo.
2. Entre na tela WhatsApp.
3. Conecte sua conta lendo o QR Code com o celular.
4. Importe uma lista de contatos em CSV.
5. Prepare a lista pela tela Listas.
6. Crie uma campanha.
7. Selecione a lista preparada.
8. Inicie o envio pela tela Campanhas.

## Formato das listas

O aplicativo tenta detectar automaticamente as colunas de nome e telefone.

Colunas comuns aceitas para nome:

- nome
- pessoa
- cliente
- contato
- razao social
- nome fantasia

Colunas comuns aceitas para telefone:

- telefone
- celular
- whatsapp
- whats
- fone
- numero

Os numeros sao normalizados para o padrao brasileiro com DDI `55` quando necessario.

## Dados locais

O aplicativo salva dados localmente no computador do usuario, incluindo:

- Banco SQLite com campanhas, contatos e relatorios
- Listas importadas e processadas
- Perfil local do Chrome usado para manter a sessao do WhatsApp Web

Esses dados nao sao enviados para este repositorio.

## Avisos importantes

- O primeiro login no WhatsApp exige leitura manual do QR Code.
- O envio depende do funcionamento atual do WhatsApp Web.
- Use limites e pausas adequadas para reduzir riscos de bloqueio.
- O uso do aplicativo deve respeitar as regras do WhatsApp e a legislacao aplicavel.
- Nao use listas sem consentimento ou origem legitima.

## Versao atual

- Versao: `v1.0.0`
- Arquivo: `SaberBotWhatsapp_v1.0.0_Installer.exe`
- Plataforma: Windows

## Suporte

Para suporte, melhorias ou relato de problemas, use os canais oficiais da Saber Apps ou abra uma issue no repositorio principal do projeto, quando disponivel.

---

Saber Apps - Todos os direitos reservados.
