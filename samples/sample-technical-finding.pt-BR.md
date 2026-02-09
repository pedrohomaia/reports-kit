# Achado Técnico — Exemplo (Lab): Cabeçalhos de Segurança Ausentes

## Sumário
- Severidade: Baixa/Média (dependendo do contexto)
- Categoria: Hardening / Security Headers
- Status: Aberto

## Evidências (sanitizadas)
- Resposta HTTP sem CSP/HSTS/Frame-Options (print/log em anexo)

## Impacto
- Aumenta superfície para ataques no navegador (ex.: clickjacking, downgrade de HTTPS)

## Recomendação
- Adicionar HSTS, CSP adequada, X-Content-Type-Options, Referrer-Policy
- Validar compatibilidade e ajustar política

## Validação pós-correção
- Re-testar resposta HTTP e verificar headers presentes
