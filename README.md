# THUNDER — canal de atualização

Este repositório é o **canal de atualização automática do THUNDER**,
o assistente pessoal do Sr. Oliveira (Oliveira Industries).

- `manifesto.json` — versão atual, endereço do pacote e SHA-256.
- `pacote.b64` — o pacote do app (zip só com o código Python) em
  base64, porque aqui só entra texto.

Ao abrir pelo atalho, o launcher do THUNDER lê o manifesto, baixa o
pacote se houver versão nova, confere o SHA-256 e só então aplica —
com backup e volta atrás se algo falhar. Sem baixar arquivo na mão.

Não edite estes arquivos na mão: quem publica é o Ninja, a cada versão.
