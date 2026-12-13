<!-- gully-header:start (generated: gully-labs/.github brand/readme, do not edit by hand) -->
<a href="https://gullystudio.xyz">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/gully-game-sdk-dark-narrow.svg">
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/gully-game-sdk-light-narrow.svg">
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/gully-game-sdk-dark.svg">
    <img alt="Gully Studio: gully-game-sdk. A Unity SDK for Gully games. Gully ID sign-in, Gully Chain reads, Gully Pay x402 pay-per-call and Gully Arcade scores. Work in progress, on testnet." src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/banners/gully-game-sdk-light.svg" width="100%">
  </picture>
</a>

<p align="center">
  <a href="https://gullystudio.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/site-dark.svg"><img alt="Website: gullystudio.xyz" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/site-light.svg" height="40"></picture></a>
  <a href="https://docs.gullystudio.xyz"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/docs-dark.svg"><img alt="Gully Studio docs" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/docs-light.svg" height="40"></picture></a>
  <a href="https://github.com/gully-labs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/github-dark.svg"><img alt="Gully Labs on GitHub" src="https://raw.githubusercontent.com/gully-labs/.github/main/brand/readme/buttons/studio/github-light.svg" height="40"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/gully-labs/gully-game-sdk/blob/HEAD/LICENSE"><img alt="Licence" src="https://img.shields.io/github/license/gully-labs/gully-game-sdk?color=1E8BFF"></a>
  <a href="https://github.com/gully-labs/gully-game-sdk/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/gully-labs/gully-game-sdk/actions/workflows/ci.yml/badge.svg"></a>
</p>

**What it is:** A Unity 6 LTS client for the services Gully Studio games use. Work in progress (v0.1.0): Gully Chain and Arcade on testnet. MIT.  
**Install:** `https://github.com/gully-labs/gully-game-sdk.git#v0.1.0` (Package Manager > Add package from git URL)  
**First call:** `Samples > Arcade Quickstart`: import it from the package's Samples tab

---
<!-- gully-header:end -->

<p align="center"><a href="https://gullystudio.xyz"><img src="Documentation~/brand/x-banner-1500x500.png" width="750" height="250" alt="GullyStudio"></a></p>

# Gully Game SDK

