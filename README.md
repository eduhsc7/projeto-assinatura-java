# Projeto Assinatura Semanal

Projeto desenvolvido em Java com base em um Diagrama de Sequência UML.

O objetivo é demonstrar a correspondência entre o modelo dinâmico do sistema e a implementação prática em Java, contemplando:

- Objetos de fronteira / boundary
- Controller
- Entidades de domínio
- Serviços
- Persistência em arquivo CSV
- Organização para entrega no GitHub e Wiki

## Fluxo principal implementado

1. Assinante informa número de celular.
2. Sistema solicita envio de SMS.
3. Serviço de SMS gera e exibe um código simulado.
4. Assinante informa o código SMS.
5. Sistema valida o código.
6. Se o código for válido, o sistema lista os planos.
7. Assinante seleciona um plano.
8. Sistema lista os produtos disponíveis.
9. Assinante seleciona os produtos.
10. Sistema adiciona os produtos à cesta semanal.
11. Assinante informa endereço de entrega.
12. Sistema salva o endereço.
13. Assinante informa dados de pagamento.
14. Sistema processa o pagamento.
15. Se aprovado, o sistema confirma a assinatura, gera protocolo e salva no CSV.
16. Se reprovado, o sistema exibe erro de pagamento.

## Estrutura do projeto

```text
ProjetoAssinatura/
├── dados/
│   └── assinaturas.csv
├── diagramas/
│   └── diagrama-sequencia.png
├── src/
│   ├── Main.java
│   ├── boundary/
│   ├── controller/
│   ├── entity/
│   ├── repository/
│   └── service/
└── wiki/
    └── texto-para-wiki.md
```

## Como executar no VS Code

1. Abra o VS Code.
2. Vá em `File > Open Folder`.
3. Selecione a pasta `ProjetoAssinatura`.
4. Abra o arquivo `src/Main.java`.
5. Clique em `Run` ou `Run Java`.

## Código SMS

O SMS é simulado no terminal. O sistema mostra uma mensagem assim:

```text
[SIMULAÇÃO SMS] Código enviado para 11999999999: 1234
```

Digite esse código quando o sistema solicitar.

## Pagamento

A aprovação do pagamento é simulada.

Regra usada:

- Cartão com pelo menos 8 dígitos.
- CVV com 3 dígitos.

Se atender a esses critérios, o pagamento é aprovado.

## Persistência

As assinaturas aprovadas são salvas em:

```text
dados/assinaturas.csv
```

Campos salvos:

```text
protocolo;numeroCelular;plano;produtos;endereco;statusPagamento
```
