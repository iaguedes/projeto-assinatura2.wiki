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

````


### Descrição

O diagrama de sequência representa o fluxo do processo de assinatura do serviço de feira.

O processo inicia com a validação do celular do assinante via SMS.  
Após validação, o sistema apresenta os planos disponíveis.

O assinante seleciona um plano e escolhe os produtos (frutas, legumes e verduras), que são armazenados na cesta.

Em seguida, o usuário informa o endereço e os dados de pagamento.

O sistema valida o pagamento junto à operadora e, caso aprovado, confirma a assinatura e gera um protocolo.