# prod-phonetics

Biblioteca fonética para narração em português com ElevenLabs v4, para a voz falar siglas e termos técnicos como se fala.

Criada por Flávio Fontes / Legacy IT.

## O que é

Uma skill com um dicionário fonético / de pronúncia. A ideia é simples: escrever como se fala, para a IA falar certinho.

Exemplo: DNS vira D-N-S, MX vira M-X, .com.br vira ponto com ponto bê érre, Legacy IT vira Légaci Ai-Tí.

## Arquivos

- `SKILL.md` — como revisar um roteiro, escrever a forma falada e manter a biblioteca
- `skill.yaml` — nome, título e descrição da skill
- `references/biblioteca-fonetica.md` — a biblioteca, com os termos já cobertos e as adições do Google Workspace
- `fonetica-google-workspace.md` — as 21 adições propostas para o vídeo Google Workspace

## Regra principal

O ElevenLabs eleven_v4 já pronuncia bem termos consagrados em inglês. Usar fonética só onde o modelo erraria. Nunca trocar o texto da tela pela grafia fonética.

## Vozes

- Flávio: ElevenLabs eleven_v4, stability 0.62, similarity_boost 0.92, seed 100, nunca v2
- Robô: voice_id TX3LPaxmHKxFdv7VOQHJ, eleven_v4, stability 0.72, seed 42
