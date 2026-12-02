# Fração T2 - Proposta de Tomadas e Iluminação

Este documento apresenta uma proposta inicial para uma fração T2 com:

- dois quartos;
- uma sala comum;
- uma cozinha;
- uma casa de banho;
- uma varanda;
- uma potência contratada de 6,9 kVA.

As quantidades são preliminares e devem ser confirmadas pelo mobiliário, pelos equipamentos do cliente e pelas dimensões reais da planta.

## Potência e corrente da entrada

Para uma alimentação monofásica a 230 V:

```text
I = P / U
I = 6900 / 230
I = 30 A
```

A corrente teórica da entrada é de aproximadamente 30 A. A potência disponível deve ser distribuída pelos circuitos finais e pelos fatores de simultaneidade aplicáveis.

## Tomadas propostas

| Divisão | Tomadas sugeridas |
|---|---:|
| Sala comum | 5 |
| Quarto 1 | 4 |
| Quarto 2 | 4 |
| Cozinha | 6 gerais |
| Casa de banho | 1 fora dos volumes restritos |
| Varanda/corredor | 1 |
| Total | 21 |

Estas tomadas não incluem equipamentos fixos como:

- forno;
- placa;
- máquina de lavar roupa;
- máquina de lavar loiça;
- frigorífico;
- secador;
- termoacumulador;
- climatização.

## Pontos de luz propostos

| Divisão | Pontos de luz sugeridos |
|---|---:|
| Sala comum | 2 |
| Quarto 1 | 1 |
| Quarto 2 | 1 |
| Cozinha | 2 |
| Casa de banho | 1 |
| Corredor | 1 |
| Total | 8 |

A varanda pode ter iluminação exterior própria, dependendo da instalação real e da acessibilidade da área.

## Organização dos circuitos

Exemplo de divisão:

| Circuito | Utilização | Proteção inicial | Secção indicativa |
|---|---|---:|---:|
| C1 | Iluminação | 10 A | 1,5 mm² |
| C2 | Tomadas da sala e varanda | 16 A | 2,5 mm² |
| C3 | Tomadas dos quartos | 16 A | 2,5 mm² |
| C4 | Tomadas da cozinha | 16 A | 2,5 mm² |
| C5 | Forno | Conforme catálogo | A calcular |
| C6 | Placa | Conforme catálogo | A calcular |
| C7 | Máquina de lavar/loiça | Conforme catálogo | A calcular |
| C8 | Climatização | Conforme catálogo | A calcular |
| C9 | Termoacumulador | Conforme catálogo | A calcular |

As secções indicadas são apenas exemplos comuns. Devem ser verificadas pelo método de instalação, comprimento, fatores de correção, corrente admissível, curto-circuito e queda de tensão.

Os circuitos finais não devem, em regra, alimentar mais de oito pontos de utilização em habitação. O ficheiro da RTIEBT indica esta recomendação na [Secção 801.5.3](../../Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=589).

## Tomadas da sala

Colocar tomadas junto:

- ao sofá;
- à televisão;
- às zonas de trabalho;
- às paredes úteis;
- à varanda, se existir utilização exterior.

Sugestão: cinco tomadas distribuídas pelas paredes.

## Tomadas dos quartos

Cada quarto pode ter:

- duas tomadas junto à cama;
- uma tomada junto à secretária;
- uma tomada adicional num local útil.

Sugestão por quarto: quatro tomadas.

## Tomadas da cozinha

Cada equipamento deve ser identificado:

- frigorífico;
- máquina de lavar loiça;
- máquina de lavar roupa;
- forno;
- placa;
- torradeira ou outros aparelhos;
- micro-ondas.

As tomadas gerais da banca podem ser distribuídas ao longo da parede, mas os equipamentos fixos devem preferencialmente ser ligados por circuitos próprios.

## Casa de banho

A casa de banho deve ser dividida pelos volumes da Secção 701 da RTIEBT:

- Volume 0;
- Volume 1;
- Volume 2;
- Volume 3;
- Volume exterior.

Regras gerais:

