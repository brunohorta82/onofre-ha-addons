# Changelog

## 0.1.1

- O estado na CloudIO deixa de ficar desatualizado depois de emparelhar: enquanto a CloudIO não disser «Online», o
  heartbeat é feito a cada 15 s (nos primeiros 10 min) e depois a cada 60 s, em vez de 300 s. Quando o túnel liga
  e no botão «Verificar outra vez» há um heartbeat logo.
  / CloudIO status no longer goes stale after pairing: heartbeats every 15 s until it says Online.
- A página mostra há quanto tempo o estado foi verificado («verificado há X min»).

## 0.1.0

- Primeira versão / first release.
- Emparelhamento por código de 8 caracteres e QR (`POST /ha/addon/pairing`), com renovação automática do código.
- Túnel frpc v0.72.0 para `tunel.casa.bhonofre.pt` (wss), com heartbeat de 30 s e reinício automático.
- Heartbeat para a CloudIO a cada 300 s; acesso revogado (403) volta ao emparelhamento.
- `trusted_proxies`: junta o bloco `http:` ao configuration.yaml quando não existe (cópia + verificação) ou
  mostra as linhas a acrescentar quando já existe; botão para reiniciar o Home Assistant.
- Página no Home Assistant (ingress) com código, QR, estado e «Desemparelhar»; notificações persistentes.
- Home Assistant com HTTPS próprio (ssl_certificate) suportado.
