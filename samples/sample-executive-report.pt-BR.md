# Relatório Executivo — Exemplo (Lab)

## Contexto e Escopo (Laboratório)
- Ambiente: aplicação vulnerável de laboratório (educacional)
- Objetivo: avaliar riscos comuns de AppSec
- Sem exploração em alvos reais

## Top 3 Riscos (exemplo)
1) Gestão fraca de sessão (Média) — reforçar cookies/expiração/MFA
2) Falhas de validação de entrada (Alta) — validação/encode/queries seguras
3) Headers de segurança ausentes (Baixa/Média) — CSP/HSTS/etc.

## Plano 30/60/90 dias (exemplo)
- 30: corrigir headers e hardening básico
- 60: revisar autenticação/sessões
- 90: pipeline de segurança (SAST/deps) + playbooks de resposta
