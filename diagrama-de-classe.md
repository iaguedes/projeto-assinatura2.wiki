### ## Diagrama de Classes

![Classes](https://kroki.io/plantuml/png/@startuml

class Assinante {
  id
  nome
  celular
}

class Endereco {
  rua
  cidade
  cep
}

class Plano {
  id
  nome
  valor
}

class Assinatura {
  id
  status
  data
  protocolo
}

class Cesta {
  id
}

class Item {
  id
  nome
  tipo
  quantidade
}

class Pagamento {
  id
  valor
  status
}

Assinante "1" -- "1" Assinatura
Assinante "1" -- "1" Endereco
Assinatura "1" -- "1" Plano
Assinatura "1" -- "1" Cesta
Cesta "1" -- "*" Item
Assinatura "1" -- "1" Pagamento

@enduml)