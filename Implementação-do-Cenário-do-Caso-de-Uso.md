# Entrega 4 — Implementação do Cenário "Assinar Plano de Refeições"

**Disciplina:** Projeto de Software — Profa. Ana Claudia Rossi
**Linguagem:** Java 21 (sem bibliotecas externas)
**Persistência:** arquivos CSV
**Código-fonte:** [pasta `implementacao`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao) · [READ
ME com instruções de execução](https://github.com/PedroHsilva21/projeto-software/blob/main/implementacao/README.md)
**Base do projeto:** [Diagramas de Sequência e Classes de Projeto](Diagramas-de-Sequência-e-Classes-de-Projeto) · [Cenário d
e uso e protótipo](Projeto-de-software-‐-Serviço-de-assinaturas)

## Sumário

1. [Vídeo da apresentação](#1-vídeo-da-apresentação)
2. [Como executar](#2-como-executar)
3. [Organização do código](#3-organização-do-código)
4. [Correspondência entre diagrama e código](#4-correspondência-entre-diagrama-e-código)
5. [Fluxos alternativos no código](#5-fluxos-alternativos-no-código)
6. [Persistência](#6-persistência)
7. [Roteiro de testes](#7-roteiro-de-testes)

---

## 1. Vídeo da apresentação

▶️ **[Assistir ao vídeo](https://drive.google.com/file/d/185BLP7McMULiT7ZNCaMJq6GKnZTZkbNM/view?usp=drive_link)**

O vídeo explica o código-fonte a partir dos diagramas UML e mostra o sistema funcionando no fluxo principal e nos fluxos alt
ernativos FA1, FA2 e FA3.

---

## 2. Como executar

**Requisitos:** Java 21 (JDK) e, de preferência, o VS Code com o *Extension Pack for Java*.

**Pelo VS Code:** abra a pasta `implementacao`, abra `src/Main.java` e clique em **Run**.

**Pelo terminal** (dentro da pasta `implementacao`):

```bash
javac -encoding UTF-8 -d bin $(find src -name "*.java")
java -cp bin Main
```

O passo a passo completo, com os cartões de teste, está no [README](https://github.com/PedroHsilva21/projeto-software/blob/m
ain/implementacao/README.md).

---

## 3. Organização do código

Os pacotes seguem os estereótipos do Diagrama de Classes de Projeto: **Boundary → Control → Entity**, com coleções e serviço
s de apoio.

| Pacote | Estereótipo | Classes |
|---|---|---|
| [`fronteira`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao/src/fronteira) | «boundary» | `Tel
aIdentificacao`, `TelaConfirmacaoSMS`, `TelaPlanos`, `TelaPreferencias`, `TelaPratosPrincipais`, `TelaAcompanhamentos`, `Tel
aSobremesas`, `TelaResumoPedido`, `TelaEndereco`, `TelaPagamento`, `TelaConfirmacao` |
| [`controle`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao/src/controle) | «control» | `Assina
rPlanoController` |
| [`dominio`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao/src/dominio) | «entity» | `Assinante
`, `CodigoConfirmacao`, `Plano`, `Assinatura`, `Pedido`, `ItemPedido`, `CardapioSemana`, `ItemCardapio` (`PratoPrincipal`, `
Acompanhamento`, `Sobremesa`), `Endereco`, `Pagamento`, `CartaoCredito`, `ResumoPedido` e as enumerações |
| [`colecao`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao/src/colecao) | «collection» | `Colec
aoAssinantes`, `ColecaoPlanos`, `ColecaoAssinaturas`, `ColecaoCardapios` |
| [`servico`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao/src/servico) | «service» / externo |
 `ServicoSMS`, `ProcessadorPagamento`, `GeradorProtocolo`, `OperadoraCartaoCredito` |

Classes de apoio que não aparecem nos diagramas: `Main` (monta os objetos e abre a primeira tela), `Entrada` (leitura do tec
lado), `EntradaEncerradaException` e `ArquivoCsv` (leitura e gravação dos CSV).

---

## 4. Correspondência entre diagrama e código

As regras usadas na tradução do modelo para o Java foram:

| No diagrama | No código Java |
|---|---|
| Objeto participante (`:AssinarPlanoController`) | Classe com o mesmo nome |
| Mensagem recebida por um objeto | Método público na classe que recebe, com a mesma assinatura |
| `«create»` | `new` (chamada do construtor) |
| Retorno (seta tracejada) | `return` do método |
| `alt` / `opt` | `if` / `else` |
| `loop` | `for` / `while` |
| Estímulo do Ator | Método da tela chamado quando o usuário digita uma opção |

Todos os **89 métodos e construtores** da [tabela de mapeamento mensagem → método → classe](Diagramas-de-Sequência-e-Classes
-de-Projeto#6-mapeamento-mensagem--método--classe) existem no código com o mesmo nome e os mesmos parâmetros. Os comentários
 no código indicam a etapa do diagrama (ex.: `DS Etapa 3 — adicionarItem(item, quantidade)`).

### Exemplo — Diagrama 3.1 (passos 1 e 2) → `AssinarPlanoController.solicitarCodigo`

Diagrama:

```
TI->>C: solicitarCodigo(celular)
C->>CA: buscarPorCelular(celular): Assinante
opt Assinante ainda não cadastrado
    C->>AS: «create» Assinante(celular)
    C->>CA: adicionar(assinante)
end
C->>CC: «create» CodigoConfirmacao(celular)
C->>CC: getCodigo(): String
C->>SMS: enviarCodigo(celular, codigo)
```

Código ([AssinarPlanoController.java](https://github.com/PedroHsilva21/projeto-software/blob/main/implementacao/src/controle
/AssinarPlanoController.java)):

```java
public void solicitarCodigo(String celular) {
    // ... validação do formato do celular ...
    assinante = colecaoAssinantes.buscarPorCelular(digitos);
    if (assinante == null) {                          // opt
        assinante = new Assinante(digitos);           // «create»
        colecaoAssinantes.adicionar(assinante);
    }
    codigoConfirmacao = new CodigoConfirmacao(digitos);  // «create»
    servicoSMS.enviarCodigo(digitos, codigoConfirmacao.getCodigo());
}
```

### Exemplo — Diagrama 3.5 (passos 25 a 30) → `AssinarPlanoController.efetuarPagamento`

```java
public boolean efetuarPagamento(String numero, String nomeTitular, String validade, String cvv) {
    CartaoCredito cartao = new CartaoCredito(numero, nomeTitular, validade);        // «create»
    Pagamento pagamento = new Pagamento(assinatura.calcularValorTotal(), cartao);   // «create»
    if (!processadorPagamento.processar(pagamento, cvv)) {   // alt: não autorizado (FA3)
        return false;
    }
    assinatura.registrarPagamento(pagamento);                // passo 28
    assinatura.ativar();                                     // passo 29
    String protocolo = geradorProtocolo.gerarProtocolo();    // passo 30
    assinatura.definirProtocolo(protocolo);
    colecaoAssinaturas.atualizar(assinatura);
    return true;
}
```

### Diferenças de tipo entre o modelo e o Java

| No diagrama | No código | Motivo |
|---|---|---|
| `Date` | `LocalDate` | Classe de datas atual do Java (`java.time`). |
| `List<int>` | `List<Integer>` | Em Java, uma lista não aceita tipo primitivo (`int`). |

---

## 5. Fluxos alternativos no código

| Fluxo | Onde está a regra | Como funciona |
|---|---|---|
| **FA1** — código SMS inválido | `CodigoConfirmacao.validar()` / `excedeuTentativas()` e `AssinarPlanoController.validarCod
igo()` | Retorna `INVALIDO` até a 3ª tentativa errada e então `BLOQUEADO`; a `TelaConfirmacaoSMS` chama `exibirNovoCodigoNec
essario()` e `reenviarCodigo()` gera um novo código. |
| **FA2** — limite de refeições | `Pedido.adicionarItem()` / `totalRefeicoes()` | Um prato principal que faria o total passa
r do limite do plano é recusado (`false`) e a `TelaPratosPrincipais` chama `exibirLimiteExcedido()`. |
| **FA3** — pagamento não autorizado | `ProcessadorPagamento.processar()` → `OperadoraCartaoCredito.solicitarAutorizacao()`
| Se a operadora recusa, `Pagamento.registrarRecusa()` é chamado e a assinatura continua `AGUARDANDO_PAGAMENTO`. O Assinante
 pode informar outro cartão (FA3-4/5) ou desistir (`cancelar()` → `CANCELADA`, FA3-6). |

O SMS e a operadora de cartão são **simulados**: o código aparece no próprio terminal, e a operadora recusa cartões terminad
os em `0000`, vencidos ou com CVV inválido.

---

## 6. Persistência

Os dados ficam em arquivos CSV na pasta [`dados`](https://github.com/PedroHsilva21/projeto-software/tree/main/implementacao/
dados). Cada coleção do diagrama lê e grava o seu arquivo.

| Arquivo | Conteúdo | Coleção |
|---|---|---|
| `planos.csv` | Planos disponíveis (Semanal, Mensal, Pacote 15 dias) | `ColecaoPlanos` (leitura) |
| `cardapio.csv` | Cardápio da semana, com categoria e preferências atendidas por item | `ColecaoCardapios` (leitura) |
| `assinantes.csv` | Assinantes cadastrados e suas preferências | `ColecaoAssinantes` (leitura e gravação) |
| `assinaturas.csv` | Assinaturas: status, endereço, pagamento e itens do pedido | `ColecaoAssinaturas` (gravação) |
| `protocolo.txt` | Último número de protocolo gerado | `GeradorProtocolo` |

---

## 7. Roteiro de testes

### Fluxo principal

| Tela | Digite |
|---|---|
| Identificação | `11988880000` |
| Confirmação por SMS | o código que aparece na caixa do SMS |
| Planos | `1` (Semanal, 5 refeições) |
| Preferências | `1` (Tradicional) |
| Pratos principais | `1 3`, depois `4 2` (ao completar 5, segue para os acompanhamentos) |
| Acompanhamentos | `1,3` |
| Sobremesas | `1` |
| Resumo | ENTER |
| Endereço | CEP `05014-000`, rua `Av. Pompeia`, nº `1400`, complemento vazio, cidade `São Paulo` |
| Pagamento | `4111 1111 1111 1111`, nome do titular, `08/29`, `123` |

**Resultado:** confirmação com o protocolo (ex.: `#10345`) e assinatura `ATIVA` gravada em `assinaturas.csv`.

### FA1 — Código SMS inválido
Digite um código errado 3 vezes → *"3 tentativas inválidas. É necessário solicitar um novo código."* → ENTER para reenviar →
 digite o novo código.

### FA2 — Pratos acima do limite do plano
Plano `1` (Semanal, 5 refeições) → `1 3` → `2 4` → *"Limite do plano excedido!"* → `2 2` → *"Limite do plano atingido"*.

### FA3 — Pagamento não autorizado
No pagamento, use o cartão `4000 0000 0000 0000` → *"Pagamento não autorizado"* → `1` para informar outro cartão (`4111 1111
 1111 1111`) ou `2` para desistir (assinatura `CANCELADA`).