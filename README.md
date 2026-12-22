# Anonym Wallet

![Anonym Wallet](docs/logo-original.png)

**Your Keys. Your Privacy. Your Anonymcoin.**
Crédito: **Iury Lee 2026**.

Carteira Android leve (lightweight) em **Go + Kotlin** para a BlockDAG do
**Anonymcoin (COIN)**: criar/importar carteira com seed de 25 palavras,
saldo em COIN + estimativa em BRL, enviar/receber (QR Code), histórico e
conectividade **Direta / Tor / I2P / DVPN** com fail-closed.

> ℹ️ **Pré-lançamento, ainda não auditado.** As moedas ficam na
> blockchain, não dentro do app: a Anonym Wallet é a chave para gastar
> (como num banco descentralizado, você é o seu próprio banco). Se o
> app der defeito, a mesma seed de 25 palavras abre a carteira na
> linha de comando (`anonymcoin-wallet-cli`) e as moedas continuam lá.
> O cuidado é o de sempre: **guarde a seed** — sem ela, ninguém
> recupera o acesso — e teste primeiro com valores pequenos.
> Ainda **não existe nó remoto público** do Anonymcoin: cada usuário
> conecta a carteira ao **seu próprio nó** (local ou remoto), como
> explicado abaixo. Nenhum servidor foi inventado ou embutido no app.

## O que ela NÃO faz

Sem mineração, sem nó completo, sem armazenar a BlockDAG e sem
sincronização integral da blockchain: é um cliente leve que fala
HTTP JSON-RPC com um daemon Anonymcoin (`anonymcoind`) e sincroniza só
os outputs da própria carteira.

---

## 📥 Baixar e instalar (Android)

1. Baixe o arquivo **`anonym-wallet.apk`** (na aba *Releases* deste
   repositório, ou o arquivo enviado junto do projeto).
2. No celular, abra o APK e permita a instalação de apps de fora da
   Play Store quando o Android perguntar ("instalar apps desconhecidos"
   para o app que você usou para baixar).
3. Requisitos: **Android 7.0 ou superior**, processador **arm64**
   (praticamente todos os celulares atuais).
4. Abra o **Anonym Wallet** e escolha:
   - **Criar carteira** — gera uma seed nova de 25 palavras
     (português ou inglês). Anote as 25 palavras **no papel**, na ordem,
     e confirme. Quem tem a seed tem as moedas: nunca fotografe, nunca
     envie para ninguém, nunca digite em site nenhum.
   - **Importar carteira** — digite sua seed de 25 palavras existente
     (formato Electrum-style 24 + 1 palavra de checksum, **não é BIP39**).
5. Defina uma senha forte. A carteira fica criptografada no aparelho;
   as chaves **nunca** saem do celular e a seed nunca é enviada a
   servidor nenhum.

Sem nó conectado, o app funciona offline: cria/importa carteira, mostra
endereço e saldo local da última sincronização. Para ver saldo
atualizado, enviar e receber, conecte ao seu nó (abaixo).

---

## 🔌 Conectar ao seu nó

A carteira fala com o daemon pela porta **RPC 31206** (mainnet).
O endpoint é configurado no app em
**Configurações → Endpoint do nó**.

> ⚠️ **Segurança do RPC:** o RPC do daemon **não tem senha**. Nunca
> exponha a porta 31206 direto para a internet (nada de abrir porta no
> roteador). Para acesso remoto, use Tor, I2P, DVPN/WireGuard ou um
> proxy HTTPS — veja as opções abaixo.

### Opção 1 — Nó local (PC na mesma rede Wi-Fi)

Ideal para testar em casa. O celular e o PC precisam estar na
**mesma rede Wi-Fi**.

1. No PC, rode o daemon escutando na rede local (por padrão ele só
   escuta em `127.0.0.1`, e o celular não alcança):

   ```bash
   ./anonymcoind --rpc-bind=0.0.0.0:31206
   ```

2. Descubra o IP do PC na rede local:
   - Linux: `ip a` (procure algo como `192.168.0.10`)
   - Windows: `ipconfig` (campo "Endereço IPv4")
3. Se o firewall do PC bloquear, libere a porta **31206/TCP**
   (somente na rede local/privada).
4. No app: **Configurações → Endpoint do nó** → digite o IP do PC com a
   porta, por exemplo:

   ```
   192.168.0.10:31206
   ```

5. Salve, volte ao painel e toque em atualizar. O status deve mudar
   para **Online** mostrando a altura do daemon.

### Opção 2 — Nó remoto via Tor (recomendado para acesso de fora)

O nó fica escondido atrás de um serviço onion: sem IP público, sem
porta aberta no roteador, e o celular conecta de qualquer lugar.

1. No servidor/PC do nó, rode o daemon só localmente:

   ```bash
   ./anonymcoind --rpc-bind=127.0.0.1:31206
   ```

2. Com o Tor instalado nessa máquina, adicione ao `torrc`:

   ```
   HiddenServiceDir /var/lib/tor/anonymcoin-rpc/
   HiddenServicePort 31206 127.0.0.1:31206
   ```

   Reinicie o Tor e pegue seu endereço onion em
   `/var/lib/tor/anonymcoin-rpc/hostname`. Guarde a pasta do serviço
   onion com segurança: quem tem a chave dela pode se passar pelo seu nó.
