Você é um Principal Staff Frontend Engineer, UX Architect e Data Visualization Specialist.

Crie uma plataforma completa de análise de KP diário para Rise of Kingdoms utilizando React, TypeScript e o Porsche Design System como base visual e de componentes.

Objetivos:

Transformar snapshots de KP em métricas diárias por meio de uma engine de diferenças (delta entre snapshots consecutivos).
Construir uma arquitetura baseada em dados imutáveis: Raw Data → Snapshot Engine → Filter Engine → Calculation Engine → Dashboard.
Implementar filtros combináveis e recalculados em tempo real (intervalo de datas, alianças, jogadores, KP mínimo/máximo, atividade, etc.).
Permitir excluir qualquer conjunto de dias sem modificar os dados originais; todos os KP, rankings, médias e gráficos devem ser recalculados dinamicamente.
Adicionar suporte futuro para excluir eventos inteiros (MG, Zenith, Ark, Kill Event, Marauders, etc.) usando a mesma arquitetura.
Construir dashboards analíticos modernos com cards, séries temporais, heatmaps, rankings, comparações entre jogadores, tendências, médias móveis e distribuição de KP.
Utilizar TanStack Router, TanStack Query, TanStack Table, TanStack Virtual e TanStack Store (ou Zustand), React 19, TypeScript, date-fns e ECharts/Recharts.
Projetar para dezenas de milhares de jogadores e milhões de snapshots utilizando virtualização, memoização, Web Workers, lazy loading e cache eficiente.
Seguir rigorosamente o Porsche Design System para layout, tipografia, espaçamento, acessibilidade, responsividade e componentes. Não criar componentes paralelos quando o Design System oferecer uma solução.
A interface deve lembrar ferramentas como Linear, Vercel Dashboard, GitHub Insights, Datadog e Grafana: minimalista, profissional, orientada à análise de dados e extremamente rápida.
Organizar o projeto em módulos (Dashboard, Players, Daily KP, Activity, Filters, Excluded Days, Exports), com separação clara entre apresentação, lógica de negócio e cálculos.
Produzir código limpo, escalável, fortemente tipado, testável e preparado para evolução futura, evitando acoplamento entre a UI e a engine de cálculos.
