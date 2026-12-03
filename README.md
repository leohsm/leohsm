# Olá, eu sou o Leonardo 👋

Estudante de Ciência da Computação na **UTFPR (Medianeira)** e desenvolvedor de sistemas, automações e infraestrutura. Hoje sou o principal desenvolvedor da plataforma antifraude usada pela equipe de segurança de uma operação de poker online (Union Prime, ClubGG).

Gosto de construir sistemas de ponta a ponta, da coleta de dados até o deploy, e de mantê-los funcionando: investigar falhas em logs e no banco, escrever testes e documentar tudo.

📍 Medianeira, PR · 📫 leonardo.siriaco@gmail.com

## O que venho construindo

Uma plataforma de 8 sistemas em produção, com cerca de 1.770 commits. O código é privado, mas este é o resumo:

| Sistema | O que faz | Stack |
| --- | --- | --- |
| **Coleta automatizada** | Robô que coleta mesas, mãos, jogadores, logins e dispositivos do painel do ClubGG. Já coletou 573 mil mãos (cerca de 5.800 por dia), com 97% das tentativas de coleta sem erro. | Python, Playwright, FastAPI, PostgreSQL |
| **Relatórios e investigação** | Relatórios diários de segurança, rede de contas ligadas por IP e dispositivo e busca global de jogadores. | Python, FastAPI, JavaScript |
| **Análise de mãos** | Painel de análise de mãos de PLO5 com replayer, estatísticas personalizadas e HUD. | React, TypeScript, Express, FastAPI |
| **Modelo de dados comum** | Liga jogador, conta, dispositivo, IP, clube, mesa e mão num só modelo, com dossiê e índice de evidências. Já são 3.274 evidências, entre elas 907 alertas de acesso suspeito. | Python, FastAPI, PostgreSQL |
| **Mural de casos** | Quadro de investigação colaborativo em tempo real, com evidências imutáveis (SHA-256) e auditoria encadeada por hash. | React, TypeScript, WebSocket, FastAPI |
| **Alertas por WhatsApp** | Resumos diários automáticos e gateway de mensagens, com fila persistente, idempotência e retentativas. | Python, FastAPI, Evolution API |
| **Plataforma central** | Login único com 2FA, criação automatizada de ambiente isolado por cliente, monitor de saúde e logs centralizados. | FastAPI, React, Zitadel, Docker, Tailscale |

Em números: 22 aplicações em Docker, cerca de 4.000 testes automatizados e um PostgreSQL de cerca de 17 GB.

## Tecnologias

**Linguagens:** Python · TypeScript · JavaScript · SQL
**Backend:** FastAPI · SQLAlchemy · Alembic · Express · WebSocket
**Frontend:** React · Vite · Tailwind CSS
**Dados:** PostgreSQL · Supabase · Playwright
**Infra e CI:** Linux · Docker · Coolify · Caddy · Tailscale · GitHub Actions
**Testes:** pytest · Vitest · Playwright

## Agora

- 🎓 6º período de Ciência da Computação
- 🔎 Buscando estágio em Desenvolvimento de Software, com foco em backend, automação, infraestrutura e segurança