- não colocar tomadas nos volumes proibidos;
- usar equipamento adequado ao volume;
- aplicar proteção diferencial de alta sensibilidade;
- considerar o condutor de proteção;
- verificar ligação equipotencial suplementar;
- aplicar IP apropriado;
- separar o termoacumulador ou outro equipamento fixo no circuito adequado.

O [Quadro 701GA](../../Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=443) apresenta as condições externas dos volumes das casas de banho.

## Varanda

Na varanda:

- usar uma tomada exterior adequada;
- usar grau de proteção IP compatível com chuva e humidade;
- usar proteção diferencial;
- confirmar se a varanda é exterior abrigada ou não protegida;
- não usar uma tomada interior sem proteção complementar.

## Cálculo da potência dos aparelhos

A relação geral entre potência e corrente é:

```text
I = P / U
```

Para uma alimentação monofásica de 230 V.

### Forno

Exemplo de forno com 2500 W:

```text
I = 2500 / 230
I = 10,87 A
```

### Máquina de lavar

Exemplo de máquina de lavar com 2300 W:

```text
I = 2300 / 230
I = 10 A
```

### Termoacumulador

Exemplo de termoacumulador com 1800 W:

```text
I = 1800 / 230
I = 7,83 A
```

### Placa monofásica

Exemplo de placa monofásica com 3000 W:

```text
I = 3000 / 230
I = 13,04 A
```

Esta placa pode exigir um circuito próprio protegido de acordo com o catálogo e a simultaneidade dos elementos.

### Placa trifásica

Exemplo de placa trifásica com 7000 W a 400 V:

```text
I = 7000 / (sqrt(3) × 400)
I = 10,10 A
```

Neste caso, é necessário:

- alimentação trifásica;
- proteção por três pólos;
- condutor neutro apenas se necessário;
- ligação das fases equilibrada;
- verificação da potência contratada.

## Potência teórica de um circuito

Para um disjuntor monofásico de 16 A:

```text
P = U × I
P = 230 × 16
P = 3680 VA
```

Esta é apenas a capacidade teórica do disjuntor. Não significa que se devam ligar simultaneamente equipamentos até 3680 VA em todos os circuitos.

## Proteção diferencial

Todos os circuitos de tomadas devem ser analisados para:

- proteção contra choques elétricos;
- proteção diferencial;
- sensibilidade não superior a 30 mA;
- proteção individual ou agrupada conforme a solução;
- verificação da continuidade do condutor PE;
- verificação da corrente de defeito;
- seletividade.

Equipamentos fixos que apresentem potenciais riscos também podem exigir circuitos separados.

## Iluminação

São necessários circuitos separados para:

- iluminação normal;
- iluminação exterior;
- iluminação da casa de banho;
- iluminação da varanda;
- iluminação da segurança, se aplicável.

Os interruptores devem ser colocados junto às entradas das divisões e as tomadas não devem depender da iluminação para funcionar.

## Cálculo final necessário

Antes da entrega do projeto, deve ser criada uma tabela com:

| Campo | Informação |
|---|---|
| Equipamento | Nome e local |
| Potência | Em watts ou volt-amperes |
| Corrente | Em amperes |
| Circuito | Código do circuito |
| Comprimento | Comprimento real |
| Método de instalação | Embebida, à vista, conduta, etc. |
| Secção | Secção dos condutores |
| Proteção | Disjuntor e diferencial |
| Fatores de correção | Temperatura, agrupamento, isolamento |
| Queda de tensão | Percentagem e valor final |
| Tomada | Corrente estipulada e tipo |
| IP | Grau de proteção |
| Observações | Equipamento fixo ou móvel |

## Conclusão provisória

Uma solução inicial para esta fração pode ser:

- 21 tomadas;
- 8 pontos de luz;
- circuitos separados para iluminação e tomadas;
- circuitos individuais para forno, placa, máquina de lavar, termoacumulador e climatização;
- proteção diferencial de 30 mA;
- tomada exterior protegida na varanda;
- regras especiais da casa de banho;
- cálculo final de potência, correntes, secções e quedas de tensão.

Esta proposta não substitui o cálculo da carga da fração nem o dimensionamento dos circuitos específicos.
