# Sistema de Estacionamento - State e Decorator

Trabalho da Parte 1 do projeto final de Padrões de Projeto. O tema sorteado foi **Estacionamento** (entidades Vaga, Veículo e Permanência), com os padrões **State** e **Decorator**.

## Descrição

Aplicação de console em Java que simula um estacionamento pequeno. Tudo fica em memória, sem banco de dados.

- Cada vaga está livre ou ocupada. O que ela aceita fazer depende do estado atual (State).
- Na saída, o valor é calculado a partir das horas de permanência, e serviços extras como lavagem e seguro podem ser somados à tarifa (Decorator).

## Tecnologias e pré-requisitos

- Java 17 ou superior
- Maven 3.8 ou superior (opcional, dá para compilar só com o `javac`)

Não há dependências externas.

## Como executar

Com Maven, na raiz do projeto:

```bash
mvn clean compile exec:java
```

Sem Maven:

```bash
javac -d bin $(find src/main/java -name "*.java")
java -cp bin com.estacionamento.Main
```

## Exemplo de uso

A classe `Main` roda um roteiro fixo, com horários definidos no código para que o resultado seja sempre o mesmo:

1. Cria três vagas livres.
2. Um Gol entra na vaga 1 às 08:00 e um Onix entra na vaga 2 às 09:15.
3. Tenta colocar outro carro na vaga 1 e liberar a vaga 3, que está vazia. As duas operações são recusadas pelo estado da vaga.
4. O Gol sai às 10:30 e paga só a tarifa base.
5. O Onix sai às 14:00 com lavagem e seguro.
6. A vaga 1, já liberada, recebe um novo carro.

Trecho da saída:

```
=== 3. Operacoes invalidas (o State impede) ===
Ocupar a vaga #1, que ja esta ocupada...
  -> Bloqueado: Vaga #1 ja esta ocupada por VW Gol (Placa: ABC-1234).
Liberar a vaga #3, que ja esta livre...
  -> Bloqueado: Vaga #3 ja esta livre e nao pode ser liberada novamente.

=== 5. Saida do Chevrolet Onix (tarifa + lavagem + seguro) ===
+---------------- COMPROVANTE ----------------
| Veiculo : Chevrolet Onix (Placa: XYZ-9876)
| Vaga    : #2
| Entrada : 25/11/2026 09:15
| Saida   : 25/11/2026 14:00
| Itens   : Tarifa base (5 horas x R$ 10,00) + Lavagem (R$ 35,00) + Seguro (R$ 15,00)
| TOTAL   : R$ 100,00
+---------------------------------------------
```

A cobrança é por hora cheia, arredondada para cima: 4h45 vira 5 horas. Valores padrão: R$ 10,00 por hora, lavagem a R$ 35,00 e seguro a R$ 15,00.

## Padrões utilizados

### State

Sem o padrão, a classe `Vaga` precisaria de `if` em cada operação para saber se pode ser ocupada ou liberada. Com o State, cada estado é uma classe e a vaga só repassa a chamada para o estado atual.

- `EstadoVaga`: interface com `ocupar`, `liberar` e `getNome`.
- `VagaLivreState`: aceita um veículo e muda a vaga para ocupada. Liberar lança exceção.
- `VagaOcupadaState`: recusa outro veículo e, ao liberar, volta a vaga para livre.
- `Vaga`: o contexto. Guarda o estado atual e delega `ocupar()` e `liberar()` a ele.

### Decorator

Os serviços extras podem ser combinados de várias formas (só lavagem, só seguro, os dois, nenhum). Criar uma subclasse para cada combinação não escala. Com o Decorator, cada serviço embrulha o anterior e soma seu valor e sua descrição.

- `ServicoPermanencia`: interface com `calcularValor()` e `getDescricao()`.
- `TarifaBase`: componente concreto, calcula horas x valor da hora a partir da `Permanencia`.
- `ServicoDecorator`: classe abstrata que guarda o serviço embrulhado e repassa as chamadas.
- `LavagemDecorator` e `SeguroDecorator`: somam o próprio valor ao do serviço embrulhado.

Exemplo de composição:

```java
ServicoPermanencia servico = new SeguroDecorator(new LavagemDecorator(new TarifaBase(permanencia)));
```

## Uso de IA

- Ferramentas: ChatGPT, Gemini e Claude.
- Onde foram usadas: discussão inicial de como aplicar os dois padrões ao tema, configuração do `pom.xml`, apoio na redação e organização deste README, ajuda na escrita da classe `Main` e revisão do código em busca de erros e inconsistências, com os ajustes conferidos pelo grupo.

## Contribuição dos integrantes

