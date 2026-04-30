```mermaid
classDiagram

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

Assinante "1" --> "1" Assinatura
Assinante "1" --> "1" Endereco
Assinatura "1" --> "1" Plano
Assinatura "1" --> "1" Cesta
Cesta "1" --> "*" Item
Assinatura "1" --> "1" Pagamento

````

# Diagrama de Classes

## Descrição

O diagrama de classes representa a estrutura estática do sistema de assinatura de feira, evidenciando as principais entidades, seus atributos e os relacionamentos entre elas.

A classe **Assinante** representa o usuário do sistema, contendo informações como identificação, nome e celular. Cada assinante está associado a um **Endereço**, que armazena os dados de entrega, como rua, cidade e CEP.

A classe **Assinatura** representa o vínculo do assinante com o serviço, armazenando informações como status, data e número de protocolo. Cada assinatura está associada a um único **Plano**, que define o tipo de serviço contratado e seu valor.

Além disso, a assinatura possui uma **Cesta**, que contém os produtos selecionados pelo assinante. A cesta é composta por múltiplos **Itens**, que representam frutas, legumes ou verduras, incluindo nome, tipo e quantidade.

O processo de pagamento é representado pela classe **Pagamento**, que armazena informações como valor e status da transação, estando diretamente associada à assinatura.

## Relacionamentos

- Um **Assinante** possui uma **Assinatura**.
- Um **Assinante** possui um **Endereço**.
- Uma **Assinatura** está associada a um **Plano**.
- Uma **Assinatura** possui uma **Cesta**.
- Uma **Cesta** contém vários **Itens**.
- Uma **Assinatura** possui um **Pagamento**.

## Considerações

O modelo foi construído com base no cenário principal do sistema, garantindo coerência com o diagrama de sequência e o caso de uso. As classes representam os elementos essenciais para o funcionamento do processo de assinatura, desde o cadastro do assinante até a confirmação do pagamento.