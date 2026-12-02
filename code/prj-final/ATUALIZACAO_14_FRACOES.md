# Atualização com 14 Frações

Esta nota atualiza os cálculos com base na planta fornecida.

## Dados confirmados

- Número de frações residenciais: 14.
- Frações: C, D, E, F, G, H, I, J, K, L, M, N, O e P.
- Número de lugares da cave: 14.
- Potência residencial considerada no exemplo: 6,9 kVA por fração.

## Potência residencial instalada

```text
P instalada = 14 × 6,9
P instalada = 96,6 kVA
```

## Potência residencial simultânea

Usando o coeficiente de simultaneidade 0,56 apresentado no ficheiro do exemplo:

```text
P simultânea = 14 × 6,9 × 0,56
P simultânea = 54,096 kVA
```

A corrente teórica associada a uma alimentação trifásica de 400 V é:

```text
I = P / (√3 × U)
I = 54,096 × 1000 / (√3 × 400)
I ≈ 78,0 A
```

O ficheiro de exemplo apresenta 84 A e uma potência de 95,5 kVA. Essa diferença deve ser resolvida antes da entrega.

Possíveis causas a confirmar:

- adição da potência dos serviços comuns;
- potência diferente das habitações;
- arredondamento da potência contratada;
- fator de simultaneidade ou fórmulas diferentes;
- consideração de lojas ou outros serviços;
- erro de cálculo na folha fornecida.

Não se deve copiar 95,5 kVA ou 84 A sem demonstrar a origem dos valores.

## Potências adotadas para as lojas

Para avançar o dimensionamento, adota-se:

| Espaço | Potência adotada |
|---|---:|
| Loja A — maior, com arrumos | 20,7 kVA |
| Loja B — menor | 13,8 kVA |
| Total comercial | 34,5 kVA |

A diferença resulta da maior área e da existência de arrumos na Loja A. As áreas
de arrumos não representam, por si só, uma carga elétrica, mas justificam prever
mais iluminação, tomadas e flexibilidade para os equipamentos da atividade.

```text
P comercial = 20,7 + 13,8
P comercial = 34,5 kVA
```

Com os restantes valores preliminares da folha, incluindo 17,25 kVA de serviços
comuns, 0,8 kW de iluminação da cave e três tomadas de 3,68 kVA, obtém-se:

```text
P instalada total = 160,19 kVA
P simultânea preliminar = 117,686 kVA
I trifásica preliminar = 117,686 × 1000 / (√3 × 400)
I trifásica preliminar ≈ 169,9 A
```

O escalão de proteção geral preliminar passa assim para 200 A. Esta seleção não é
final: deve ser validada com a corrente de curto-circuito, a capacidade de corte,
a seletividade, a impedância da rede e o acordo do operador da rede.

Os 34,5 kVA são valores de trabalho, não potências definitivas. Se for conhecida
a atividade comercial, a potência deve ser confirmada pelo inventário dos
equipamentos, iluminação, tomadas, AVAC e eventuais aparelhos de potência
especial.

## Infraestrutura para alimentação de veículos elétricos

### Garagem comum multifamiliar

```text
N = 0,8 + 0,2 × 14
N = 3,6
N arredondado = 4 lugares
```

Nesta solução genérica poderiam existir:

- 4 lugares preparados ou com tomada;
- infraestrutura possível para extensão futura;
- contagem ou controlo conforme a solução adotada.

### Zona dedicada

```text
N = 0,9 + 0,1 × 14
N = 2,3
N arredondado = 3 lugares
```

No projeto adotado, são considerados três lugares marcados no pavimento da cave,
cada um com uma tomada normal de 230 V, sem box, wallbox, poste ou outro
equipamento de carregamento fixo.

Logo, o desenho não deve designar estes lugares como «postos de carregamento» nem
representar um equipamento VE específico. Cada lugar tem apenas uma tomada
destinada ao cabo/módulo portátil do veículo.

Para a folha de cálculo mantém-se uma carga máxima de:

```text
P por tomada = 3,68 kVA
I = 3680 / 230 ≈ 16 A
```

Assim, as três tomadas representam 11,04 kVA como hipóteses de dimensionamento.
Esta potência não corresponde a um carregador instalado nem implica que as três
tomadas funcionem sempre simultaneamente sem gestão.

As tomadas não são circuitos comuns de iluminação ou tomadas da cave. Devem ter
circuitação dedicada, alimentação definida no esquema unifilar e proteção
diferencial e contra sobreintensidades adequada à utilização continuada e à
Secção 722 da RTIEBT. A adequação da tomada normal, o modo de carregamento e os
requisitos do fabricante do veículo/cabo devem ser confirmados antes da execução.

Não existem boxes alimentados pelas frações. A solução desenhada deve ser
representada como lugares marcados no pavimento com tomada, alimentados pelo
quadro da cave ou QSC conforme a arquitetura adotada.

## Frações por piso

Piso 1:

- C;
- D;
- E;
- F;
- G.

Piso 2:

- H;
- I;
- J;
- K;
- L.

Piso 3:

- M;
- N;
- O;
- P.

Total:

```text
5 + 5 + 4 = 14 frações
```

## Pavimento da cave

- 14 lugares numerados.
- A reserva de carregamento deve ser escolhida entre:
  - 4 lugares para garagem comum;
  - 3 lugares para zona dedicada.
- Os lugares VE devem ser identificados no pavimento.
- Os circuitos VE devem constar no esquema unifilar.
- O método de alimentação deve ser confirmado:
  - pelo QC;
  - pelo QSC;
  - ou diretamente pelas frações.
