```mermaid
flowchart TD

A[Início] --> B[Informar celular]
B --> C[Validar código SMS]
C --> D[Selecionar plano]
D --> E[Escolher frutas]
E --> F[Escolher legumes]
F --> G[Escolher verduras]
G --> H[Revisar cesta]
H --> I[Informar endereço]
I --> J[Realizar pagamento]
J --> K{Pagamento aprovado?}

K -- Sim --> L[Gerar protocolo]
L --> M[Fim]

K -- Não --> J
```