Unity (6 LTS) client for the services every [Gully Studio](https://gullystudio.xyz) game uses, open to any Unity
developer building on [Gully Chain](https://gullychain.xyz). MIT.

| Area | Class | What it does |
|---|---|---|
| **Gully ID** | `GullyIdClient`, `LoopbackRedirectListener`, `DeepLinkRedirect`, `IdToken` | Sign in with Gully: OIDC authorization code + PKCE against `https://id.gullychain.xyz` (public client), refresh, `/v1/me`, id_token claims incl. `gully_account` |
| **Gully Chain** | `JsonRpcClient`, `Abi`, `Keccak256`, `Erc20`, `GullyChain` | JSON-RPC reads (chain 485590 testnet via `https://testnet-rpc.gullychain.xyz` or your Gully RPC key), ABI encode/decode, selectors, EIP-55, ERC-20 |
| **Gully Pay** | `X402Client` | x402 pay-per-call: parse a 402, pay the Gully Chain option, retry with `X-PAYMENT` |
| **Gully Arcade** | `GullyArcadeClient`, `ArcadeAbi` | run tickets + score attestation (`testnet-arcade.gullychain.xyz`), `submitScore` calldata, season and leaderboard reads from `GullyArcade` |
| **Wallet seam** | `ITransactionSender` | the one interface you implement with the player's account; the SDK holds no keys |

## Status: work in progress (v0.1.0, 2026-10-25)

**Working against live services:** Gully Chain reads (RPC, ABI, ERC-20), Arcade reads (season, leaderboard, best
score), Arcade run tickets and attestation (season 1 of Frog Hop is live on testnet), `submitScore` calldata, OIDC
URL/PKCE/token exchange/claims, x402 requirement parsing and payment-transaction building.

**Stubbed / on you:** sending transactions (`ITransactionSender`: wire it to the player's Gully ID passkey smart
account via session keys, or to a wallet), id_token **signature verification** (do it on your server with the JWKS),
Gully Pay verification (`POST /x402/pay` is called by your resource server with its API key, never by the game), and
a Gully ID public OIDC client (register it on the Gully ID box, see `gully-id/docs/integration.md`).

## Install

Unity 6 LTS (6000.0+). Package Manager > **Add package from git URL**:

```
https://github.com/gully-labs/gully-game-sdk.git#v0.1.0
```

or in `Packages/manifest.json`:

```json
"xyz.gullylabs.gamesdk": "https://github.com/gully-labs/gully-game-sdk.git#v0.1.0"
```

The samples (Arcade Quickstart, Sign in with Gully, Pay per call) import from the package's Samples tab.

## Quick start

```csharp
using GullyLabs.GameSdk;

// Chain reads: public testnet RPC by default; production games use their Gully RPC key.
var rpc = new JsonRpcClient(GullyChain.GullyRpcUrl("<your-gully-rpc-project>")); // or new JsonRpcClient()
long block = await rpc.BlockNumberAsync();
var weth = await Erc20.BalanceOfAsync(rpc, GullyChain.Network.RequireWeth(), player);

// Arcade: start a run, play from the seed, attest, submit.
var arcade = new GullyArcadeClient(rpc: rpc);
var run = await arcade.StartRunAsync(gameId: 1);
var attestation = await arcade.AttestAsync(run.ticket, new ArcadeRunLog { seed = run.seed, taps = taps }, player, score);
string txHash = await arcade.SubmitScoreAsync(attestation, mySender);     // mySender : ITransactionSender
var board = await arcade.LeaderboardAsync(attestation.seasonId);

// Sign in with Gully (desktop/editor; mobile uses DeepLinkRedirect with a custom scheme).
using var listener = new LoopbackRedirectListener(53682);
var id = new GullyIdClient(new GullyIdConfig { ClientId = "my-game", RedirectUri = listener.RedirectUri });
var auth = id.BeginAuthorization();
Application.OpenURL(auth.Url);
var code = GullyIdClient.ParseCallback(await listener.WaitForCallbackAsync(), auth.State);
var session = await id.ExchangeCodeAsync(code, auth);      // session.Claims.sub, .email, .gully_account.address

// Pay per call through Gully Pay.
var paid = await new X402Client().GetAsync("https://your-backend/paid/level-7", mySender);
```

## How the pieces fit

```
Unity game ──GullyIdClient──▶ id.gullychain.xyz (Hydra OIDC)        sub, email, gully_account
          ──JsonRpcClient──▶ testnet-rpc.gullychain.xyz / rpc.gullyrpc.xyz/<key>/evm/485590
          ──GullyArcadeClient──▶ testnet-arcade.gullychain.xyz (/v1/run, /v1/attest) + GullyArcade contract
          ──X402Client──▶ your resource server ──(API key)──▶ gullypay.xyz/api/x402/pay
          ──ITransactionSender──▶ player's account (passkey smart account, sponsored gas)
```

Gully Chain Testnet: chain id `485590`, explorer `https://testnet.gullyscan.xyz`, GullyArcade v1.0 at
`0xe573789b235314661DEdDA08a18Ca261c069c872`.

## Networks

Every chain value the SDK uses (chain id, RPC, explorer, WETH, x402 network, arcade contract and attestation URL)
comes from one `GullyNetwork`. **Gully Chain Testnet is the default.** Pick another once at start-up, before
creating clients:

```csharp
// Gully Chain mainnet (48559, parent Arbitrum One): only the id and name are built in. Pass the launch values.
GullyChain.Use(GullyNetwork.Mainnet.With(
    rpc: "<mainnet RPC or GullyChain.GullyRpcUrl(key, 48559)>",
    explorer: "<mainnet explorer>",
    arcadeAddress: "<GullyArcade on mainnet>",
    arcadeAttestUrl: "<mainnet attestation server>",
    x402Network: "<Gully Pay's mainnet network id>"));
```

A value the selected network does not have is never replaced by a testnet one: the call that needs it throws
`GullyNetworkNotConfiguredException`. `GullyChain.Testnet*` constants stay for existing code.
Tests of the network config run without Unity: `dotnet test "Tools~/dotnet-tests"`.

## Brand defaults

`GullyStudioTheme` carries the GullyStudio brand tokens (navy `#06121F`, Studio blue `#1E8BFF`, cyan `#19D3FF`,
green `#2EE68A`, silver `#E8EEF5`, muted `#8FA6C2`, the cyan-to-blue Studio gradient, Montserrat) and
`GullyStudioTheme.ApplyTo(Camera.main)` sets the sample scenes' clear colour. Brand files in `Documentation~/brand/`
are byte-exact kit copies; the full kit is served at https://gullystudio.xyz/brand/.

## Design notes

- `JsonUtility` only (no JSON dependency); request bodies are built by hand, responses map to `[Serializable]` DTOs.
- Pure helpers (`Hex`, `Keccak256`, `Abi`, `ArcadeAbi`, `Pkce`, `Base64Url`) have no `UnityEngine` reference and are
  unit-tested with known vectors (Keccak test vectors, RFC 7636 B, GullyArcade selectors).
- Nothing in this package is from the Unity Asset Store; Gully Studio game repos are private for that reason, this
  one is public.
- No secrets: no API keys, no signer keys, no licence files. CI lints for them.

## Development

```
node Tools~/gen-meta.mjs       # .meta for new files (UPM git packages must ship them)
node Tools~/check-package.mjs  # lint: package.json, asmdefs, metas, secrets
```

Run the EditMode tests from a Unity 6 project that references this package. `.github/workflows/ci.yml` runs the lint
on every push and the Unity tests when the repository variable `UNITY_CI=true` and the licence secrets exist.

## Licence

MIT, see `LICENSE.md`. (c) 2026 Gully Labs.


<!-- gully-footer:start -->
---

<p align="center">
  <a href="https://gullylabs.xyz">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/assets/gully-labs-powered-by-dark.svg">
      <img alt="Powered by Gully Labs" src=".github/assets/gully-labs-powered-by-light.svg" width="256" height="88">
    </picture>
  </a>
</p>
<!-- gully-footer:end -->
