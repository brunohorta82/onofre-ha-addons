# Add-ons OnOfre para Home Assistant

🇬🇧 [English version](README.en.md)

[![Adicionar ao meu Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fbrunohorta82%2Fonofre-ha-addons)

Este repositório tem os add-ons da OnOfre para o Home Assistant. Para já tem um:

| Add-on | Para quê |
|---|---|
| [**OnOfre CloudIO Link**](cloudio_link/) | Acesso remoto ao teu Home Assistant pela CloudIO, sem Nabu Casa, sem HA Link e sem abrir portas no router. |

---

## OnOfre CloudIO Link

### O que é

O OnOfre CloudIO Link liga o teu Home Assistant à [CloudIO](https://cloudio.bhonofre.pt) por um túnel seguro.
A partir daí tens:

- **Um endereço remoto só teu**, `https://<id-da-casa>.casa.bhonofre.pt`, com certificado HTTPS válido, que
  funciona no browser e na app oficial do Home Assistant (Companion), em qualquer lado.
- **Controlo nas apps OnOfre** (iOS e Android) e no painel da CloudIO.
- **Alexa** com os dispositivos do Home Assistant, pela ponte da CloudIO.

Substitui a Nabu Casa (Home Assistant Cloud) ou o HA Link para o acesso remoto. Não precisas de IP fixo, DNS
dinâmico, port forwarding nem de certificados: o túnel sai do teu Home Assistant para a CloudIO, por isso
funciona atrás de qualquer router, CGNAT ou rede móvel.

<p align="center">
  <img src="docs/img/ingress-emparelhar.png" width="380" alt="Ecrã do add-on com o código e o QR">
  <img src="docs/img/ingress-ligado.png" width="380" alt="Ecrã do add-on emparelhado">
</p>

### Requisitos

- **Home Assistant OS** ou **Home Assistant Supervised**. Só estas instalações têm add-ons.
  - Quem tem o Home Assistant em **Container** (Docker) ou **Core** não consegue instalar add-ons, logo não
    consegue usar este. Ainda não há alternativa para esses casos.
- Um computador de 64 bits: **aarch64** (Raspberry Pi 4/5, Home Assistant Green/Yellow, etc.) ou **amd64**
  (mini-PC, NUC, máquina virtual). O próprio Home Assistant deixou de suportar sistemas de 32 bits.
- Uma conta OnOfre / CloudIO (a mesma das apps OnOfre).
- Ligação à Internet. O túnel usa HTTPS normal (porta 443 para fora), que todas as redes deixam passar.

### 1. Adicionar o repositório

**Com um clique:** carrega no botão em baixo. Abre o teu Home Assistant já no ecrã certo; confirma em
**Adicionar**.

[![Adicionar ao meu Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fbrunohorta82%2Fonofre-ha-addons)

**À mão:**

1. No Home Assistant, abre **Definições › Add-ons** e carrega em **Loja de add-ons** (canto inferior direito).
2. Carrega nos **⋮** (canto superior direito) › **Repositórios**.
3. Cola `https://github.com/brunohorta82/onofre-ha-addons` e carrega em **Adicionar**, depois em **Fechar**.
4. Se o add-on não aparecer logo, carrega em **⋮ › Procurar atualizações** e recarrega a página.

> Isto não é o HACS. O HACS instala integrações e cartões; os add-ons instalam-se pela Loja de add-ons do
> próprio Home Assistant.

### 2. Instalar e arrancar o add-on

1. Na Loja de add-ons, desce até **Add-ons OnOfre para Home Assistant** e abre **OnOfre CloudIO Link**.
2. Carrega em **Instalar**. Na primeira vez pode levar um ou dois minutos, porque a imagem é construída no
   teu Home Assistant.
3. Liga **Iniciar no arranque** e **Mostrar na barra lateral** (dá jeito para veres o código), e carrega em
   **Iniciar**.
4. Abre o add-on (**Abrir a interface web** ou «CloudIO Link» na barra lateral).

Não há nada para configurar. As opções existem só para casos especiais (ver [Opções](#opções)).

### 3. Emparelhar com o código ou o QR

Quando arranca pela primeira vez, o add-on mostra um **código de 8 caracteres** (por exemplo `K7QM-4T2X`) e um
**QR**. O mesmo código aparece numa notificação do Home Assistant e no registo do add-on.

Escolhe uma das formas:

- **App OnOfre (iOS ou Android):** **Integrações › Home Assistant › Ligar**. Lê o QR com a câmara ou escreve o
  código.
- **Painel da CloudIO:** abre <https://cloudio.bhonofre.pt/panel/#home-assistant/ligar>, entra com a tua conta
  e escreve o código. Também podes carregar em **Abrir no painel da CloudIO** no ecrã do add-on, que já leva o
  código.

O código vale **10 minutos**. Depois disso o add-on pede outro sozinho; usa sempre o que estiver no ecrã.
Também podes carregar em **Gerar outro código**.

Logo que aprovas, o add-on recebe as credenciais da casa, liga o túnel e o ecrã passa a **Emparelhado com a
CloudIO**, com o endereço remoto da tua casa.

### 4. Autorizar a CloudIO no Home Assistant

Para as apps OnOfre e a Alexa controlarem os teus dispositivos, a CloudIO precisa de autorização no teu Home
Assistant. A app (ou o painel) mostra o passo **Autorizar**:

1. Carrega em **Autorizar**. Abre a página de login do **teu** Home Assistant, pelo teu endereço remoto.
2. Entra com o teu utilizador do Home Assistant, como fazes sempre.
3. Volta para a app sozinha, com o estado **Online**.

A CloudIO nunca vê a tua palavra-passe: o Home Assistant entrega-lhe um token, que ela renova sozinha. Podes
retirar essa autorização a qualquer momento (ver [Desemparelhar e revogar](#desemparelhar-e-revogar)).

### 5. A alteração ao configuration.yaml (uma vez)

O Home Assistant só aceita pedidos que passam por um proxy (como o túnel) se lhe disseres de onde vêm. Sem
isso, o endereço remoto responde **400: Bad Request**. São estas linhas no `configuration.yaml`:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.32.0/23
```

`172.30.32.0/23` é a rede interna onde correm os add-ons; não abre nada para fora.

**Se ainda não tens um bloco `http:`** (o caso mais comum), o add-on trata disto sozinho:

1. Guarda uma cópia do ficheiro ao lado, com o nome `configuration.cloudio-link-AAAAMMDD-HHMMSS.bak`.
2. Junta as linhas ao fim do `configuration.yaml`, com um comentário a dizer que foi o add-on.
3. Pede ao Home Assistant para verificar a configuração. Se der erro, repõe a cópia e não mexe em mais nada.
4. Mostra uma notificação e um aviso no ecrã do add-on: **falta reiniciar o Home Assistant uma vez**. Carrega
   em **Reiniciar Home Assistant** no add-on, ou usa **Definições › Sistema › ⏻ › Reiniciar o Home Assistant**.

**Se já tens um bloco `http:`** (por exemplo com SSL próprio, outra porta ou outro proxy como o NGINX ou o
Cloudflare), o add-on **não lhe mexe**. Mostra no ecrã, numa notificação e no registo as linhas a acrescentar.
Junta ao teu bloco `http:` existente só o que falta, sem repetir `http:`:

```yaml
http:
  # ... o que já lá tens (ssl_certificate, server_port, etc.)
  use_x_forwarded_for: true
  trusted_proxies:
    - 172.30.32.0/23   # junta esta linha à lista, se já tiveres trusted_proxies
```

Depois reinicia o Home Assistant. O add-on verifica de 2 em 2 minutos e o aviso desaparece quando está tudo
certo. Também podes carregar em **Verificar outra vez**.

> Se o teu Home Assistant usa HTTPS diretamente (`ssl_certificate` no bloco `http:`), o add-on deteta-o e liga
> o túnel por HTTPS ao Home Assistant. Não tens de fazer mais nada.

### O endereço da tua casa

Cada casa tem um endereço fixo: `https://<id-da-casa>.casa.bhonofre.pt` (está no ecrã do add-on e na app).

- Abre-o no browser para usares o Home Assistant de fora de casa, com o login normal do Home Assistant.
- Na **app Home Assistant (Companion)**: **Definições › Companion app › Servidores › (o teu servidor) ›
  URL externo**, e põe lá este endereço.
- Se voltares a emparelhar (add-on reinstalado ou Home Assistant novo na mesma conta), o endereço mantém-se.

### Alexa

Com a casa emparelhada e a CloudIO autorizada, a skill OnOfre da Alexa passa a usar o teu Home Assistant pela
CloudIO.

1. Na app Alexa, ativa a skill **OnOfre** (se ainda não estiver) e entra com a tua conta OnOfre.
2. Diz «Alexa, descobre dispositivos» ou usa **Dispositivos › + › Adicionar dispositivo** na app Alexa.

Se a autorização expirar (ver em baixo), a Alexa deixa de controlar os dispositivos do Home Assistant até
autorizares outra vez. O Google Home ainda não está ligado ao Home Assistant pela CloudIO.

### Desemparelhar e revogar

| Queres… | Onde |
|---|---|
| Desligar o túnel deste Home Assistant | Ecrã do add-on › **Desemparelhar**. Apaga as credenciais locais e mostra um código novo. |
| Cortar o acesso remoto de imediato (por exemplo, perdeste o equipamento) | App OnOfre › Home Assistant › **Acessos › Revogar acesso remoto**. O túnel cai em segundos e o add-on volta ao emparelhamento. |
| Retirar a autorização da CloudIO no Home Assistant | App OnOfre › **Acessos › Revogar autorização**, ou no Home Assistant: **Perfil › Segurança › Tokens de atualização**, apaga «OnOfre CloudIO». |
| Retirar o Home Assistant da conta | App OnOfre › **Acessos › Desligar o Home Assistant**. |
| Deixar de usar de vez | Faz o de cima, desinstala o add-on e, se quiseres, apaga o bloco `http:` que o add-on juntou (tem o comentário «OnOfre CloudIO Link»). |

O «Desemparelhar» no add-on só apaga as credenciais deste lado. Para cortar também do lado da CloudIO, usa
**Revogar acesso remoto** na app.

### Resolução de problemas

**O túnel está em baixo** (app: «Túnel em baixo»; add-on: Túnel «A ligar…»)
- Confirma que o add-on está a correr e vê o **Registo** do add-on.
- Confirma que o Home Assistant tem Internet. O túnel só precisa de sair pela porta 443.
- Na app, carrega em **Tentar outra vez**. Se continuar, reinicia o add-on.
- Se o registo disser que o acesso foi revogado, o add-on já mostra um código novo: emparelha outra vez.

**A autorização expirou** (app: «Autorização expirada»)
- Acontece se apagaste o token da CloudIO no Home Assistant, mudaste de utilizador ou restauraste uma cópia
  antiga. Na app, carrega em **Autorizar de novo** e entra outra vez no Home Assistant.

**O endereço remoto mostra «400: Bad Request»**
- Falta a alteração ao `configuration.yaml` ou falta reiniciar o Home Assistant. Vê o aviso no ecrã do add-on
  e a secção [A alteração ao configuration.yaml](#5-a-alteração-ao-configurationyaml-uma-vez).
- Se tens `trusted_proxies` com outros endereços, confirma que `172.30.32.0/23` também está na lista.
- No registo do Home Assistant aparece «A request from a reverse proxy was received from 172.30.33.x, but your
  HTTP integration is not set-up for reverse proxies»: é exatamente isto.

**O código expirou ou foi recusado**
- Os códigos valem 10 minutos e só servem uma vez. O add-on gera outro sozinho; usa o que está no ecrã agora
  ou carrega em **Gerar outro código**.
- «Demasiados pedidos»: espera uns minutos (há um limite de tentativas erradas por conta e de códigos por IP).

**O add-on não aparece na loja**
- Confirma que tens Home Assistant OS ou Supervised (**Definições › Sobre**). Em Container/Core não há loja de
  add-ons.
- **⋮ › Procurar atualizações** e recarrega a página.

**Bloqueio de IP / «Login attempt failed»**
- O add-on nunca tenta logins no teu Home Assistant. Se tens `ip_ban_enabled`, os pedidos de fora chegam pelo
  túnel com o IP real do visitante (por isso o `use_x_forwarded_for`), e o bloqueio aplica-se a quem errar a
  palavra-passe, não ao túnel.

Para mais detalhe, muda a opção **log_level** para `debug`, reinicia o add-on e vê o registo.

### Privacidade e segurança

- **O teu Home Assistant continua em casa.** A CloudIO só encaminha a ligação cifrada (HTTPS) entre quem acede
  e o teu Home Assistant; os dados, automações e históricos ficam na tua máquina.
- O login é sempre o do **teu** Home Assistant, com a tua palavra-passe e, se ativares, autenticação de dois
  fatores. A CloudIO não sabe a tua palavra-passe.
- Nada é aberto no teu router: o túnel é uma ligação de saída.
- O add-on guarda as credenciais da casa em `/data` (só o add-on lhes chega), com permissões 600.
- Cada casa tem o seu próprio token de túnel. Revogar o acesso corta o túnel logo, e um token antigo deixa de
  servir quando emparelhas outra vez.
- O add-on só mexe no `configuration.yaml` quando não há bloco `http:`, sempre com cópia de segurança e
  verificação da configuração.
- Permissões que o add-on pede ao Home Assistant: ler e escrever a pasta de configuração (para o
  `trusted_proxies`), criar notificações e verificar/reiniciar o Home Assistant quando carregas no botão.
- O código é aberto: está tudo neste repositório.

### Backups (5 GB)

Cada casa tem **5 GB** de espaço para cópias de segurança em `https://backups.casa.bhonofre.pt` (WebDAV), que
podes usar como destino das cópias de segurança do Home Assistant com a integração **WebDAV**
(**Definições › Dispositivos e serviços › Adicionar integração › WebDAV**); passa a aparecer como localização em
**Definições › Sistema › Cópias de segurança**.

> As credenciais de backup por casa ainda não são criadas automaticamente no emparelhamento. Até lá, pede-as
> ao suporte OnOfre. A app mostra o espaço usado quando estiver disponível.

### Opções

| Opção | Por omissão | Para quê |
|---|---|---|
| `cloudio_url` | `https://cloudio.bhonofre.pt` | Servidor da CloudIO. Só muda se te pedirem. Mudar este valor apaga o emparelhamento. |
| `log_level` | `info` | Detalhe do registo: `trace`, `debug`, `info`, `notice`, `warning`, `error`, `fatal`. |

---

## Para quem desenvolve

- Estrutura de repositório de add-ons padrão: `repository.yaml` na raiz e uma pasta por add-on.
- `cloudio_link/`: `config.yaml`, `Dockerfile` (imagem base oficial `ghcr.io/home-assistant/base`, Alpine, com
  s6-overlay e bashio), `rootfs/` (serviços s6 `cloudio`, `frpc`, `ingress`), `translations/`, `DOCS.md`.
- O contrato com a CloudIO está em
  [cloudio/docs/home-assistant-remote-access.md](https://github.com/brunohorta82/cloudio/blob/main/docs/home-assistant-remote-access.md).
- O frpc é o [frp](https://github.com/fatedier/frp) v0.72.0, descarregado no build e verificado por SHA-256.
- CI: lint com o [Home Assistant Add-on Linter](https://github.com/frenck/action-addon-linter), `shellcheck` e
  build da imagem para aarch64 e amd64 (`.github/workflows/`).

Licença: [MIT](LICENSE).
