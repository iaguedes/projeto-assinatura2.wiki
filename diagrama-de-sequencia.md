`## Diagrama de Sequência

![Sequência](https://kroki.io/plantuml/png/@startuml
actor Assinante
participant Sistema
participant "Servico SMS" as SMS
participant "Operadora Cartao" as Pagamento
database BD

Assinante -> Sistema: Informar celular
Sistema -> SMS: Enviar codigo
Assinante -> Sistema: Informar codigo
Sistema -> Sistema: Validar codigo

Sistema -> BD: Buscar planos
Sistema -> Assinante: Exibir planos
Assinante -> Sistema: Selecionar plano

loop Escolha de produtos
    Sistema -> BD: Buscar itens
    Sistema -> Assinante: Exibir itens
    Assinante -> Sistema: Selecionar itens
    Sistema -> BD: Salvar itens
end

Sistema -> Assinante: Solicitar endereco
Assinante -> Sistema: Informar endereco
Sistema -> BD: Salvar endereco

Sistema -> Assinante: Solicitar pagamento
Assinante -> Sistema: Informar cartao
Sistema -> Pagamento: Validar pagamento

alt Pagamento aprovado
    Pagamento -> Sistema: OK
    Sistema -> BD: Salvar assinatura
    Sistema -> Assinante: Confirmar + protocolo
else Pagamento recusado
    Pagamento -> Sistema: Erro
    Sistema -> Assinante: Informar falha
end

@enduml)`