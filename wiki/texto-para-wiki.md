# Projeto Assinatura Semanal

## Objetivo

Este projeto implementa em Java o fluxo apresentado no Diagrama de Sequência UML do caso de uso de realização de assinatura semanal.

A implementação busca manter correspondência entre os objetos do diagrama e o código-fonte, seguindo a separação entre fronteira, controle, entidade, serviços e persistência.

## Relação entre UML e Java

### Ator

No diagrama, o ator é o Assinante. No sistema Java, o assinante interage com o programa pelo terminal.

### Objetos de fronteira

As telas do diagrama foram implementadas no pacote `boundary`:

- `TelaIdentificacaoAssinante`
- `TelaValidacaoSMS`
- `TelaSelecaoPlano`
- `TelaSelecaoProdutos`
- `TelaEnderecoEntrega`
- `TelaPagamento`
- `TelaConfirmacaoAssinatura`

Essas classes são responsáveis pela entrada e saída de dados.

### Controller

O objeto `AssinaturaController`, presente no diagrama, foi implementado no pacote `controller`.

Ele coordena o fluxo principal do sistema, recebendo as chamadas das telas e acionando os serviços necessários.

### Serviços

Os serviços do diagrama foram implementados no pacote `service`:

- `ServicoSMS`
- `ServicoPlanoAssinatura`
- `ServicoCatalogoProdutos`
- `CestaSemanal`
- `ServicoPagamento`
- `GeradorProtocolo`

Cada serviço possui uma responsabilidade específica.

### Entidades

As entidades do domínio foram implementadas no pacote `entity`:

- `Assinante`
- `Plano`
- `Produto`
- `Endereco`
- `DadosPagamento`
- `Assinatura`

Essas classes armazenam os dados principais do sistema.

### Persistência

A persistência foi implementada com arquivo CSV no pacote `repository`, por meio da classe `AssinaturaRepository`.

Quando uma assinatura é confirmada, os dados são salvos no arquivo:

```text
dados/assinaturas.csv
```

## Fluxo principal do sistema

1. O assinante informa o número de celular.
2. A tela de identificação chama o controller.
3. O controller solicita ao serviço SMS o envio do código.
4. O assinante informa o código recebido.
5. O controller valida o código com o serviço SMS.
6. Se o código for válido, o sistema apresenta os planos.
7. O assinante seleciona um plano.
8. O sistema apresenta os produtos.
9. O assinante seleciona os produtos.
10. O controller adiciona os produtos à cesta semanal.
11. O assinante informa o endereço de entrega.
12. O controller salva o endereço.
13. O assinante informa os dados de pagamento.
14. O controller solicita cobrança ao serviço de pagamento.
15. Se o pagamento for aprovado, o sistema gera protocolo, salva a assinatura e exibe confirmação.
16. Se o pagamento for reprovado, o sistema exibe erro.

## Sugestão de roteiro para o vídeo

1. Apresentar o diagrama de sequência.
2. Explicar que cada tela do diagrama virou uma classe no pacote `boundary`.
3. Explicar que o `AssinaturaController` centraliza o fluxo.
4. Mostrar os serviços que aparecem no diagrama.
5. Mostrar as entidades do domínio.
6. Executar o sistema pelo `Main.java`.
7. Fazer um exemplo de assinatura aprovada.
8. Mostrar o arquivo `dados/assinaturas.csv` sendo preenchido.
9. Explicar que a persistência foi feita em CSV conforme solicitado no enunciado.
