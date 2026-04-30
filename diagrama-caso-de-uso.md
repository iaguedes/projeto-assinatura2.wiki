```mermaid
flowchart TD

A[Início] --> B[Informar celular]
B --> C[Validar código]

C -->|Válido| D[Selecionar plano]
C -->|Inválido| Z[Erro validação]

D --> E[Escolher produtos]
E --> F[Informar endereço]
F --> G[Inserir pagamento]

G --> H{Pagamento aprovado?}

H -->|Sim| I[Confirmar assinatura]
H -->|Não| J[Erro pagamento]

I --> K[Fim]
J --> K
Z --> K

````

# Caso de Uso: Assinar Serviço de Feira

## Atores
- Assinante
- Operadora de Cartão

## Fluxo Principal
(Resumo do PDF)

## Diagramas relacionados
- Diagrama de Sequência
- Diagrama de Classes