3. No celular, instale e ligue o **Orbot** (Tor para Android).
4. No app: **Configurações → Conectividade** → modo **Tor**
   (proxy SOCKS5 padrão do Orbot: `127.0.0.1:9050`).
5. **Endpoint do nó**:

   ```
   http://seu-endereco.onion:31206
   ```

A conexão é **fail-closed**: se o Orbot cair, a carteira falha em vez
de conectar direto vazando seu IP. Endereços `.onion` nunca são
resolvidos no aparelho.

### Opção 3 — Nó remoto via I2P

1. Rode o daemon localmente (`--rpc-bind=127.0.0.1:31206`) e crie um
   túnel de servidor I2P apontando para `127.0.0.1:31206`, gerando seu
   endereço `.i2p`.
2. No celular, ligue um roteador I2P com proxy SOCKS5.
3. No app: **Conectividade → I2P** (proxy padrão `127.0.0.1:4447`) e
   endpoint `http://seu-endereco.i2p:31206`. Também fail-closed.

### Opção 4 — Nó remoto via DVPN (WireGuard)

1. Configure um par WireGuard entre o celular/servidor do nó e gere o
   arquivo de cliente no formato `wg-quick`.
2. No app: **Conectividade → DVPN**, informe o caminho do arquivo de
   configuração. O túnel WireGuard é embutido e carrega **só o tráfego
   da carteira** (não captura outros apps, não precisa de root).
3. Endpoint: o IP do nó dentro da rede WireGuard, ex.: `10.0.0.1:31206`.
4. Sem arquivo de configuração, o modo DVPN mostra "indisponível" —
   não existem servidores DVPN padrão e o app não finge proteção.

### Opção 5 — Servidor próprio com HTTPS (avançado)

Se você tem um servidor com domínio e certificado, pode colocar um
proxy reverso HTTPS (ex.: nginx/Caddy) na frente do RPC local e usar
endpoint `https://seu-servidor:31206`. Proteja esse proxy (autenticação,
firewall) — lembre que o RPC em si não tem senha. Para privacidade,
Tor/I2P/DVPN são preferíveis.

### Problemas comuns de conexão

| Sintoma | Causa provável |
|---|---|
| "Offline" / daemon inacessível | Daemon parado, endpoint errado, ou celular e PC em redes diferentes |
| Conecta no PC mas não no celular | Daemon em `127.0.0.1` — use `--rpc-bind=0.0.0.0:31206` e libere o firewall |
| Erro de mainnet/testnet | Nó e carteira em redes diferentes — rode o daemon sem `--testnet` |
| Tor não conecta | Orbot desligado ou proxy diferente de `127.0.0.1:9050` |
| Saldo zerado mesmo online | Ainda não há moedas mineradas/recebidas nessa carteira |

---

## 💰 Saldo em BRL

A moeda ainda não é listada em corretora, então **não existe cotação
oficial** e o app não inventa preço. Em **Configurações**, você pode
informar a URL de uma API de preço sua; sem ela, o painel mostra
"cotação indisponível" e o saldo real em COIN continua sendo o da
blockchain.

## 🔐 Segurança em resumo

- Chaves só no aparelho; arquivo da carteira criptografado por senha
  (`walletapi` do Anonymcoin). Seed nunca enviada a servidor nem
  registrada em log.
- **Falcon-512** (pós-quântico) obrigatório nas transações, conforme o
  protocolo Anonymcoin, junto das assinaturas RingCT nativas — sem
  substituí-las. A identidade Falcon não é derivável da seed:
  restaurar a carteira gera uma nova identidade Falcon.
- Tela da seed bloqueada para screenshot; bloqueio automático
  configurável; mostrar a seed exige a senha.
- Tor/I2P via SOCKS5 externo **fail-closed**; DVPN WireGuard embutido
  só para o tráfego da carteira.
- Um nó remoto enxerga os outputs pedidos na sincronização (limitação
  conhecida do modelo light-wallet CryptoNote). Para máxima
  privacidade, use **seu próprio nó**, de preferência via Tor/I2P/DVPN.
- Biometria/Android Keystore: ainda não implementados (próximo passo).

## 🛠️ Compilar do código-fonte

Requisitos: Go, JDK 17, Android SDK + NDK, `gomobile`.

```bash
# 1) Núcleo Go -> biblioteca Android (.aar)
gomobile bind -target=android/arm64 -o android/app/libs/mobile.aar ./mobile

# 2) APK (debug)
cd android && ./gradlew assembleDebug
```

Detalhes em [`docs/BUILD.md`](docs/BUILD.md). Testes do núcleo:

```bash
bash tests/run_tests.sh
```

