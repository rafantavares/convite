# Convite

Convite virtual com confirmação de presença e painel de controle. HTML, CSS e JavaScript puros, com Firebase (Firestore e login Google) e GitHub Pages.

| Arquivo | Função |
|---|---|
| `index.html` | Convite. Abre com `?c=CODIGO` |
| `painel.html` | Painel, com login Google |
| `config.js` | Dados do projeto no Firebase |
| `firestore.rules` | Regras de segurança do banco |
| `capa.jpg` | Imagem da prévia do link no WhatsApp |

## Instalação

1. **Criar o projeto.** Em https://console.firebase.google.com, crie um projeto (o Google Analytics não é necessário).
2. **Ligar o login.** Em Authentication, método de login, ative **Google**.
3. **Criar o banco.** Em Firestore Database, crie o banco em **modo de produção**, região `southamerica-east1` (São Paulo).
4. **Publicar as regras.** No `firestore.rules`, troque `SEU-EMAIL@gmail.com` pelo seu e-mail. Cole o arquivo inteiro na aba **Regras** do Firestore e publique.
5. **Preencher o `config.js`.** Nas configurações do projeto, adicione um app da Web e copie `apiKey`, `authDomain`, `projectId` e `appId`.
6. **Publicar o site.** Suba estes arquivos num repositório chamado `convite`. Em Settings, Pages, publique a partir da branch `main`, pasta raiz.
7. **Autorizar o endereço.** Em Authentication, configurações, domínios autorizados, adicione `rafantavares.github.io`.
8. **Abrir o painel.** Entre em https://rafantavares.github.io/convite/painel.html. O primeiro acesso cria as configurações iniciais.

Se o repositório tiver outro nome, ajuste o endereço de `og:image` no `index.html`.

## Conferir antes de enviar

- Abrir o painel com uma conta não autorizada: o acesso deve ser negado.
- Abrir um convite em janela anônima, responder e ver a resposta chegar ao painel.
- Alterar a resposta e conferir de novo.
- Mudar o prazo para ontem: o convite deve recusar novas respostas.

Nunca coloque a lista de convidados no repositório: ela fica só no Firestore.