| Integrante | GitHub | Contribuição |
|---|---|---|
| Arthur Locks | [@arthurlockss](https://github.com/arthurlockss) | Criação do repositório, `pom.xml`, `.gitignore`, entidades `Veiculo`, `Vaga` e `Permanencia` e primeira versão do README. |
| Luiz Coral | [@Luizcoral](https://github.com/Luizcoral) | Padrão State: `EstadoVaga`, `VagaLivreState`, `VagaOcupadaState` e ligação com a classe `Vaga`. |
| Bernardo | [@bernardosvent](https://github.com/bernardosvent) | Padrão Decorator: `ServicoPermanencia`, `TarifaBase`, `ServicoDecorator`, `LavagemDecorator` e `SeguroDecorator`. |
| Mateus | [@mateusinacion](https://github.com/mateusinacion) | Classe `Main` com o fluxo completo, testes manuais no console e revisão final do README. |

---

## Parte 2 — Extensão dos Padrões (Equipe Extensora)

### 1. Contextualização

Esta etapa corresponde à Parte 2 do projeto final da disciplina de Design Patterns, na qual uma equipe extensora recebe um projeto desenvolvido por outra equipe e tem como objetivo ampliar suas funcionalidades, exercitando os dois padrões de projeto originalmente atribuídos ao tema.

O sistema recebido consiste em uma aplicação de console desenvolvida em Java para gerenciamento de um estacionamento, utilizando os padrões comportamental State e estrutural Decorator.

A extensão foi desenvolvida a partir da implementação original, preservando suas funcionalidades, sua estrutura arquitetural e o registro das contribuições da equipe dona.

- **Tema:** Sistema de Estacionamento.
- **Padrões de projeto:** State e Decorator.
- **Linguagem:** Java 17.
- **Repositório original:** [arthurlockss/estacionamento-design-patterns](https://github.com/arthurlockss/estacionamento-design-patterns).
- **Repositório da equipe extensora:** [NaiiiLr/estacionamento-design-patterns](https://github.com/NaiiiLr/estacionamento-design-patterns).
- **Branch de desenvolvimento:** `feature/extensao-parte2`.

As funcionalidades descritas nas seções anteriores deste README correspondem à Parte 1 do projeto. As seções seguintes documentam exclusivamente as ampliações realizadas na Parte 2.

---

### 2. Objetivo da extensão

A extensão tem como objetivo aproximar o sistema de estacionamento de situações encontradas em operações reais, acrescentando o gerenciamento de reservas de vagas e ampliando os serviços adicionais disponibilizados aos clientes.

Foram implementadas duas novas funcionalidades principais:

- **Reserva de vagas (State):** inclusão de um novo estado que permite reservar antecipadamente uma vaga para um veículo específico, controlar sua ocupação e cancelar a reserva.
- **Serviço de manobrista (Decorator):** inclusão de um novo serviço adicional que pode ser contratado juntamente com a tarifa de permanência e combinado com os serviços existentes.

Além disso, a classe `Main` foi ampliada para demonstrar as novas funcionalidades em um fluxo integrado, mantendo os cenários originais do sistema.

A proposta não consiste apenas em adicionar funcionalidades isoladas, mas em demonstrar como os padrões de projeto utilizados favorecem a evolução, a organização e a manutenção de uma aplicação orientada a objetos.

---

### 3. Comparativo entre a versão original e a extensão

| Funcionalidade | Parte 1 — Original | Parte 2 — Extensão |
|---|---|---|
| Estados disponíveis | Livre e Ocupada | Livre, Ocupada e Reservada |
| Ocupação de vagas | Permitida quando a vaga está livre | Permitida quando livre ou reservada para o veículo correspondente |
| Reserva antecipada | Não disponível | Implementada |
| Identificação do veículo reservado | Não disponível | Comparação pela placa do veículo |
| Cancelamento de reserva | Não disponível | Realizado pela operação `liberar()` |
| Proteção contra reservas duplicadas | Não disponível | Implementada |
| Proteção contra ocupação indevida | Apenas para vagas ocupadas | Para vagas ocupadas e reservadas |
| Serviço de manobrista | Não disponível | R$ 20,00 por padrão |
| Combinação de serviços | Lavagem e seguro | Lavagem, seguro e manobrista |
| Cenários demonstrativos | 6 etapas | 9 etapas |

---

### 4. Extensão do padrão State

#### 4.1. Problema identificado

Na versão original, uma vaga poderia assumir somente dois estados: livre ou ocupada.

Embora essa implementação atendesse ao fluxo básico de entrada e saída de veículos, não contemplava a possibilidade de reservar antecipadamente uma vaga para determinado cliente.

Sem um estado específico para reservas, seria necessário adicionar controles condicionais à classe `Vaga`, misturando responsabilidades relacionadas à ocupação, à disponibilidade e à reserva.

A extensão utiliza o próprio padrão State para representar esse novo comportamento de maneira organizada e coerente com a arquitetura original.

#### 4.2. Solução implementada

Foi criada a classe `VagaReservadaState`, responsável por representar uma vaga que ainda não está fisicamente ocupada, mas que possui uma reserva vinculada a determinado veículo.

A interface `EstadoVaga` também foi ampliada com a operação `reservar`, permitindo que cada estado concreto determine individualmente se uma reserva pode ou não ser realizada.

O novo contrato da interface é:

```java
public interface EstadoVaga {
    void ocupar(Vaga vaga, Veiculo veiculo);
    void liberar(Vaga vaga);
    void reservar(Vaga vaga, Veiculo veiculo);
    String getNome();
}
```

A classe `Vaga` continua atuando como contexto do padrão State, delegando as operações ao estado atual.

A nova operação segue a mesma abordagem utilizada na implementação original:

```java
public void reservar(Veiculo veiculo) {
    estado.reservar(this, veiculo);
}
```

Dessa forma, a classe `Vaga` não precisa centralizar as regras de reserva em estruturas condicionais. Cada estado é responsável por definir seu próprio comportamento.

#### 4.3. Estados e responsabilidades

| Estado | Ocupar | Reservar | Liberar |
|---|---|---|---|
| `VagaLivreState` | Permitido | Permitido | Bloqueado |
| `VagaOcupadaState` | Bloqueado | Bloqueado | Permitido |
| `VagaReservadaState` | Permitido somente para a placa reservada | Bloqueado | Permitido, cancelando a reserva |

Cada operação inválida relacionada ao estado da vaga é bloqueada por meio de uma `IllegalStateException`, impedindo transições incompatíveis com as regras do estacionamento.

#### 4.4. Diagrama de transição de estados

```mermaid
stateDiagram-v2
    [*] --> Livre

    Livre --> Ocupada : ocupar()
    Livre --> Reservada : reservar()

    Reservada --> Ocupada : ocupar() com a mesma placa
    Reservada --> Livre : liberar() / cancelar reserva

    Ocupada --> Livre : liberar()
```

O diagrama representa as transições válidas entre os três estados disponíveis.

As operações não representadas como transições são bloqueadas conforme as regras de cada estado.

#### 4.5. Regras de negócio da reserva

A funcionalidade de reserva contempla as seguintes regras:

1. Somente vagas livres podem ser reservadas.
2. O veículo informado na reserva não pode ser nulo.
3. A placa do veículo reservado não pode ser nula ou vazia.
4. Uma vaga reservada não pode receber uma segunda reserva.
5. Uma vaga ocupada não pode ser reservada.
6. Uma vaga reservada somente pode ser ocupada por um veículo cuja placa corresponda à placa registrada na reserva.
7. A comparação entre placas não diferencia letras maiúsculas de minúsculas.
8. Ao efetivar uma reserva, a identificação do veículo reservado é removida, o veículo atual é registrado e a vaga passa para o estado Ocupada.
9. Ao cancelar uma reserva, a identificação do veículo reservado é removida e a vaga retorna ao estado Livre.
10. O cancelamento é realizado pela operação `liberar()`, aproveitando o mecanismo de delegação já existente.

As validações de argumentos inválidos utilizam `IllegalArgumentException`, enquanto as operações incompatíveis com o estado atual utilizam `IllegalStateException`.

#### 4.6. Identificação do veículo reservado

A classe `VagaReservadaState` utiliza a placa do veículo para identificar se a ocupação corresponde à reserva realizada anteriormente.

A comparação é feita utilizando o método `equalsIgnoreCase()`:

```java
boolean mesmaPlaca = placaReservada != null
        && placaVeiculo != null
        && placaReservada.equalsIgnoreCase(placaVeiculo);
```

Essa abordagem evita depender da igualdade entre referências de objetos Java.

Assim, dois objetos distintos que representem um veículo com a mesma placa podem ser reconhecidos como correspondentes à mesma reserva.

Caso a placa informada não corresponda à placa reservada, a operação é interrompida, mantendo a vaga em seu estado atual.

#### 4.7. Alterações na classe Vaga

Para permitir o armazenamento e o gerenciamento das reservas, a classe `Vaga` recebeu os seguintes elementos:

| Elemento | Responsabilidade |
|---|---|
| `veiculoReservado` | Armazena o veículo vinculado à reserva |
| `reservar(Veiculo)` | Delega a solicitação de reserva ao estado atual |
| `getVeiculoReservado()` | Retorna o veículo reservado |
| `setVeiculoReservado()` | Permite atualizar ou remover o veículo reservado durante as transições |
| `estaReservada()` | Verifica se existe um veículo reservado |
| `toString()` | Exibe o estado da vaga e identifica o veículo reservado ou ocupante |

Os atributos `veiculoAtual` e `veiculoReservado` representam informações distintas: o primeiro identifica quem está efetivamente ocupando a vaga, enquanto o segundo identifica quem possui uma reserva ainda não efetivada.

#### 4.8. Exemplo de utilização

```java
Vaga vaga = new Vaga(1);

Veiculo argo = new Veiculo("GHI-1020", "Fiat Argo");

vaga.reservar(argo);

// Estado atual: Reservada

vaga.ocupar(argo);

// Estado atual: Ocupada

vaga.liberar();

// Estado atual: Livre
```

Exemplo de cancelamento de reserva:

```java
Vaga vaga = new Vaga(2);

Veiculo corolla = new Veiculo("JKL-3040", "Toyota Corolla");

vaga.reservar(corolla);

// Estado atual: Reservada

vaga.liberar();

// Estado atual: Livre
```

#### 4.9. Justificativa arquitetural

A utilização do padrão State permite encapsular as regras de comportamento de cada estado em classes independentes.

A implementação do novo estado exigiu a ampliação da interface `EstadoVaga` e a adaptação dos estados existentes ao novo contrato. Entretanto, as regras de reserva permanecem distribuídas entre os estados concretos, sem concentrar todas as decisões na classe de contexto.

Essa abordagem apresenta os seguintes benefícios:

- Separação das responsabilidades de cada estado.
- Maior clareza nas transições.
- Reutilização das operações existentes.
- Redução da necessidade de condicionais centralizadas.
- Facilidade de manutenção das regras de negócio.
- Possibilidade de incorporar novos estados futuramente.

---

### 5. Extensão do padrão Decorator

#### 5.1. Problema identificado

Na versão original, o sistema disponibilizava dois serviços adicionais à permanência do veículo: lavagem e seguro.

Apesar de atender às funcionalidades inicialmente propostas, o estacionamento não oferecia um serviço de manobrista.

Uma implementação baseada exclusivamente em subclasses para representar combinações de serviços poderia gerar um crescimento desnecessário da quantidade de classes conforme novos serviços fossem adicionados.

A arquitetura original já utilizava o padrão Decorator para solucionar esse problema. Portanto, a extensão aproveita essa estrutura para adicionar o novo serviço sem modificar os decoradores existentes.

#### 5.2. Solução implementada

Foi criada a classe `ManobristaDecorator`, que estende a classe abstrata `ServicoDecorator`.

O novo decorador encapsula um objeto do tipo `ServicoPermanencia` e acrescenta o valor e a descrição do serviço de manobrista ao serviço anteriormente encapsulado.

A classe utiliza a mesma interface e a mesma estrutura de composição dos serviços já existentes.

```java
public class ManobristaDecorator extends ServicoDecorator
```

O valor padrão definido para o serviço é:

```java
public static final double VALOR_PADRAO = 20.0;
```

O cálculo do valor é realizado pela soma do serviço encapsulado com o valor adicional do manobrista:

```java
@Override
public double calcularValor() {
    return super.calcularValor() + valorManobrista;
}
```

A descrição também é ampliada, preservando os itens anteriores e acrescentando a identificação e o valor do novo serviço.

O valor monetário é formatado utilizando o locale brasileiro (`pt-BR`), mantendo a apresentação consistente com os demais decoradores.

#### 5.3. Estrutura do padrão Decorator

```mermaid
classDiagram
    class ServicoPermanencia {
        <<interface>>
        +calcularValor() double
        +getDescricao() String
    }

    class TarifaBase {
        +calcularValor() double
        +getDescricao() String
    }

    class ServicoDecorator {
        <<abstract>>
        #servicoDecorado : ServicoPermanencia
        +calcularValor() double
        +getDescricao() String
    }

    class LavagemDecorator
    class SeguroDecorator

    class ManobristaDecorator {
        -valorManobrista : double
        +calcularValor() double
        +getDescricao() String
        +getValorManobrista() double
    }

    ServicoPermanencia <|.. TarifaBase
    ServicoPermanencia <|.. ServicoDecorator

    ServicoDecorator --> ServicoPermanencia : encapsula

    ServicoDecorator <|-- LavagemDecorator
    ServicoDecorator <|-- SeguroDecorator
    ServicoDecorator <|-- ManobristaDecorator
```

A estrutura demonstra que o novo serviço mantém o mesmo contrato dos componentes existentes, permitindo sua utilização de maneira intercambiável.

#### 5.4. Construtores e validações

O novo decorador disponibiliza dois construtores.

**Utilização do valor padrão:**

```java
ServicoPermanencia servico =
        new ManobristaDecorator(new TarifaBase(permanencia));
```

Nesse caso, são acrescentados R$ 20,00 ao valor da permanência.

**Utilização de um valor personalizado:**

```java
ServicoPermanencia servico =
        new ManobristaDecorator(
                new TarifaBase(permanencia), 30.0
        );
```

Nesse exemplo, o serviço de manobrista acrescenta R$ 30,00 à tarifa base.

A classe possui uma validação que impede a utilização de valores negativos:

```java
if (valorManobrista < 0) {
    throw new IllegalArgumentException(
        "O valor do manobrista nao pode ser negativo."
    );
}
```

O valor zero é permitido pela implementação.

Além disso, a validação existente na classe `ServicoDecorator` impede que o serviço encapsulado seja nulo.

#### 5.5. Valores dos serviços

| Serviço | Valor padrão |
|---|---:|
| Tarifa base | R$ 10,00 por hora |
| Lavagem | R$ 35,00 |
| Seguro | R$ 15,00 |
| Manobrista | R$ 20,00 |

Os valores de permanência, lavagem e seguro foram preservados conforme a implementação original.

#### 5.6. Composição dos serviços

O serviço de manobrista pode ser combinado com os demais serviços sem exigir alterações nas classes existentes.

```java
ServicoPermanencia servico = new TarifaBase(permanencia);

servico = new LavagemDecorator(servico);
servico = new SeguroDecorator(servico);
servico = new ManobristaDecorator(servico);
```

A composição também pode ser realizada diretamente:

```java
ServicoPermanencia servico =
    new ManobristaDecorator(
        new SeguroDecorator(
            new LavagemDecorator(
                new TarifaBase(permanencia)
            )
        )
    );
```

O fluxo de composição ocorre da seguinte maneira:

```mermaid
flowchart LR
    A["TarifaBase"] --> B["Lavagem + R$ 35"]
    B --> C["Seguro + R$ 15"]
    C --> D["Manobrista + R$ 20"]
    D --> E["Valor total"]
```

Cada decorador acrescenta sua própria responsabilidade ao objeto encapsulado, preservando o comportamento dos componentes anteriores.

#### 5.7. Exemplos de cálculo

Considerando uma permanência de duas horas:

| Combinação de serviços | Cálculo | Total |
|---|---|---:|
| Somente tarifa base | 2 x R$ 10,00 | R$ 20,00 |
| Tarifa + lavagem | R$ 20,00 + R$ 35,00 | R$ 55,00 |
| Tarifa + seguro | R$ 20,00 + R$ 15,00 | R$ 35,00 |
| Tarifa + manobrista | R$ 20,00 + R$ 20,00 | R$ 40,00 |
| Tarifa + lavagem + seguro | R$ 20,00 + R$ 35,00 + R$ 15,00 | R$ 70,00 |
| Tarifa + lavagem + manobrista | R$ 20,00 + R$ 35,00 + R$ 20,00 | R$ 75,00 |
| Tarifa + seguro + manobrista | R$ 20,00 + R$ 15,00 + R$ 20,00 | R$ 55,00 |
| Todos os serviços | R$ 20,00 + R$ 35,00 + R$ 15,00 + R$ 20,00 | R$ 90,00 |

A inclusão do manobrista amplia de quatro para oito as combinações possíveis, considerando cada serviço adicional contratado no máximo uma vez, sem a necessidade de criar uma classe específica para cada combinação.

#### 5.8. Justificativa arquitetural

A implementação do manobrista evidencia a capacidade de extensão proporcionada pelo padrão Decorator.

Não foi necessário modificar as seguintes classes:

- `ServicoPermanencia`;
- `ServicoDecorator`;
- `TarifaBase`;
- `LavagemDecorator`;
- `SeguroDecorator`.

A inclusão da nova funcionalidade foi realizada por meio da criação de um novo decorador concreto, reutilizando a estrutura e o contrato existentes.

Essa abordagem está diretamente relacionada ao princípio Aberto/Fechado (Open/Closed Principle), segundo o qual componentes devem estar abertos para extensão e fechados para modificações desnecessárias.

---

### 6. Integração das funcionalidades na classe Main

A classe `Main` foi ampliada para demonstrar o funcionamento integrado dos dois padrões de projeto.

Os seis cenários existentes na versão original foram preservados, garantindo que a demonstração continue contemplando o comportamento anteriormente implementado.

Foram acrescentadas três novas etapas, totalizando nove etapas de execução.

| Etapa | Descrição | Classificação |
|---|---|---|
| 1 | Inicialização das três vagas | Original |
| 2 | Entrada dos veículos Gol e Onix | Original |
| 3 | Tentativas de operações inválidas | Original |
| 4 | Saída do Gol utilizando somente a tarifa base | Original |
| 5 | Saída do Onix com lavagem e seguro | Original |
| 6 | Reutilização da vaga liberada pelo Gol | Original |
| 7 | Reserva de vaga e bloqueio de operações inválidas | Extensão — State |
| 8 | Efetivação e cancelamento de reservas | Extensão — State |
| 9 | Saída de veículos com serviço de manobrista | Extensão — Decorator |

Também foi criado o método auxiliar `registrarReserva()`, responsável por solicitar a reserva e apresentar a operação realizada no console.

Os métodos existentes de entrada, saída, emissão de comprovantes e tratamento de operações inválidas foram reutilizados nos novos cenários.

#### 6.1. Etapa 7 — Reserva de vaga e bloqueios

Após a execução dos cenários originais, a vaga 1 está ocupada pelo Hyundai HB20, enquanto as vagas 2 e 3 estão livres.

O sistema realiza a reserva da vaga 2 para o Fiat Argo, de placa `GHI-1020`.

Em seguida, são demonstradas três operações inválidas:

- Tentativa de reservar novamente a vaga 2 para o Toyota Corolla.
- Tentativa de ocupar a vaga 2 com o Toyota Corolla.
- Tentativa de reservar a vaga 1, que já está ocupada pelo Hyundai HB20.

Todas essas operações devem ser bloqueadas, preservando os estados das vagas.

#### 6.2. Etapa 8 — Efetivação e cancelamento

O Fiat Argo, veículo correspondente à reserva, ocupa a vaga 2 às 15h30.

A vaga deixa de estar reservada e passa para o estado Ocupada, iniciando uma nova permanência.

Posteriormente, a vaga 3 é reservada para o Toyota Corolla, de placa `JKL-3040`.

O sistema cancela essa reserva utilizando o método `liberar()`, fazendo com que a vaga 3 retorne ao estado Livre.

#### 6.3. Etapa 9 — Saída com manobrista

A última etapa demonstra duas formas de utilização do novo decorador:

- Fiat Argo: tarifa base e serviço de manobrista.
- Hyundai HB20: tarifa base, lavagem, seguro e manobrista.

Os respectivos comprovantes apresentam a descrição dos serviços, seus valores e o total calculado.

Ao finalizar as permanências, as vagas ocupadas são liberadas pelo mecanismo do padrão State.

Dessa forma, o fluxo demonstrativo integra o gerenciamento de estados das vagas com a composição dos serviços adicionais.

---

### 7. Arquivos adicionados e modificados

A extensão preservou a organização de pacotes estabelecida pela equipe original.

#### 7.1. Estrutura atualizada do projeto

```text
estacionamento-design-patterns/
├── .gitignore
├── README.md
├── pom.xml
└── src/
    └── main/
        └── java/
            └── com/
                └── estacionamento/
                    ├── Main.java
                    ├── decorator/
                    │   ├── LavagemDecorator.java
                    │   ├── ManobristaDecorator.java
                    │   ├── SeguroDecorator.java
                    │   ├── ServicoDecorator.java
                    │   ├── ServicoPermanencia.java
                    │   └── TarifaBase.java
                    ├── model/
                    │   ├── Permanencia.java
                    │   ├── Vaga.java
                    │   └── Veiculo.java
                    └── state/
                        ├── EstadoVaga.java
                        ├── VagaLivreState.java
                        ├── VagaOcupadaState.java
                        └── VagaReservadaState.java
```

#### 7.2. Detalhamento das alterações

| Arquivo | Alteração | Descrição |
|---|---|---|
| [`VagaReservadaState.java`](src/main/java/com/estacionamento/state/VagaReservadaState.java) | Adicionado | Implementa o novo estado de reserva, suas validações e transições |
| [`EstadoVaga.java`](src/main/java/com/estacionamento/state/EstadoVaga.java) | Modificado | Amplia o contrato dos estados com a operação `reservar()` |
| [`VagaLivreState.java`](src/main/java/com/estacionamento/state/VagaLivreState.java) | Modificado | Permite a reserva de uma vaga livre e valida o veículo informado |
| [`VagaOcupadaState.java`](src/main/java/com/estacionamento/state/VagaOcupadaState.java) | Modificado | Impede a reserva de vagas ocupadas |
| [`Vaga.java`](src/main/java/com/estacionamento/model/Vaga.java) | Modificado | Armazena o veículo reservado, delega a reserva e atualiza a representação da vaga |
| [`ManobristaDecorator.java`](src/main/java/com/estacionamento/decorator/ManobristaDecorator.java) | Adicionado | Implementa o serviço adicional de manobrista |
| [`Main.java`](src/main/java/com/estacionamento/Main.java) | Modificado | Integra as novas funcionalidades aos cenários demonstrativos |
| [`README.md`](README.md) | Modificado | Documenta a extensão, as decisões arquiteturais, os procedimentos de teste e as contribuições individuais |

Não houve necessidade de adicionar dependências externas ou modificar o arquivo `pom.xml`.

As entidades `Veiculo` e `Permanencia`, assim como os componentes originais do padrão Decorator, permaneceram inalteradas.

---

### 8. Como executar a extensão

#### 8.1. Pré-requisitos

- Git;
- Java JDK 17 ou superior;
- Apache Maven 3.8 ou superior (opcional).

Para verificar as ferramentas instaladas:

```bash
git --version
java -version
javac -version
mvn -version
```

O Maven é necessário somente caso seja escolhida a execução por meio dele.

#### 8.2. Clonagem do repositório

Para executar especificamente a versão desenvolvida pela equipe extensora:

```bash
git clone -b feature/extensao-parte2 https://github.com/NaiiiLr/estacionamento-design-patterns.git
```

Acesse o diretório do projeto:

```bash
cd estacionamento-design-patterns
```

Verifique a branch atual:

```bash
git branch --show-current
```

Resultado esperado:

```text
feature/extensao-parte2
```

#### 8.3. Execução utilizando Maven

Na raiz do projeto, execute:

```bash
mvn clean compile exec:java
```

Esse comando realiza a limpeza dos arquivos de compilação anteriores, compila as classes Java e executa a classe `com.estacionamento.Main`.

#### 8.4. Execução sem Maven — Linux, macOS ou Git Bash

```bash
javac -encoding UTF-8 -d bin $(find src/main/java -name "*.java")
java -cp bin com.estacionamento.Main
```

#### 8.5. Execução sem Maven — Windows PowerShell

```powershell
$arquivos = Get-ChildItem -Path src/main/java -Recurse -Filter *.java | Select-Object -ExpandProperty FullName

javac -encoding UTF-8 -d bin $arquivos

java -cp bin com.estacionamento.Main
```

#### 8.6. Execução por uma IDE

Também é possível abrir o projeto em uma IDE, como IntelliJ IDEA, Eclipse ou Visual Studio Code com suporte a Java.

Após configurar o JDK 17 ou superior, basta localizar o arquivo:

```text
src/main/java/com/estacionamento/Main.java
```

Em seguida, execute o método `main()`.

A aplicação não exige interação pelo teclado. Os cenários são executados sequencialmente, utilizando veículos e horários previamente definidos no código.

---

### 9. Como testar as funcionalidades

A validação da extensão pode ser realizada por meio da execução da classe `Main` e da conferência dos resultados apresentados no console.

Os horários utilizados são fixos, permitindo reproduzir os mesmos cenários e comparar os resultados obtidos com os resultados esperados.

#### 9.1. Cenários de teste do padrão State

| ID | Cenário | Etapa | Resultado esperado |
|---|---|---|---|
| ST-01 | Reservar uma vaga livre para o Fiat Argo | 7 | Vaga 2 passa para Reservada |
| ST-02 | Reservar novamente uma vaga já reservada | 7 | Operação bloqueada |
| ST-03 | Ocupar uma vaga reservada com outro veículo | 7 | Operação bloqueada |
| ST-04 | Reservar uma vaga ocupada pelo HB20 | 7 | Operação bloqueada |
| ST-05 | Ocupar uma vaga com o veículo correspondente à reserva | 8 | Vaga 2 passa para Ocupada |
| ST-06 | Reservar uma vaga livre para o Toyota Corolla | 8 | Vaga 3 passa para Reservada |
| ST-07 | Cancelar a reserva do Toyota Corolla | 8 | Vaga 3 retorna para Livre |
| ST-08 | Liberar a vaga após a saída do Fiat Argo | 9 | Vaga 2 retorna para Livre |
| ST-09 | Liberar a vaga após a saída do HB20 | 9 | Vaga 1 retorna para Livre |

#### 9.2. Saída esperada — Reserva de vaga

Ao executar a etapa 7, o console deverá apresentar informações equivalentes às seguintes:

```text
=== 7. Reserva de vaga e bloqueios (VagaReservadaState) ===

Reserva: Fiat Argo (Placa: GHI-1020) na vaga #2

  Vaga #1 [Ocupada por Hyundai HB20 (Placa: DEF-5678)]
  Vaga #2 [Reservada para Fiat Argo (Placa: GHI-1020)]
  Vaga #3 [Livre]
```

As tentativas de operações inválidas devem ser identificadas com a mensagem `Bloqueado`.

```text
Reservar a vaga #2, que ja esta reservada...
  -> Bloqueado: Vaga #2 ja esta reservada para Fiat Argo (Placa: GHI-1020).
```

A ocorrência dessas mensagens é esperada e demonstra a atuação das regras de negócio. As exceções são tratadas pela classe `Main`, permitindo a continuidade da execução.

#### 9.3. Saída esperada — Cancelamento de reserva

Durante a etapa 8, após o cancelamento da reserva do Toyota Corolla, a vaga 3 deverá retornar ao estado Livre.

```text
Cancelando reserva da vaga #3...

  Vaga #1 [Ocupada por Hyundai HB20 (Placa: DEF-5678)]
  Vaga #2 [Ocupada por Fiat Argo (Placa: GHI-1020)]
  Vaga #3 [Livre]
```

Esse comportamento demonstra a transição de Reservada para Livre e a remoção da identificação do veículo reservado.

#### 9.4. Cenários de teste do padrão Decorator

| ID | Cenário | Etapa | Resultado esperado |
|---|---|---|---|
| DC-01 | Calcular somente a tarifa base do Gol | 4 | R$ 30,00 |
| DC-02 | Calcular tarifa, lavagem e seguro do Onix | 5 | R$ 100,00 |
| DC-03 | Calcular tarifa e manobrista do Fiat Argo | 9 | R$ 40,00 |
| DC-04 | Calcular tarifa, lavagem, seguro e manobrista do HB20 | 9 | R$ 100,00 |
| DC-05 | Conferir a descrição do novo serviço | 9 | Manobrista identificado no comprovante |
| DC-06 | Conferir a composição de todos os serviços | 9 | Todos os adicionais identificados e somados corretamente |

#### 9.5. Conferência dos valores das permanências

O sistema mantém a regra original de cobrança por hora, com arredondamento para cima das frações de hora e cobrança mínima de uma hora.

| Veículo | Entrada | Saída | Permanência real | Horas cobradas | Tarifa base | Adicionais | Total esperado |
|---|---|---|---|---:|---:|---:|---:|
| VW Gol | 08:00 | 10:30 | 2h30 | 3 | R$ 30,00 | R$ 0,00 | R$ 30,00 |
| Chevrolet Onix | 09:15 | 14:00 | 4h45 | 5 | R$ 50,00 | R$ 50,00 | R$ 100,00 |
| Fiat Argo | 15:30 | 17:15 | 1h45 | 2 | R$ 20,00 | R$ 20,00 | R$ 40,00 |
| Hyundai HB20 | 15:00 | 17:30 | 2h30 | 3 | R$ 30,00 | R$ 70,00 | R$ 100,00 |

#### 9.6. Comprovante esperado — Fiat Argo

```text
+---------------- COMPROVANTE ----------------
| Veiculo : Fiat Argo (Placa: GHI-1020)
| Vaga    : #2
| Entrada : 25/11/2026 15:30
| Saida   : 25/11/2026 17:15
| Itens   : Tarifa base (2 horas x R$ 10,00) + Manobrista (R$ 20,00)
| TOTAL   : R$ 40,00
+---------------------------------------------

Vaga #2 agora esta: Livre
```

Memória de cálculo:

```text
Permanência real: 1 hora e 45 minutos
Horas cobradas: 2 horas

Tarifa base:  2 x R$ 10,00 = R$ 20,00
Manobrista:                 R$ 20,00
------------------------------------
Total:                      R$ 40,00
```

#### 9.7. Comprovante esperado — Hyundai HB20

```text
+---------------- COMPROVANTE ----------------
| Veiculo : Hyundai HB20 (Placa: DEF-5678)
| Vaga    : #1
| Entrada : 25/11/2026 15:00
| Saida   : 25/11/2026 17:30
| Itens   : Tarifa base (3 horas x R$ 10,00) + Lavagem (R$ 35,00) + Seguro (R$ 15,00) + Manobrista (R$ 20,00)
| TOTAL   : R$ 100,00
+---------------------------------------------

Vaga #1 agora esta: Livre
```

Memória de cálculo:

```text
Permanência real: 2 horas e 30 minutos
Horas cobradas: 3 horas

Tarifa base:  3 x R$ 10,00 = R$ 30,00
Lavagem:                    R$ 35,00
Seguro:                     R$ 15,00
Manobrista:                 R$ 20,00
------------------------------------
Total:                      R$ 100,00
```

#### 9.8. Testes complementares

Além dos cenários executados automaticamente pela classe `Main`, as seguintes situações podem ser verificadas manualmente por meio de chamadas isoladas às classes:

| Cenário complementar | Resultado esperado |
|---|---|
| Reservar uma vaga informando um veículo nulo | `IllegalArgumentException` |
| Reservar uma vaga com placa nula | `IllegalArgumentException` |
| Reservar uma vaga com placa vazia | `IllegalArgumentException` |
| Ocupar uma vaga reservada utilizando um objeto diferente com a mesma placa | Operação permitida |
| Ocupar uma vaga reservada utilizando a mesma placa com letras minúsculas | Operação permitida |
| Criar um manobrista com valor personalizado de R$ 30,00 | Acréscimo de R$ 30,00 |
| Criar um manobrista com valor negativo | `IllegalArgumentException` |
| Criar um manobrista com valor zero | Nenhum acréscimo à tarifa |
| Criar um decorador sem serviço encapsulado | `IllegalArgumentException` |

Esses casos complementares não fazem parte do roteiro fixo da classe `Main`, mas permitem verificar individualmente as validações implementadas.

#### 9.9. Testes de regressão

Para verificar a preservação das funcionalidades originais, devem ser conferidos também os seis primeiros cenários da aplicação.

Os resultados esperados são:

- Inicialização das vagas no estado Livre.
- Ocupação de vagas por veículos.
- Bloqueio da ocupação de vagas já ocupadas.
- Bloqueio da liberação de vagas livres.
- Cálculo da tarifa base.
- Composição dos serviços de lavagem e seguro.
- Liberação e reutilização das vagas.

A extensão deve permitir que esses comportamentos continuem funcionando juntamente com as novas funcionalidades.

---

### 10. Contribuição dos integrantes — Equipe extensora

A equipe extensora organizou o desenvolvimento por responsabilidade técnica, distribuindo a implementação dos padrões de projeto, a integração das funcionalidades e a documentação.

| Integrante | GitHub | Responsabilidade | Contribuição |
|---|---|---|---|
| Ian | [@NaiiiLr](https://github.com/NaiiiLr) | Extensão do State | Implementação de `VagaReservadaState`, ampliação da interface `EstadoVaga`, adaptação dos estados existentes e inclusão do gerenciamento de reservas na classe `Vaga` |
| Cristoffer Martins | [@cristoffer21](https://github.com/cristoffer21) | Extensão do Decorator | Implementação de `ManobristaDecorator`, incluindo cálculo do valor adicional, descrição do serviço, construtores com valores padrão e personalizados, validações e composição com os decoradores existentes. Registro inicial da contribuição no README |
| Nathan Henrique Frassetto | [@NathanHF](https://github.com/NathanHF) | Integração e classe Main | Ampliação da classe `Main`, preservação dos seis cenários originais e implementação dos novos cenários demonstrativos de reserva, bloqueio, efetivação, cancelamento e composição do serviço de manobrista |
| Ryan Candeu Amboni | [@ryancandeu](https://github.com/ryancandeu) | Documentação técnica | Comparação entre a implementação original e a extensão, elaboração e organização do README, diagramas, exemplos de código, instruções de execução, cenários de teste, resultados esperados e registro das contribuições individuais |

---

### 11. Conclusão

A extensão do sistema de estacionamento demonstra a aplicação prática dos padrões State e Decorator na evolução de um projeto existente.

Com o padrão State, foi possível ampliar o ciclo de vida das vagas, incorporando reservas, validações específicas e novas transições de estado, mantendo a responsabilidade de cada comportamento encapsulada em sua respectiva classe.

Com o padrão Decorator, foi possível incorporar o serviço de manobrista à estrutura de cobrança existente, permitindo novas combinações de serviços sem modificar os decoradores anteriormente implementados.

A ampliação da classe `Main` integra as duas funcionalidades em um fluxo demonstrativo que contempla situações válidas, bloqueios de operações incompatíveis, cancelamento de reservas e composição dinâmica de serviços.

O trabalho evidencia a importância dos padrões de projeto para a organização, reutilização e manutenção de sistemas orientados a objetos, demonstrando como uma arquitetura previamente estruturada pode ser ampliada de maneira incremental.

A proposta atende ao objetivo de exercitar os dois padrões de projeto atribuídos ao tema, preservando a estrutura, as funcionalidades e a autoria da implementação original.