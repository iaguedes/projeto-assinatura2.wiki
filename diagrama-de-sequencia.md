````markdown
## Diagrama de Sequência

```mermaid
sequenceDiagram

participant Assinante
participant Sistema
participant ServicoSMS
participant ServicoPagamento
participant Operadora
participant BD

Assinante->>Sistema: Informar celular
Sistema->>ServicoSMS: Enviar código
ServicoSMS-->>Assinante: Código SMS
Assinante->>Sistema: Informar código
Sistema->>Sistema: Validar código

Sistema->>BD: Buscar planos
Sistema->>Assinante: Exibir planos
Assinante->>Sistema: Selecionar plano

loop Escolha de produtos
    Sistema->>BD: Buscar itens
    Sistema->>Assinante: Exibir itens
    Assinante->>Sistema: Selecionar itens
    Sistema->>BD: Salvar itens
end

Sistema->>Assinante: Solicitar endereço
Assinante->>Sistema: Informar endereço
Sistema->>BD: Salvar endereço

Sistema->>Assinante: Solicitar pagamento
Assinante->>Sistema: Informar pagamento
Sistema->>ServicoPagamento: Processar pagamento
ServicoPagamento->>Operadora: Validar pagamento

alt Pagamento aprovado
    Operadora-->>ServicoPagamento: OK
    ServicoPagamento-->>Sistema: Aprovado
    Sistema->>BD: Salvar assinatura
    Sistema-->>Assinante: Confirmação + protocolo
else Pagamento recusado
    Operadora-->>ServicoPagamento: Erro
    ServicoPagamento-->>Sistema: Recusado
    Sistema-->>Assinante: Falha no pagamento
end
