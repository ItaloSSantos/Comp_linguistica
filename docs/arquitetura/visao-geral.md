# Arquitetura — visão geral

A arquitetura deve separar aquisição, processamento, armazenamento e análise para permitir substituir câmeras ou algoritmos sem reescrever o restante do sistema.

## Componentes conceituais

- **Corpus:** ingestão, normalização não destrutiva, indexação, busca e anotação.
- **Experimentos:** definição de estímulos, apresentação, randomização e registro de eventos.
- **Aquisição ocular:** adaptadores de câmera, timestamps, detecção e estimativa do olhar.
- **Sincronização:** alinhamento entre estímulo, quadro, evento ocular e unidade linguística.
- **Análise:** métricas, visualizações, exportação e relatórios reproduzíveis.

## Tecnologias candidatas (não definitivas)

- Backend: Python e FastAPI.
- Processamento: OpenCV, NumPy, Pandas e scikit-learn.
- Banco: PostgreSQL.
- Interface: React e TypeScript.
- Documentação: MkDocs Material.

As escolhas devem ser confirmadas por protótipos e requisitos reais, não tratadas como decisões irreversíveis.
