# Vértice Bot — Robô de Trading Cauteloso & Multi-Frentes

Aplicativo web profissional, clean e didático de automação cautelosa para trading em **3 frentes simultâneas**, operando inicialmente em **Modo Simulação (Paper Trading — 0% risco)** e estruturado com interface desacoplada (`BrokerAdapter`) pronto para evoluir para conta real.

## Link Web
- **Acesse Online (GitHub Pages):** https://marcelofeuser.github.io/vertice-bot/

## Principais Recursos
- **Motor Cauteloso em 5 Estágios:** `1. Observa` → `2. Aguarda Confluência (3/4 ou 4/4)` → `3. Valida Risco` → `4. Gerencia Stop/Alvo` → `5. Cooldown Obrigatório` (evita overtrading).
- **Controle por Sessão:** Escolha entre *Pregão B3 Manhã*, *B3 Tarde*, *Sessão Nova York* ou *Global/Cripto 24h*, com botão principal **Ativar/Desativar Robô** e **Parada de Emergência (Kill Switch)**.
- **3 Frentes Simultâneas Independentes:** Índice B3 (`WINJ26`/`PETR4`), Câmbio (`WDOJ26`/`EURUSD`) e Global/Cripto (`BTCUSD` tempo real via Binance / `NAS100`), cada uma com toggle individual, capital, risco % e R:R próprios.
- **Explicador Didático ao Vivo:** Explica em português simples cada entrada aprovada, cada sinal recusado por cautela e cada pausa de proteção.
- **Pronto para Conta Real & Prompt Master:** Arquitetura `BrokerAdapter`, checklist pré-real e Prompt Master copiável dentro do próprio app.
