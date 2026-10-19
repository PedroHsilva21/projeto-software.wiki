# Diagramas de Sequência e Classes de Projeto — Assinar Plano de Refeições

**Disciplina:** Projeto de Software — Profa. Ana Claudia Rossi
**Cenário de uso:** Assinar Plano de Refeições (plataforma *Minha Refeição*)
**Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito
**Base:** [Cenário de uso (enunciado)](Projeto-de-software-‐-Serviço-de-assinaturas) · [Protótipo](Projeto-de-software-‐-Serviço-de-assinaturas) · [Diagrama de Classes de Domínio](Diagrama-de-Classes-de-Domínio)

## Sumário

1. [Estímulos do Ator × Protótipo](#1-estímulos-do-ator--protótipo)
2. [Objetos participantes](#2-objetos-participantes)
3. [Diagramas de Sequência](#3-diagramas-de-sequência)
   - [3.1 Identificação e validação por SMS (passos 1–4, FA1)](#31-identificação-e-validação-por-sms--passos-14--fa1)
   - [3.2 Plano e preferências alimentares (passos 5–9)](#32-plano-e-preferências-alimentares--passos-59)
   - [3.3 Seleção das refeições e resumo (passos 10–19, FA2)](#33-seleção-das-refeições-e-resumo--passos-1019--fa2)
   - [3.4 Endereço de entrega (passos 20–22)](#34-endereço-de-entrega--passos-2022)
   - [3.5 Pagamento e confirmação (passos 23–32, FA3)](#35-pagamento-e-confirmação--passos-2332--fa3)
4. [Classes de projeto novas](#4-classes-de-projeto-novas)
5. [Diagrama de Classes de Projeto](#5-diagrama-de-classes-de-projeto)
6. [Mapeamento mensagem → método → classe](#6-mapeamento-mensagem--método--classe)
7. [Relacionamentos e justificativas](#7-relacionamentos-e-justificativas)

---

## 1. Estímulos do Ator × Protótipo

Cada estímulo é uma ação do Assinante em uma tela do protótipo, à qual o sistema precisa responder.

| Passo(s) | Tela do protótipo | Ação no protótipo | Estímulo do Ator (mensagem) |
|---|---|---|---|
| 1 | Identificação | Digita o celular e clica **Enviar código** | `informarCelular(celular)` |
| 3 | Confirmação por SMS | Digita o código e clica **Confirmar** | `informarCodigo(codigo)` |
| FA1-5 | Confirmação por SMS | Clica **Reenviar código** | `reenviarCodigo()` |
| 6 | Planos de Assinatura | Escolhe o plano e clica **Confirmar plano** | `selecionarPlano(idPlano)` |
| 8 | Preferências Alimentares | Marca as preferências e clica **Salvar preferências** | `informarPreferencias(preferencias)` |
| 11 | Pratos Principais | Usa os botões **+ / −** de cada prato | `selecionarPrato(idItem, quantidade)` |
| 11 | Pratos Principais | Clica **Continuar** | `continuar()` |
| 14 | Acompanhamentos | Marca os acompanhamentos e clica **Continuar** | `selecionarAcompanhamentos(idsItens)` |
| 17 | Sobremesas | Marca as sobremesas e clica **Ver resumo do pedido** | `selecionarSobremesas(idsItens)` |
| 19→20 | Resumo do Pedido | Clica **Informar endereço** | `confirmarResumo()` |
| 21 | Endereço de Entrega | Informa CEP, rua, número e confirma | `informarEndereco(cep, rua, numero, complemento, cidade)` |
| 25 | Pagamento | Informa número, validade e CVV do cartão | `informarDadosCartao(numero, nomeTitular, validade, cvv)` |
| FA3-6 | Pagamento | Desiste da assinatura | `cancelar()` |

---

## 2. Objetos participantes

Arquitetura em camadas **Boundary → Control → Entity**, com coleções e serviços de apoio.

| Estereótipo | Objetos |
|---|---|
| **Boundary** (telas do protótipo) | `TelaIdentificacao`, `TelaConfirmacaoSMS`, `TelaPlanos`, `TelaPreferencias`, `TelaPratosPrincipais`, `TelaAcompanhamentos`, `TelaSobremesas`, `TelaResumoPedido`, `TelaEndereco`, `TelaPagamento`, `TelaConfirmacao` |
| **Control** | `AssinarPlanoController` |
| **Collection** | `ColecaoAssinantes`, `ColecaoPlanos`, `ColecaoAssinaturas`, `ColecaoCardapios` |
| **Entity** (domínio) | `Assinante`, `CodigoConfirmacao`, `Plano`, `Assinatura`, `Pedido`, `ItemPedido`, `CardapioSemana`, `ItemCardapio`, `Endereco`, `Pagamento`, `CartaoCredito` |
| **Serviço / Processador** | `ServicoSMS`, `ProcessadorPagamento`, `GeradorProtocolo` |
| **Externo** (ator secundário) | `OperadoraCartaoCredito` |

---

## 3. Diagramas de Sequência

O cenário é longo (32 passos + 3 fluxos alternativos), então o diagrama foi dividido em 5 partes seguidas, uma por etapa do protótipo. O controlador `AssinarPlanoController` é o mesmo objeto em todas as partes e guarda o estado da assinatura em andamento (`assinante`, `assinatura`, `pedido`, `codigoConfirmacao`).

Convenções: seta cheia = chamada de método (com assinatura); seta tracejada = retorno; `«create»` = criação de objeto.

### 3.1 Identificação e validação por SMS — passos 1–4 · FA1

```mermaid
sequenceDiagram
    actor A as Assinante
    participant TI as :TelaIdentificacao
    participant TS as :TelaConfirmacaoSMS
    participant C as :AssinarPlanoController
    participant CA as :ColecaoAssinantes
    participant AS as :Assinante
    participant CC as :CodigoConfirmacao
    participant SMS as :ServicoSMS

    Note over A,SMS: Passo 1 — Assinante informa o número de celular
    A->>TI: informarCelular(celular: String)
    TI->>C: solicitarCodigo(celular: String): void
    C->>CA: buscarPorCelular(celular: String): Assinante
    opt Assinante ainda não cadastrado
        C->>AS: «create» Assinante(celular: String)
        C->>CA: adicionar(assinante: Assinante): void
    end

    Note over A,SMS: Passo 2 — Sistema envia código de confirmação por SMS
    C->>CC: «create» CodigoConfirmacao(celular: String)
    C->>CC: getCodigo(): String
    C->>SMS: enviarCodigo(celular: String, codigo: String): void
    TI->>TS: exibir(celular: String): void

    Note over A,SMS: Passos 3 e 4 — Assinante informa o código e o Sistema valida
    A->>TS: informarCodigo(codigo: String)
    TS->>C: validarCodigo(codigo: String): ResultadoValidacao
    C->>CC: validar(codigo: String): boolean
    alt Código válido
        C->>AS: marcarComoValidado(): void
        C-->>TS: VALIDO
        Note over TS: segue para o passo 5 (parte 3.2)
    else Código inválido (FA1)
        C->>CC: excedeuTentativas(): boolean
        alt Menos de 3 tentativas
            C-->>TS: INVALIDO
            TS->>TS: exibirCodigoInvalido(): void
            Note over A,TS: FA1-3 — Assinante tenta novamente (volta ao passo 3)
        else 3 tentativas inválidas
            C-->>TS: BLOQUEADO
            TS->>TS: exibirNovoCodigoNecessario(): void
            A->>TS: reenviarCodigo()
            TS->>C: solicitarCodigo(celular: String): void
            Note over C,SMS: FA1-5 — novo código gerado e enviado (volta ao passo 2)
        end
    end
```

### 3.2 Plano e preferências alimentares — passos 5–9

```mermaid
sequenceDiagram
    actor A as Assinante
    participant TS as :TelaConfirmacaoSMS
    participant TP as :TelaPlanos
    participant TPr as :TelaPreferencias
    participant C as :AssinarPlanoController
    participant CP as :ColecaoPlanos
    participant CA as :ColecaoAssinantes
    participant AS as :Assinante
    participant AT as :Assinatura
    participant PL as :Plano
    participant PE as :Pedido

    Note over A,PE: Passo 5 — Sistema apresenta os planos disponíveis
    TS->>C: listarPlanos(): List#lt;Plano#gt;
    C->>CP: listarDisponiveis(): List#lt;Plano#gt;
    TS->>TP: exibirPlanos(planos: List#lt;Plano#gt;): void

    Note over A,PE: Passo 6 — Assinante seleciona e confirma o plano
    A->>TP: selecionarPlano(idPlano: int)
    TP->>C: selecionarPlano(idPlano: int): void
    C->>CP: buscarPorId(idPlano: int): Plano
    C->>AT: «create» Assinatura(assinante: Assinante, plano: Plano)
    C->>AT: criarPedido(): Pedido
    AT->>PL: getQuantidadeRefeicoes(): int
    AT->>PE: «create» Pedido(limiteRefeicoes: int)

    Note over A,PE: Passos 7 a 9 — preferências alimentares
    TP->>TPr: exibir(): void
    A->>TPr: informarPreferencias(preferencias: List#lt;PreferenciaAlimentar#gt;)
    TPr->>C: registrarPreferencias(preferencias: List#lt;PreferenciaAlimentar#gt;): void
    C->>AS: definirPreferencias(preferencias: List#lt;PreferenciaAlimentar#gt;): void
    C->>CA: atualizar(assinante: Assinante): void
```

### 3.3 Seleção das refeições e resumo — passos 10–19 · FA2

```mermaid
sequenceDiagram
    actor A as Assinante
    participant TPr as :TelaPreferencias
    participant TPP as :TelaPratosPrincipais
    participant TAc as :TelaAcompanhamentos
    participant TSo as :TelaSobremesas
    participant TR as :TelaResumoPedido
    participant C as :AssinarPlanoController
    participant AS as :Assinante
    participant CCa as :ColecaoCardapios
    participant CS as :CardapioSemana
    participant IC as :ItemCardapio
    participant AT as :Assinatura
    participant PE as :Pedido
    participant IP as :ItemPedido

    Note over A,IP: Passo 10 — pratos principais conforme plano e preferências
    TPr->>C: listarItensCardapio(categoria: CategoriaItem): List#lt;ItemCardapio#gt;
    C->>AS: getPreferencias(): List#lt;PreferenciaAlimentar#gt;
    C->>CCa: obterCardapioAtual(): CardapioSemana
    C->>CS: listarItens(categoria: CategoriaItem, preferencias: List#lt;PreferenciaAlimentar#gt;): List#lt;ItemCardapio#gt;
    loop Para cada item do cardápio
        CS->>IC: atendePreferencias(preferencias: List#lt;PreferenciaAlimentar#gt;): boolean
    end
    TPr->>C: obterLimiteRefeicoes(): int
    C->>PE: getLimiteRefeicoes(): int
    TPr->>TPP: exibirPratos(pratos: List#lt;ItemCardapio#gt;, limite: int): void

    Note over A,IP: Passos 11 e 12 — seleção dos pratos principais
    loop Para cada prato ajustado com + / −
        A->>TPP: selecionarPrato(idItem: int, quantidade: int)
        TPP->>C: adicionarItem(idItem: int, quantidade: int): boolean
        C->>CS: buscarItem(idItem: int): ItemCardapio
        C->>PE: adicionarItem(item: ItemCardapio, quantidade: int): boolean
        PE->>IC: getCategoria(): CategoriaItem
        PE->>PE: totalRefeicoes(): int
        alt Total dentro do limite do plano
            PE->>IP: «create» ItemPedido(item: ItemCardapio, quantidade: int)
            PE-->>C: true
            C-->>TPP: true
        else Excede o limite do plano (FA2)
            PE-->>C: false
            C-->>TPP: false
            TPP->>TPP: exibirLimiteExcedido(limite: int): void
            Note over A,TPP: FA2-3 — Assinante ajusta a seleção (volta ao passo 11)
        end
    end
    A->>TPP: continuar()

    Note over A,IP: Passos 13 a 15 — acompanhamentos
    TPP->>C: listarItensCardapio(categoria: CategoriaItem): List#lt;ItemCardapio#gt;
    C->>CS: listarItens(categoria: CategoriaItem, preferencias: List#lt;PreferenciaAlimentar#gt;): List#lt;ItemCardapio#gt;
    TPP->>TAc: exibirAcompanhamentos(itens: List#lt;ItemCardapio#gt;): void
    A->>TAc: selecionarAcompanhamentos(idsItens: List#lt;int#gt;)
    loop Para cada acompanhamento marcado
        TAc->>C: adicionarItem(idItem: int, quantidade: int): boolean
        C->>CS: buscarItem(idItem: int): ItemCardapio
        C->>PE: adicionarItem(item: ItemCardapio, quantidade: int): boolean
        PE->>IP: «create» ItemPedido(item: ItemCardapio, quantidade: int)
    end

    Note over A,IP: Passos 16 a 18 — sobremesas
    TAc->>C: listarItensCardapio(categoria: CategoriaItem): List#lt;ItemCardapio#gt;
    C->>CS: listarItens(categoria: CategoriaItem, preferencias: List#lt;PreferenciaAlimentar#gt;): List#lt;ItemCardapio#gt;
    TAc->>TSo: exibirSobremesas(itens: List#lt;ItemCardapio#gt;): void
    A->>TSo: selecionarSobremesas(idsItens: List#lt;int#gt;)
    loop Para cada sobremesa marcada
        TSo->>C: adicionarItem(idItem: int, quantidade: int): boolean
        C->>CS: buscarItem(idItem: int): ItemCardapio
        C->>PE: adicionarItem(item: ItemCardapio, quantidade: int): boolean
        PE->>IP: «create» ItemPedido(item: ItemCardapio, quantidade: int)
    end

    Note over A,IP: Passo 19 — composição completa do pedido
    TSo->>C: obterResumoPedido(): ResumoPedido
    C->>AT: gerarResumo(): ResumoPedido
    AT->>PE: listarItens(): List#lt;ItemPedido#gt;
    TSo->>TR: exibirResumo(resumo: ResumoPedido): void
```

> **Regra do FA2:** só pratos principais consomem o limite de refeições do plano (ex.: "18 de 20 refeições selecionadas" no protótipo). `Pedido.totalRefeicoes()` soma as quantidades dos itens da categoria `PRATO_PRINCIPAL`.

### 3.4 Endereço de entrega — passos 20–22

```mermaid
sequenceDiagram
    actor A as Assinante
    participant TR as :TelaResumoPedido
    participant TE as :TelaEndereco
    participant C as :AssinarPlanoController
    participant EN as :Endereco
    participant AT as :Assinatura
    participant CAs as :ColecaoAssinaturas

    Note over A,CAs: Passo 20 — Sistema solicita o endereço de entrega
    A->>TR: confirmarResumo()
    TR->>TE: exibir(): void

    Note over A,CAs: Passos 21 e 22 — Assinante informa/confirma e o Sistema armazena
    A->>TE: informarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String)
    TE->>C: registrarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String): void
    C->>EN: «create» Endereco(cep: String, rua: String, numero: String, complemento: String, cidade: String)
    C->>AT: definirEndereco(endereco: Endereco): void
    C->>CAs: salvar(assinatura: Assinatura): void
```

### 3.5 Pagamento e confirmação — passos 23–32 · FA3

```mermaid
sequenceDiagram
    actor A as Assinante
    participant TE as :TelaEndereco
    participant TPg as :TelaPagamento
    participant TCf as :TelaConfirmacao
    participant C as :AssinarPlanoController
    participant AT as :Assinatura
    participant PL as :Plano
    participant PE as :Pedido
    participant CR as :CartaoCredito
    participant PG as :Pagamento
    participant PP as :ProcessadorPagamento
    participant GP as :GeradorProtocolo
    participant CAs as :ColecaoAssinaturas
    participant OP as :OperadoraCartaoCredito

    Note over A,OP: Passos 23 e 24 — status Aguardando Pagamento e valor total
    TE->>C: iniciarPagamento(): double
    C->>AT: alterarStatus(status: StatusAssinatura): void
    Note right of AT: AGUARDANDO_PAGAMENTO
    C->>AT: calcularValorTotal(): double
    AT->>PL: getValor(): double
    TE->>TPg: exibirValorTotal(valor: double): void

    Note over A,OP: Passos 25 e 26 — dados do cartão e autorização
    A->>TPg: informarDadosCartao(numero: String, nomeTitular: String, validade: String, cvv: String)
    TPg->>C: efetuarPagamento(numero: String, nomeTitular: String, validade: String, cvv: String): boolean
    C->>CR: «create» CartaoCredito(numero: String, nomeTitular: String, validade: String)
    C->>PG: «create» Pagamento(valor: double, cartao: CartaoCredito)
    C->>PP: processar(pagamento: Pagamento, cvv: String): boolean
    PP->>OP: solicitarAutorizacao(pagamento: Pagamento, cvv: String): boolean

    alt Pagamento autorizado (passo 27)
        OP-->>PP: true
        Note over A,OP: Passo 28 — Sistema registra o pagamento
        PP->>PG: registrarAprovacao(): void
        PP-->>C: true
        C->>AT: registrarPagamento(pagamento: Pagamento): void
        Note over A,OP: Passo 29 — assinatura Ativa e pedido Aprovado
        C->>AT: ativar(): void
        AT->>AT: alterarStatus(status: StatusAssinatura): void
        AT->>PE: aprovar(): void
        AT->>AT: calcularPrevisaoPrimeiraEntrega(): Date
        Note over A,OP: Passo 30 — número de protocolo
        C->>GP: gerarProtocolo(): String
        C->>AT: definirProtocolo(protocolo: String): void
        C->>CAs: atualizar(assinatura: Assinatura): void
        C-->>TPg: true
        Note over A,OP: Passos 31 e 32 — confirmação e fim do caso de uso
        TPg->>C: obterAssinatura(): Assinatura
        TPg->>TCf: exibirConfirmacao(assinatura: Assinatura): void
    else Pagamento não autorizado (FA3)
        OP-->>PP: false
        PP->>PG: registrarRecusa(): void
        PP-->>C: false
        C-->>TPg: false
        Note over C,AT: FA3-3 — assinatura permanece Aguardando Pagamento
        TPg->>TPg: exibirPagamentoRecusado(): void
        alt FA3-4/5 — Assinante tenta novamente ou informa outro cartão
            Note over A,TPg: volta ao passo 25
        else FA3-6 — Assinante desiste
            A->>TPg: cancelar()
            TPg->>C: cancelarAssinatura(): void
            C->>AT: alterarStatus(status: StatusAssinatura): void
            Note right of AT: CANCELADA (encerra sem ativação)
        end
    end
```

---

## 4. Classes de projeto novas

Classes que **não existiam no Diagrama de Classes de Domínio** e surgiram da distribuição de responsabilidades nos diagramas de sequência.

| Classe | Tipo | Por que surgiu |
|---|---|---|
| `AssinarPlanoController` | Controlador | Recebe todos os estímulos vindos das telas e coordena as entidades do caso de uso; guarda o estado da assinatura em andamento. |
| `ColecaoAssinantes` | Collection | Busca o assinante pelo celular (passo 1) e persiste as preferências (passo 9). |
| `ColecaoPlanos` | Collection | Lista os planos disponíveis (passo 5) e localiza o plano escolhido (passo 6). |
| `ColecaoAssinaturas` | Collection | Armazena a assinatura (passo 22) e atualiza após ativação (passo 30). |
| `ColecaoCardapios` | Collection | Fornece o cardápio da semana vigente (pré-condição "cardápio atualizado"). |
| `CodigoConfirmacao` | Entidade de apoio | Guarda o código SMS e o número de tentativas (regra das 3 tentativas do FA1). |
| `ServicoSMS` | Serviço | Isola o envio do SMS (passo 2). |
| `ProcessadorPagamento` | Processador | Isola a comunicação com a Operadora (passos 26–28 e FA3). |
| `GeradorProtocolo` | Serviço | Gera o número de protocolo (passo 30). |
| `ResumoPedido` | DTO | Transporta a composição do pedido para a tela de resumo (passo 19). |
| 11 classes `Tela*` | Boundary | Uma por tela do protótipo. |
| `StatusAssinatura`, `StatusPedido`, `StatusPagamento`, `CategoriaItem`, `PreferenciaAlimentar`, `ResultadoValidacao` | Enumerações | Tipam os status e categorias usados nas mensagens. |

---

## 5. Diagrama de Classes de Projeto

### 5.1 Camadas de interface e controle

```mermaid
classDiagram
    direction LR
    class TelaIdentificacao {
        <<boundary>>
        +informarCelular(celular: String) void
    }
    class TelaConfirmacaoSMS {
        <<boundary>>
        +exibir(celular: String) void
        +informarCodigo(codigo: String) void
        +reenviarCodigo() void
        +exibirCodigoInvalido() void
        +exibirNovoCodigoNecessario() void
    }
    class TelaPlanos {
        <<boundary>>
        +exibirPlanos(planos: List~Plano~) void
        +selecionarPlano(idPlano: int) void
    }
    class TelaPreferencias {
        <<boundary>>
        +exibir() void
        +informarPreferencias(preferencias: List~PreferenciaAlimentar~) void
    }
    class TelaPratosPrincipais {
        <<boundary>>
        +exibirPratos(pratos: List~ItemCardapio~, limite: int) void
        +selecionarPrato(idItem: int, quantidade: int) void
        +exibirLimiteExcedido(limite: int) void
        +continuar() void
    }
    class TelaAcompanhamentos {
        <<boundary>>
        +exibirAcompanhamentos(itens: List~ItemCardapio~) void
        +selecionarAcompanhamentos(idsItens: List~int~) void
    }
    class TelaSobremesas {
        <<boundary>>
        +exibirSobremesas(itens: List~ItemCardapio~) void
        +selecionarSobremesas(idsItens: List~int~) void
    }
    class TelaResumoPedido {
        <<boundary>>
        +exibirResumo(resumo: ResumoPedido) void
        +confirmarResumo() void
    }
    class TelaEndereco {
        <<boundary>>
        +exibir() void
        +informarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String) void
    }
    class TelaPagamento {
        <<boundary>>
        +exibirValorTotal(valor: double) void
        +informarDadosCartao(numero: String, nomeTitular: String, validade: String, cvv: String) void
        +exibirPagamentoRecusado() void
        +cancelar() void
    }
    class TelaConfirmacao {
        <<boundary>>
        +exibirConfirmacao(assinatura: Assinatura) void
    }
    class AssinarPlanoController {
        <<control>>
        -assinante: Assinante
        -codigoConfirmacao: CodigoConfirmacao
        -assinatura: Assinatura
        -pedido: Pedido
        +solicitarCodigo(celular: String) void
        +validarCodigo(codigo: String) ResultadoValidacao
        +listarPlanos() List~Plano~
        +selecionarPlano(idPlano: int) void
        +registrarPreferencias(preferencias: List~PreferenciaAlimentar~) void
        +listarItensCardapio(categoria: CategoriaItem) List~ItemCardapio~
        +obterLimiteRefeicoes() int
        +adicionarItem(idItem: int, quantidade: int) boolean
        +obterResumoPedido() ResumoPedido
        +registrarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String) void
        +iniciarPagamento() double
        +efetuarPagamento(numero: String, nomeTitular: String, validade: String, cvv: String) boolean
        +obterAssinatura() Assinatura
        +cancelarAssinatura() void
    }

    TelaIdentificacao --> AssinarPlanoController
    TelaConfirmacaoSMS --> AssinarPlanoController
    TelaPlanos --> AssinarPlanoController
    TelaPreferencias --> AssinarPlanoController
    TelaPratosPrincipais --> AssinarPlanoController
    TelaAcompanhamentos --> AssinarPlanoController
    TelaSobremesas --> AssinarPlanoController
    TelaResumoPedido --> AssinarPlanoController
    TelaEndereco --> AssinarPlanoController
    TelaPagamento --> AssinarPlanoController
    TelaConfirmacao --> AssinarPlanoController

    TelaIdentificacao ..> TelaConfirmacaoSMS : navega
    TelaConfirmacaoSMS ..> TelaPlanos : navega
    TelaPlanos ..> TelaPreferencias : navega
    TelaPreferencias ..> TelaPratosPrincipais : navega
    TelaPratosPrincipais ..> TelaAcompanhamentos : navega
    TelaAcompanhamentos ..> TelaSobremesas : navega
    TelaSobremesas ..> TelaResumoPedido : navega
    TelaResumoPedido ..> TelaEndereco : navega
    TelaEndereco ..> TelaPagamento : navega
    TelaPagamento ..> TelaConfirmacao : navega
```

### 5.2 Controle, coleções, serviços e entidades

```mermaid
classDiagram
    class AssinarPlanoController {
        <<control>>
        -assinante: Assinante
        -codigoConfirmacao: CodigoConfirmacao
        -assinatura: Assinatura
        -pedido: Pedido
        +solicitarCodigo(celular: String) void
        +validarCodigo(codigo: String) ResultadoValidacao
        +listarPlanos() List~Plano~
        +selecionarPlano(idPlano: int) void
        +registrarPreferencias(preferencias: List~PreferenciaAlimentar~) void
        +listarItensCardapio(categoria: CategoriaItem) List~ItemCardapio~
        +obterLimiteRefeicoes() int
        +adicionarItem(idItem: int, quantidade: int) boolean
        +obterResumoPedido() ResumoPedido
        +registrarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String) void
        +iniciarPagamento() double
        +efetuarPagamento(numero: String, nomeTitular: String, validade: String, cvv: String) boolean
        +obterAssinatura() Assinatura
        +cancelarAssinatura() void
    }

    class ColecaoAssinantes {
        <<collection>>
        +buscarPorCelular(celular: String) Assinante
        +adicionar(assinante: Assinante) void
        +atualizar(assinante: Assinante) void
    }
    class ColecaoPlanos {
        <<collection>>
        +listarDisponiveis() List~Plano~
        +buscarPorId(idPlano: int) Plano
    }
    class ColecaoAssinaturas {
        <<collection>>
        +salvar(assinatura: Assinatura) void
        +atualizar(assinatura: Assinatura) void
    }
    class ColecaoCardapios {
        <<collection>>
        +obterCardapioAtual() CardapioSemana
    }

    class ServicoSMS {
        <<service>>
        +enviarCodigo(celular: String, codigo: String) void
    }
    class ProcessadorPagamento {
        <<service>>
        +processar(pagamento: Pagamento, cvv: String) boolean
    }
    class GeradorProtocolo {
        <<service>>
        +gerarProtocolo() String
    }
    class OperadoraCartaoCredito {
        <<external>>
        +nome: String
        +solicitarAutorizacao(pagamento: Pagamento, cvv: String) boolean
    }

    class Assinante {
        -celular: String
        -preferencias: List~PreferenciaAlimentar~
        -validado: boolean
        +Assinante(celular: String)
        +marcarComoValidado() void
        +definirPreferencias(preferencias: List~PreferenciaAlimentar~) void
        +getPreferencias() List~PreferenciaAlimentar~
    }
    class CodigoConfirmacao {
        -celular: String
        -codigo: String
        -tentativas: int
        -MAX_TENTATIVAS: int = 3
        +CodigoConfirmacao(celular: String)
        +getCodigo() String
        +validar(codigo: String) boolean
        +excedeuTentativas() boolean
    }
    class Plano {
        -id: int
        -descricao: String
        -periodicidade: String
        -quantidadeRefeicoes: int
        -valor: double
        +getQuantidadeRefeicoes() int
        +getValor() double
    }
    class Assinatura {
        -status: StatusAssinatura
        -numeroProtocolo: String
        -dataInicio: Date
        -previsaoPrimeiraEntrega: Date
        +Assinatura(assinante: Assinante, plano: Plano)
        +criarPedido() Pedido
        +gerarResumo() ResumoPedido
        +definirEndereco(endereco: Endereco) void
        +alterarStatus(status: StatusAssinatura) void
        +calcularValorTotal() double
        +registrarPagamento(pagamento: Pagamento) void
        +ativar() void
        +calcularPrevisaoPrimeiraEntrega() Date
        +definirProtocolo(protocolo: String) void
    }
    class Pedido {
        -status: StatusPedido
        -dataCriacao: Date
        -limiteRefeicoes: int
        +Pedido(limiteRefeicoes: int)
        +getLimiteRefeicoes() int
        +adicionarItem(item: ItemCardapio, quantidade: int) boolean
        +totalRefeicoes() int
        +listarItens() List~ItemPedido~
        +aprovar() void
    }
    class ItemPedido {
        -quantidade: int
        +ItemPedido(item: ItemCardapio, quantidade: int)
    }
    class CardapioSemana {
        -semana: Date
        +listarItens(categoria: CategoriaItem, preferencias: List~PreferenciaAlimentar~) List~ItemCardapio~
        +buscarItem(idItem: int) ItemCardapio
    }
    class ItemCardapio {
        <<abstract>>
        -id: int
        -nome: String
        -descricao: String
        -preferenciasAtendidas: List~PreferenciaAlimentar~
        +atendePreferencias(preferencias: List~PreferenciaAlimentar~) boolean
        +getCategoria()* CategoriaItem
    }
    class PratoPrincipal {
        +getCategoria() CategoriaItem
    }
    class Acompanhamento {
        +getCategoria() CategoriaItem
    }
    class Sobremesa {
        +getCategoria() CategoriaItem
    }
    class Endereco {
        -cep: String
        -rua: String
        -numero: String
        -complemento: String
        -cidade: String
        +Endereco(cep: String, rua: String, numero: String, complemento: String, cidade: String)
    }
    class Pagamento {
        -valor: double
        -data: Date
        -status: StatusPagamento
        +Pagamento(valor: double, cartao: CartaoCredito)
        +registrarAprovacao() void
        +registrarRecusa() void
    }
    class CartaoCredito {
        -numero: String
        -nomeTitular: String
        -validade: String
        +CartaoCredito(numero: String, nomeTitular: String, validade: String)
    }
    class ResumoPedido {
        <<DTO>>
        +plano: Plano
        +qtdPratosPrincipais: int
        +qtdAcompanhamentos: int
        +qtdSobremesas: int
        +preferencias: List~PreferenciaAlimentar~
    }

    %% Controlador -> coleções, serviços e estado da sessão
    AssinarPlanoController "1" --> "1" ColecaoAssinantes
    AssinarPlanoController "1" --> "1" ColecaoPlanos
    AssinarPlanoController "1" --> "1" ColecaoAssinaturas
    AssinarPlanoController "1" --> "1" ColecaoCardapios
    AssinarPlanoController "1" --> "1" ServicoSMS
    AssinarPlanoController "1" --> "1" ProcessadorPagamento
    AssinarPlanoController "1" --> "1" GeradorProtocolo
    AssinarPlanoController "1" --> "0..1" Assinante : assinante atual
    AssinarPlanoController "1" --> "0..1" CodigoConfirmacao : código atual
    AssinarPlanoController "1" --> "0..1" Assinatura : assinatura em andamento
    AssinarPlanoController "1" --> "0..1" Pedido : pedido em montagem
    AssinarPlanoController ..> Endereco : «create»
    AssinarPlanoController ..> CartaoCredito : «create»
    AssinarPlanoController ..> Pagamento : «create»

    %% Coleções agregam as entidades
    ColecaoAssinantes "1" o-- "*" Assinante
    ColecaoPlanos "1" o-- "*" Plano
    ColecaoAssinaturas "1" o-- "*" Assinatura
    ColecaoCardapios "1" o-- "*" CardapioSemana

    %% Serviços
    ProcessadorPagamento "0..*" --> "1" OperadoraCartaoCredito : solicita autorização
    ProcessadorPagamento ..> Pagamento : registra resultado
    CodigoConfirmacao "0..*" --> "1" Assinante : valida

    %% Domínio (navegabilidade definida pelas mensagens)
    Assinatura "1..*" --> "1" Assinante : pertence a
    Assinatura "0..*" --> "1" Plano : contrata
    Assinatura "1" --> "1" Endereco : entrega em
    Assinatura "1" *-- "1..*" Pedido : gera
    Assinatura "1" --> "0..1" Pagamento : quitada por
    Assinatura ..> ResumoPedido : «create»
    Pedido "1" *-- "1..*" ItemPedido : contém
    ItemPedido "0..*" --> "1" ItemCardapio : refere-se a
    CardapioSemana "1" o-- "0..*" ItemCardapio : contém
    ItemCardapio <|-- PratoPrincipal
    ItemCardapio <|-- Acompanhamento
    ItemCardapio <|-- Sobremesa
    Pagamento "1" --> "1" CartaoCredito : utiliza
    Pagamento "0..*" --> "1" OperadoraCartaoCredito : autorizado por
```

### 5.3 Enumerações

```mermaid
classDiagram
    direction LR
    class StatusAssinatura {
        <<enumeration>>
        EM_CRIACAO
        AGUARDANDO_PAGAMENTO
        ATIVA
        CANCELADA
    }
    class StatusPedido {
        <<enumeration>>
        EM_MONTAGEM
        APROVADO
    }
    class StatusPagamento {
        <<enumeration>>
        PENDENTE
        APROVADO
        RECUSADO
    }
    class CategoriaItem {
        <<enumeration>>
        PRATO_PRINCIPAL
        ACOMPANHAMENTO
        SOBREMESA
    }
    class PreferenciaAlimentar {
        <<enumeration>>
        TRADICIONAL
        VEGETARIANA
        SEM_LACTOSE
    }
    class ResultadoValidacao {
        <<enumeration>>
        VALIDO
        INVALIDO
        BLOQUEADO
    }
```

---

## 6. Mapeamento mensagem → método → classe

Toda mensagem dos diagramas de sequência vira um método na **classe que recebe** a mensagem.

| Classe | Método | Diagrama(s) |
|---|---|---|
| `TelaIdentificacao` | `informarCelular(celular: String) void` | 3.1 |
| `AssinarPlanoController` | `solicitarCodigo(celular: String) void` | 3.1 |
| `AssinarPlanoController` | `validarCodigo(codigo: String) ResultadoValidacao` | 3.1 |
| `AssinarPlanoController` | `listarPlanos() List<Plano>` | 3.2 |
| `AssinarPlanoController` | `selecionarPlano(idPlano: int) void` | 3.2 |
| `AssinarPlanoController` | `registrarPreferencias(preferencias: List<PreferenciaAlimentar>) void` | 3.2 |
| `AssinarPlanoController` | `listarItensCardapio(categoria: CategoriaItem) List<ItemCardapio>` | 3.3 |
| `AssinarPlanoController` | `obterLimiteRefeicoes() int` | 3.3 |
| `AssinarPlanoController` | `adicionarItem(idItem: int, quantidade: int) boolean` | 3.3 |
| `AssinarPlanoController` | `obterResumoPedido() ResumoPedido` | 3.3 |
| `AssinarPlanoController` | `registrarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String) void` | 3.4 |
| `AssinarPlanoController` | `iniciarPagamento() double` | 3.5 |
| `AssinarPlanoController` | `efetuarPagamento(numero: String, nomeTitular: String, validade: String, cvv: String) boolean` | 3.5 |
| `AssinarPlanoController` | `obterAssinatura() Assinatura` | 3.5 |
| `AssinarPlanoController` | `cancelarAssinatura() void` | 3.5 |
| `ColecaoAssinantes` | `buscarPorCelular(celular: String) Assinante` | 3.1 |
| `ColecaoAssinantes` | `adicionar(assinante: Assinante) void` | 3.1 |
| `ColecaoAssinantes` | `atualizar(assinante: Assinante) void` | 3.2 |
| `Assinante` | `Assinante(celular: String)` | 3.1 |
| `Assinante` | `marcarComoValidado() void` | 3.1 |
| `Assinante` | `definirPreferencias(preferencias: List<PreferenciaAlimentar>) void` | 3.2 |
| `Assinante` | `getPreferencias() List<PreferenciaAlimentar>` | 3.3 |
| `CodigoConfirmacao` | `CodigoConfirmacao(celular: String)` | 3.1 |
| `CodigoConfirmacao` | `getCodigo() String` | 3.1 |
| `CodigoConfirmacao` | `validar(codigo: String) boolean` | 3.1 |
| `CodigoConfirmacao` | `excedeuTentativas() boolean` | 3.1 |
| `ServicoSMS` | `enviarCodigo(celular: String, codigo: String) void` | 3.1 |
| `TelaConfirmacaoSMS` | `exibir(celular: String) void` | 3.1 |
| `TelaConfirmacaoSMS` | `informarCodigo(codigo: String) void` | 3.1 |
| `TelaConfirmacaoSMS` | `exibirCodigoInvalido() void` | 3.1 |
| `TelaConfirmacaoSMS` | `exibirNovoCodigoNecessario() void` | 3.1 |
| `TelaConfirmacaoSMS` | `reenviarCodigo() void` | 3.1 |
| `ColecaoPlanos` | `listarDisponiveis() List<Plano>` | 3.2 |
| `ColecaoPlanos` | `buscarPorId(idPlano: int) Plano` | 3.2 |
| `TelaPlanos` | `exibirPlanos(planos: List<Plano>) void` | 3.2 |
| `TelaPlanos` | `selecionarPlano(idPlano: int) void` | 3.2 |
| `Assinatura` | `Assinatura(assinante: Assinante, plano: Plano)` | 3.2 |
| `Assinatura` | `criarPedido() Pedido` | 3.2 |
| `Assinatura` | `gerarResumo() ResumoPedido` | 3.3 |
| `Assinatura` | `definirEndereco(endereco: Endereco) void` | 3.4 |
| `Assinatura` | `alterarStatus(status: StatusAssinatura) void` | 3.5 |
| `Assinatura` | `calcularValorTotal() double` | 3.5 |
| `Assinatura` | `registrarPagamento(pagamento: Pagamento) void` | 3.5 |
| `Assinatura` | `ativar() void` | 3.5 |
| `Assinatura` | `calcularPrevisaoPrimeiraEntrega() Date` | 3.5 |
| `Assinatura` | `definirProtocolo(protocolo: String) void` | 3.5 |
| `Plano` | `getQuantidadeRefeicoes() int` | 3.2 |
| `Plano` | `getValor() double` | 3.5 |
| `Pedido` | `Pedido(limiteRefeicoes: int)` | 3.2 |
| `Pedido` | `getLimiteRefeicoes() int` | 3.3 |
| `Pedido` | `adicionarItem(item: ItemCardapio, quantidade: int) boolean` | 3.3 |
| `Pedido` | `totalRefeicoes() int` | 3.3 |
| `Pedido` | `listarItens() List<ItemPedido>` | 3.3 |
| `Pedido` | `aprovar() void` | 3.5 |
| `TelaPreferencias` | `exibir() void` | 3.2 |
| `TelaPreferencias` | `informarPreferencias(preferencias: List<PreferenciaAlimentar>) void` | 3.2 |
| `ColecaoCardapios` | `obterCardapioAtual() CardapioSemana` | 3.3 |
| `CardapioSemana` | `listarItens(categoria: CategoriaItem, preferencias: List<PreferenciaAlimentar>) List<ItemCardapio>` | 3.3 |
| `CardapioSemana` | `buscarItem(idItem: int) ItemCardapio` | 3.3 |
| `ItemCardapio` | `atendePreferencias(preferencias: List<PreferenciaAlimentar>) boolean` | 3.3 |
| `ItemCardapio` | `getCategoria()* CategoriaItem` | 3.3 |
| `TelaPratosPrincipais` | `exibirPratos(pratos: List<ItemCardapio>, limite: int) void` | 3.3 |
| `TelaPratosPrincipais` | `selecionarPrato(idItem: int, quantidade: int) void` | 3.3 |
| `TelaPratosPrincipais` | `exibirLimiteExcedido(limite: int) void` | 3.3 |
| `TelaPratosPrincipais` | `continuar() void` | 3.3 |
| `ItemPedido` | `ItemPedido(item: ItemCardapio, quantidade: int)` | 3.3 |
| `TelaAcompanhamentos` | `exibirAcompanhamentos(itens: List<ItemCardapio>) void` | 3.3 |
| `TelaAcompanhamentos` | `selecionarAcompanhamentos(idsItens: List<int>) void` | 3.3 |
| `TelaSobremesas` | `exibirSobremesas(itens: List<ItemCardapio>) void` | 3.3 |
| `TelaSobremesas` | `selecionarSobremesas(idsItens: List<int>) void` | 3.3 |
| `TelaResumoPedido` | `exibirResumo(resumo: ResumoPedido) void` | 3.3 |
| `TelaResumoPedido` | `confirmarResumo() void` | 3.4 |
| `TelaEndereco` | `exibir() void` | 3.4 |
| `TelaEndereco` | `informarEndereco(cep: String, rua: String, numero: String, complemento: String, cidade: String) void` | 3.4 |
| `Endereco` | `Endereco(cep: String, rua: String, numero: String, complemento: String, cidade: String)` | 3.4 |
| `ColecaoAssinaturas` | `salvar(assinatura: Assinatura) void` | 3.4 |
| `ColecaoAssinaturas` | `atualizar(assinatura: Assinatura) void` | 3.5 |
| `TelaPagamento` | `exibirValorTotal(valor: double) void` | 3.5 |
| `TelaPagamento` | `informarDadosCartao(numero: String, nomeTitular: String, validade: String, cvv: String) void` | 3.5 |
| `TelaPagamento` | `exibirPagamentoRecusado() void` | 3.5 |
| `TelaPagamento` | `cancelar() void` | 3.5 |
| `CartaoCredito` | `CartaoCredito(numero: String, nomeTitular: String, validade: String)` | 3.5 |
| `Pagamento` | `Pagamento(valor: double, cartao: CartaoCredito)` | 3.5 |
| `Pagamento` | `registrarAprovacao() void` | 3.5 |
| `Pagamento` | `registrarRecusa() void` | 3.5 |
| `ProcessadorPagamento` | `processar(pagamento: Pagamento, cvv: String) boolean` | 3.5 |
| `OperadoraCartaoCredito` | `solicitarAutorizacao(pagamento: Pagamento, cvv: String) boolean` | 3.5 |
| `GeradorProtocolo` | `gerarProtocolo() String` | 3.5 |
| `TelaConfirmacao` | `exibirConfirmacao(assinatura: Assinatura) void` | 3.5 |

---

## 7. Relacionamentos e justificativas

Cada relacionamento do diagrama de classes de projeto vem de uma troca de mensagens nos diagramas de sequência. A seta indica o sentido da navegação: quem envia a mensagem precisa conhecer quem recebe.

| Relacionamento | Tipo | Origem no diagrama de sequência |
|---|---|---|
| `Tela*` → `AssinarPlanoController` | Associação dirigida | Cada tela repassa ao controlador o estímulo do Assinante (ex.: `solicitarCodigo`, `selecionarPlano`, `efetuarPagamento`). |
| `Tela*` ⇢ próxima `Tela*` | Dependência | Cada tela abre a próxima (`exibir`, `exibirPlanos`, `exibirResumo`...), seguindo a ordem do protótipo. |
| `AssinarPlanoController` → `Colecao*` | Associação dirigida | O controlador consulta e persiste por meio das coleções (`buscarPorCelular`, `listarDisponiveis`, `salvar`...). |
| `AssinarPlanoController` → `ServicoSMS`, `ProcessadorPagamento`, `GeradorProtocolo` | Associação dirigida | Envio do SMS (3.1), autorização do pagamento e geração do protocolo (3.5). |
| `AssinarPlanoController` → `Assinante`, `CodigoConfirmacao`, `Assinatura`, `Pedido` (0..1) | Associação dirigida | O controlador guarda esses objetos durante o caso de uso e envia mensagens a eles em várias partes. |
| `AssinarPlanoController` ⇢ `Endereco`, `CartaoCredito`, `Pagamento` | Dependência «create» | O controlador só cria esses objetos e os entrega a outra classe (`definirEndereco`, `processar`). |
| `Colecao*` ◇ entidades | Agregação | A coleção agrupa as instâncias, mas elas existem independentemente dela. |
| `Assinatura` → `Plano` | Associação dirigida | `getQuantidadeRefeicoes()` (3.2) e `getValor()` (3.5). |
| `Assinatura` → `Endereco` | Associação dirigida | `definirEndereco(endereco)` (3.4). |
| `Assinatura` ◆ `Pedido` | Composição | A `Assinatura` cria o `Pedido` (`criarPedido()`) e controla seu ciclo de vida (`aprovar()`), como no modelo de domínio. |
| `Assinatura` → `Pagamento` | Associação dirigida | `registrarPagamento(pagamento)` (3.5). |
| `Assinatura` ⇢ `ResumoPedido` | Dependência «create» | `gerarResumo()` monta o DTO e o devolve (3.3). |
| `Pedido` ◆ `ItemPedido` | Composição | O `Pedido` cria os `ItemPedido` dentro de `adicionarItem()`; eles não existem fora dele. |
| `ItemPedido` → `ItemCardapio` | Associação dirigida | O item do pedido referencia o item do cardápio escolhido. |
| `CardapioSemana` ◇ `ItemCardapio` | Agregação | `listarItens()` e `buscarItem()` percorrem os itens, que podem se repetir em outras semanas. |
| `ItemCardapio` ◁ `PratoPrincipal`, `Acompanhamento`, `Sobremesa` | Generalização | Cada subclasse define sua categoria (`getCategoria()`), usada em `listarItens()` e em `totalRefeicoes()`. |
| `Pagamento` → `CartaoCredito` | Associação dirigida | O pagamento é criado com o cartão (`Pagamento(valor, cartao)`). |
| `ProcessadorPagamento` → `OperadoraCartaoCredito` | Associação dirigida | `solicitarAutorizacao(pagamento, cvv)` (3.5). |
| `ProcessadorPagamento` ⇢ `Pagamento` | Dependência | Recebe o pagamento como parâmetro e chama `registrarAprovacao()` / `registrarRecusa()`. |
| `CodigoConfirmacao` → `Assinante` | Associação dirigida | O código é emitido para o celular de um assinante. |