Estrutura do projeto: `mobile/` (API Go ligada ao Android),
`internal/` (wallet, blockchain, connection, tor, i2p, dvpn, falcon,
mnemonic, transaction, pricing, security), `android/` (app Kotlin,
preto/grafite + dourado da logo, PT-BR padrão + EN), `docs/` (guias de
nó, Tor/I2P/DVPN, segurança e limites), `localization/`, `tests/`.
O subconjunto do Anonymcoin reutilizado (`walletapi/`, `crypto/`, etc.)
inclui o patch de transporte SOCKS5 em `patches/`.

## 📄 Licença

Base Anonymcoin/DERO sob **DERO Research License v1.1.2** (`LICENSE`):
pesquisa/uso pessoal, uso comercial restrito — atenção antes de
distribuir em loja. Dependências em `vendor/` mantêm suas licenças.
Créditos originais preservados. **Iury Lee 2026**.

---

# Anonym Wallet (English)

**Your Keys. Your Privacy. Your Anonymcoin.** — Credit: **Iury Lee 2026**.

Lightweight Android wallet in **Go + Kotlin** for the **Anonymcoin
(COIN)** BlockDAG: 25-word seed create/import (Electrum-style
24 + checksum, **not BIP39**), COIN balance + optional BRL estimate,
send/receive with QR, history, and Direct/Tor/I2P/DVPN connectivity,
fail-closed. No mining, no full node, no stored blockchain.

> ℹ️ **Pre-launch, not yet audited.** Coins live on the blockchain,
> not inside the app: Anonym Wallet is the key to spend them (a
> decentralized bank — you are your own bank). If the app breaks, the
> same 25-word seed opens the wallet in the command-line wallet
> (`anonymcoin-wallet-cli`) and the coins are still there. Just
> **keep your seed safe** — without it, nobody can recover access —
> and test with small amounts first.
> There is **no public remote node** yet: connect the wallet to
> **your own node**, local or remote, as described below.

## Download & install

1. Download **`anonym-wallet.apk`** (Releases tab of this repository).
2. Allow installing unknown apps when Android asks.
   Requires **Android 7.0+**, **arm64**.
3. **Create wallet** (new 25-word seed — write it on paper, never share
   it) or **Import wallet** (existing 25-word seed), then set a strong
   password. Keys never leave the phone; the seed is never sent to any
   server.

## Connect to your node

Set the endpoint in the app under **Settings → Node endpoint**.
Daemon RPC port: **31206** (mainnet). The daemon RPC has **no
password** — never expose port 31206 directly to the internet.

- **Local node (same Wi-Fi):** run the daemon on your PC with
  `./anonymcoind --rpc-bind=0.0.0.0:31206` (default bind is
  `127.0.0.1`, unreachable from the phone), allow TCP 31206 in the PC
  firewall (local network only), find the PC's LAN IP (`ip a` /
  `ipconfig`), and enter e.g. `192.168.0.10:31206` in the app.
- **Remote via Tor (recommended):** run the daemon on
  `127.0.0.1:31206`, publish it as a Tor onion service
  (`HiddenServicePort 31206 127.0.0.1:31206`), run **Orbot** on the
  phone, select **Connectivity → Tor** (SOCKS5 `127.0.0.1:9050`) and
  enter `http://your-address.onion:31206`. Fail-closed: if Tor drops,
  the wallet fails instead of connecting directly.
- **Remote via I2P:** I2P server tunnel to `127.0.0.1:31206`, I2P router
  on the phone, **Connectivity → I2P** (SOCKS5 `127.0.0.1:4447`),
  endpoint `http://your-address.i2p:31206`. Fail-closed.
- **Remote via DVPN:** embedded WireGuard tunnel carrying only wallet
  traffic; supply your own `wg-quick` client config in
  **Connectivity → DVPN** and use the node's WireGuard IP, e.g.
  `10.0.0.1:31206`. No default DVPN servers exist.
- **Own server with HTTPS:** reverse-proxy the local RPC behind HTTPS
  and protect it (auth/firewall); endpoint `https://your-server:31206`.
  Tor/I2P/DVPN are preferable for privacy.

Troubleshooting: "Offline" usually means daemon stopped, wrong
endpoint, or phone/PC on different networks; mainnet/testnet errors
mean the daemon was started with `--testnet`; a zero balance while
online means no coins were mined/received to that wallet yet.

## BRL price, security, build, license

- BRL estimate only via a price-API URL you configure; the coin is not
  listed and the app never invents a rate.
- Encrypted wallet file, seed never logged or transmitted, screenshot
  blocked on seed screens, auto-lock, **Falcon-512** mandatory in
  transactions alongside native RingCT signatures (Falcon identity is
  not derivable from the seed). Biometrics/Keystore not yet implemented.
  A remote node sees the outputs requested during sync (known
  CryptoNote light-wallet limitation) — prefer your own node via
  Tor/I2P/DVPN.
- Build: `gomobile bind -target=android/arm64 -o android/app/libs/mobile.aar ./mobile`
  then `cd android && ./gradlew assembleDebug` (see `docs/BUILD.md`);
  core tests: `bash tests/run_tests.sh`.
- License: Anonymcoin/DERO base under **DERO Research License v1.1.2**
  (`LICENSE`) — research/personal use, commercial use restricted.
  Original credits preserved. **Iury Lee 2026**.
