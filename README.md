# Painel de tarefas para múltiplos grupos

Padrão de painel gerencial replicado para outra equipe, com abas de tarefas.

**Situação:** Em produção · **Área:** Painéis e analytics

![Protótipo](tela.png)

## Problema
Uma equipe precisava da mesma visão que a área de Sistemas já usava.

## Solução
- Reaproveitamento do padrão de painel existente
- Somente as abas de tarefas, abrangendo todos os grupos da equipe
- Publicado direto em produção

## Como funciona
```mermaid
flowchart LR
  B[Painel base] --> C[Cópia] --> F[Filtro de grupos da equipe] --> P[Painel publicado]
```

## Tecnologias
Platform Analytics · sc_task · Filtros de dashboard

## Neste repositório
- `prototipo.html`: protótipo navegável no navegador (baixe e abra)

> Projeto desenvolvido na Agro Amazônia. Telas recriadas para portfólio no padrão visual do ConectAA, com dados fictícios; trechos de código, quando há, foram reescritos e resumidos e não são o código de produção.
