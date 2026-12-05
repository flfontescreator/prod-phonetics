# Biblioteca fonética Legacy IT

Fonte: studio/audio/fonetica_legacyit.json na VPS, mais as adições propostas para o vídeo Google Workspace em 2026-12-04.

Regra V3: o ElevenLabs eleven_v4 já pronuncia bem termos consagrados em inglês. Usar fonética só onde o modelo erraria.

## Já cobertos

- DNS -> D-N-S
- MX -> M-X
- TXT -> T-X-T
- SPF -> S-P-F
- DKIM -> D-K-I-M
- DMARC -> D-MARC
- PTR -> P-T-R
- SMTP -> S-M-T-P
- Google Workspace -> natural, sem grafia
- Microsoft 365 -> Microsoft três meia cinco
- TI -> tê í
- Legacy IT -> Légaci Ai-Tí
- .com.br -> ponto com ponto bê érre

## Adições propostas para Google Workspace

- ASPMX -> Á S P M X
- ASPMX.L.GOOGLE.COM -> Á S P M X ponto L ponto Google ponto com
- ALT1 -> Á L T um
- ALT2 -> Á L T dois
- ALT3 -> Á L T três
- ALT4 -> Á L T quatro
- Registro.br -> Registro ponto bê érre
- suaempresa.com.br -> sua empresa ponto com ponto bê érre
- voce@suaempresa.com.br -> você arroba sua empresa ponto com ponto bê érre
- _dmarc -> ândernlain D-MARC
- DMARC1 -> D-MARC um
- google._domainkey -> Google ponto ândernlain dômein kíi (testar de ouvido, grafia mais arriscada)
- v=spf1 -> vê igual S-P-F um (descrição, não narrar)
- include:_spf.google.com -> inclúde dois pontos ândernlain S-P-F ponto Google ponto com (descrição)
- ~all -> til ául (descrição)
- quarantine -> quarãntin (descrição)
- p=none -> pê igual nãn (descrição)
- Admin Console -> Édmin Cónsol (descrição)
- spam -> spém (candidato a testar, se o v4 disser spã)

## Vozes

- Flávio: ElevenLabs eleven_v4, stability 0.62, similarity_boost 0.92, seed 100, nunca v2
- Robô: voice_id TX3LPaxmHKxFdv7VOQHJ, eleven_v4, stability 0.72, seed 42

## Como testar

Gerar só a Cena 1 e ouvir: confirmar Á S P M X, Á L T um/dois/três/quatro, D-MARC e spém antes de gerar as outras cenas. Chunks de até 14 segundos.
