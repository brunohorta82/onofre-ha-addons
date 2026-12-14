# OnOfre CloudIO Link

Acesso remoto ao teu Home Assistant pela CloudIO, sem Nabu Casa, sem HA Link e sem abrir portas no router.
Ficas com um endereço `https://<id-da-casa>.casa.bhonofre.pt`, controlo nas apps OnOfre e Alexa.

Guia completo, com imagens: <https://github.com/brunohorta82/onofre-ha-addons#readme>

## Como ligar

1. **Inicia** o add-on e abre-o (**Abrir a interface web** ou «CloudIO Link» na barra lateral).
2. Aparece um **código de 8 caracteres** e um **QR** (também numa notificação e no registo).
3. Na **app OnOfre**: **Integrações › Home Assistant › Ligar**, lê o QR ou escreve o código. Ou no painel da
   CloudIO: <https://cloudio.bhonofre.pt/panel/#home-assistant/ligar>.
4. Na app, carrega em **Autorizar** e entra com o teu utilizador do Home Assistant (o login normal).

O código vale 10 minutos; depois aparece outro sozinho.

## A alteração ao configuration.yaml (uma vez)

Para aceitar pedidos pelo túnel, o Home Assistant precisa de:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.32.0/23
```

- **Sem bloco `http:`:** o add-on junta estas linhas sozinho (com uma cópia de segurança
  `configuration.cloudio-link-<data>.bak` ao lado e verificação da configuração) e pede para reiniciares o Home
  Assistant uma vez. Usa o botão **Reiniciar Home Assistant** no ecrã do add-on.
- **Já tens um bloco `http:`:** o add-on não lhe mexe. Junta-lhe `use_x_forwarded_for: true` e a linha
  `- 172.30.32.0/23` em `trusted_proxies`, e reinicia.

Sem isto, o endereço remoto responde **400: Bad Request**.

## Desemparelhar e revogar

- **Desemparelhar** (ecrã do add-on): apaga as credenciais locais e mostra um código novo.
- **Revogar acesso remoto** (app OnOfre › Acessos): corta o túnel do lado da CloudIO de imediato.
- **Revogar autorização** (app OnOfre › Acessos, ou Perfil › Segurança no Home Assistant): retira o token da
  CloudIO.

## Problemas comuns

| Sintoma | O que fazer |
|---|---|
| Túnel em baixo | Vê o registo do add-on; o Home Assistant precisa de Internet (porta 443 para fora). «Tentar outra vez» na app ou reinicia o add-on. |
| Autorização expirada | Na app, «Autorizar de novo». |
| 400: Bad Request | Falta a alteração ao configuration.yaml ou o reinício (aviso no ecrã do add-on). |
| Código expirado/recusado | Usa o código que está agora no ecrã ou «Gerar outro código». |

## Opções

| Opção | Por omissão | |
|---|---|---|
| `cloudio_url` | `https://cloudio.bhonofre.pt` | Servidor da CloudIO. Mudar apaga o emparelhamento. |
| `log_level` | `info` | Detalhe do registo (`debug` para diagnosticar). |

## Privacidade

O Home Assistant e os teus dados ficam em casa; a CloudIO só encaminha a ligação cifrada. O login é sempre o do
teu Home Assistant. As credenciais da casa ficam em `/data` do add-on. Backups: 5 GB por casa em
`https://backups.casa.bhonofre.pt` (credenciais ainda pedidas ao suporte).

---

## English

Remote access to Home Assistant through CloudIO: start the add-on, open it, enter the 8-character code (or scan the
QR) in the **OnOfre app › Integrations › Home Assistant** or the CloudIO panel, then **Authorize** with your normal
Home Assistant login. Home Assistant needs `http: use_x_forwarded_for: true` and `trusted_proxies: [172.30.32.0/23]`:
the add-on adds them when there is no `http:` block (backup + config check, then one restart); if you already have
one it leaves it alone and shows the lines to add. Without it the remote address answers 400 Bad Request.
**Unpair** on this page drops the local credentials; **Revoke remote access** in the app cuts the tunnel server-side.
Full guide: <https://github.com/brunohorta82/onofre-ha-addons/blob/main/README.en.md>
