# Fonética — Google Workspace (adições à biblioteca Legacy IT)
### Para `studio/audio/fonetica_legacyit.json` — PROPOSTA, ainda NÃO escrita na VPS
### Sim, Flávio: "fonética" é o termo certo. É um dicionário fonético / de pronúncia.

**Fonte lida na VPS (2026-12-04, só leitura):** `studio/audio/fonetica_legacyit.json`
— catálogo permanente PT-BR para ElevenLabs `eleven_v4`. Regra de ouro V3 do próprio
arquivo: o `eleven_v4` já pronuncia naturalmente termos consagrados em inglês
(Google Workspace, Exchange, Outlook, Thunderbird) sem inventar grafias caricatas;
usar fonética/hífens **só onde o modelo erraria** (siglas, domínios .br/.ai, MDaemon,
OSI, cPanel, MAN/WAN). Esta proposta segue essa regra.

**Como usar:** coluna `spoken` vai na síntese de voz; o termo real fica na legenda
visual / card na tela. Nunca trocar o texto da tela pela grafia fonética.

## 1. O que o roteiro já usa — e a biblioteca JÁ cobre (nada a fazer)

| Termo (tela) | Falado (spoken) | Status |
|---|---|---|
| DNS | D-N-S | já existe |
| MX | M-X | já existe |
| TXT | T-X-T | já existe |
| SPF | S-P-F | já existe |
| DKIM | D-K-I-M | já existe |
| DMARC | D-MARC | já existe |
| PTR | P-T-R | já existe |
| Google Workspace | Google Workspace (natural) | já existe — v4 fala bem |
| Microsoft 365 | Microsoft três meia cinco | já existe |
| TI | tê í | já existe |
| Legacy IT | Légaci Ai-Tí | já existe |
| .com.br | ponto com ponto bê érre | já existe |
| SMTP | S-M-T-P | já existe |

## 2. ADIÇÕES propostas para este vídeo (não existem na biblioteca)

| Termo (tela) | Falado proposto | Onde aparece | Obs. |
|---|---|---|---|
| ASPMX | Á S P M X | Cena 2, MX prioridade 1 | O roteiro já soletra assim — só falta registrar |
| ASPMX.L.GOOGLE.COM | Á S P M X ponto L ponto Google ponto com | Cena 2 | Forma completa do MX 1 |
| ALT1 | Á L T um | Cena 2, MX prioridade 5 | |
| ALT2 | Á L T dois | Cena 2, MX prioridade 5 | |
| ALT3 | Á L T três | Cena 2, MX prioridade 10 | |
| ALT4 | Á L T quatro | Cena 2, MX prioridade 10 | |
| ALT1.ASPMX.L.GOOGLE.COM | Á L T um ponto Á S P M X ponto L ponto Google ponto com | Cena 2 (checklist) | Padrão igual para ALT2/3/4, trocando só o número |
| Registro.br | Registro ponto bê érre | Cena 2 | O roteiro já fala assim |
| suaempresa.com.br | sua empresa ponto com ponto bê érre | Cenas 2 e 4 | |
| voce@suaempresa.com.br | você arroba sua empresa ponto com ponto bê érre | Cena 4 | |
| _dmarc | ândernlain D-MARC | Checklist (descrição) | Só se for narrado um dia |
| DMARC1 | D-MARC um | Checklist (descrição) | Só se for narrado |
| google._domainkey | Google ponto ândernlain dômein kíi | Checklist (descrição) | ⚠️ TESTAR de ouvido antes de aprovar — é a grafia mais arriscada da lista |
| v=spf1 | vê igual S-P-F um | Checklist (descrição) | Não narrar; só descrição do post |
| include:_spf.google.com | inclúde dois pontos ândernlain S-P-F ponto Google ponto com | Checklist (descrição) | Não narrar |
| ~all | til ául | Checklist (descrição) | Não narrar |
| quarantine | quarãntin | Checklist (descrição) | Não narrar; se narrar um dia, usar esta forma |
| p=none | pê igual nãn | Checklist (descrição) | Não narrar |
| Admin Console | Édmin Cónsol | Checklist (descrição) | Não narrar neste vídeo |
| spam | spém | Cenas 3 e 4 | Candidato a testar: se o v4 disser "spã" no contexto em PT, trocar por "spém" |

## 3. Correção pequena no roteiro

- **Fechamento (Cena 5), Flávio:** o roteiro diz "segue a Legacy I T".
  Trocar o `spoken` para **"segue a Légaci Ai-Tí"** — é a forma da biblioteca
  e é como saiu no episódio DNS Reverso (a transcrição ouviu "légacyAiti").
  O texto na tela continua "Legacy IT".

## 4. O que NÃO precisa de fonética (regra V3)

- Google, Workspace, Microsoft, e-mail, hospedagem, propagação, carimbo digital,
  verificação, prioridade — português normal ou inglês consagrado; o v4 acerta.
- Não inventar grafia para "Google" ("gúgol") nem para "Workspace" — piora.

## 5. Para a Agy (quando for escrever na VPS)

- Acrescentar as linhas da §2 ao objeto `terms` de
  `studio/audio/fonetica_legacyit.json`, sem apagar nada do que já existe.
- Depois de acrescentar, gerar só a Cena 1 e ouvir: confirmar "Á S P M X",
  "Á L T um/dois/três/quatro", "D-MARC" e "spém" antes de gerar as outras cenas.
- Se algum termo sair estranho, regerar só aquele trecho (chunk ≤14 s,
  ver `narracao-google-workspace.md`).
