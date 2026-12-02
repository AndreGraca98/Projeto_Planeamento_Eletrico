# Projeto Final - Resumo do Enunciado

## Objetivo

Elaborar um Projeto Individual de Instalação Elétrica de Baixa Tensão.

Prazo de entrega: 04/12/2026.

Estimativa indicada no guia: 40 horas de autoestudo.

## Edifício identificado na planta

- Cave, com lugares de estacionamento numerados de 1 a 14.
- Rés-do-chão, com:
  - Fração A.
  - Fração B.
  - Loja.
  - Loja.
  - Arrumo/arrecadação.
  - Casas de banho.
- Pisos 1 e 2, com frações:
  - C e I - T1.
  - D e H - T1.
  - E e J - T2.
  - F e K - T2.
  - G e L - T2.
- Piso 3, com frações:
  - M - T1.
  - N - T2.
  - O - T2.
  - P - T1.
- Ambientes identificados nas frações:
  - Quarto.
  - Cozinha.
  - Sala comum.
  - Varanda.
  - Instalação sanitária.

Esta leitura é uma caracterização inicial baseada na planta convertida e no texto extraído do DWG. A planta original deve continuar a ser consultada para confirmar áreas, cotas, alturas e elementos arquitetónicos.

## Entrega esperada

O projeto deverá incluir, em suporte digital, de forma sequencial:

1. Capa.
2. Documento inicial/declaração do seguro.
3. Declaração de segurança.
4. Ficha de identificação do projeto.
5. Termo de responsabilidade pelo projeto.
6. Ficha eletrotécnica.
7. Planta topográfica.
8. Caracterização sumária da instalação de utilização BT.
9. Memória descritiva e justificativa.
10. Folha de cálculo editável.
11. Peças desenhadas.

O projeto individual deve ser elaborado em computador e/ou papel. A folha de cálculo tem de ser entregue em formato digital editável.

## Conteúdo da memória

A memória deverá explicar e justificar:

- Objetivo do projeto.
- Caracterização do imóvel.
- Alimentação e entrada.
- Instalações coletivas.
- Instalações individuais.
- Proteção de pessoas.
- Constituição e implementação do elétrodo de terra.
- Classificação dos locais.
- Quadros elétricos.
- Tomadas e equipamentos.
- Iluminação normal.
- Iluminação de segurança.
- Dimensionamento de circuitos e canalizações.
- Normas e regulamentos aplicáveis.
- Normalização dos materiais.
- Verificação e manutenção da instalação.

## Cálculos a realizar

- Potências.
- Fator de simultaneidade, quando aplicável.
- Potências previstas por quadro e por fração.
- Correntes de cálculo.
- Secções dos condutores.
- Correntes admissíveis e correções.
- Proteções contra sobreintensidades.
- Proteções diferenciais.
- Quedas de tensão.
- Comprimentos dos circuitos.
- Cálculo da entrada e dos quadros.
- Dimensionamento das canalizações.
- Verificação do elétrodo de terra e das ligações equipotenciais.

## Dados atualizados do edifício

- Existem 14 frações de habitação individual:
  - piso 1: C, D, E, F e G;
  - piso 2: H, I, J, K e L;
  - piso 3: M, N, O e P.
- Cada entrada residencial é monofásica.
- Uma potência de referência para cada habitação é 6,9 kVA.
- A cave tem 14 lugares de estacionamento, numerados de 1 a 14.

### Potência residencial estimada

Para cada uma das 14 habitações:

```text
P por habitação = 6,9 kVA
P total instalada = 14 × 6,9 = 96,6 kVA
```

Usando um fator de simultaneidade residencial de 0,56 no exemplo fornecido:

```text
P simultânea = 14 × 6,9 × 0,56
P simultânea = 54,096 kVA
```

No cálculo fornecido no ficheiro de exemplo, os serviços comuns também são considerados, mas o termo 41,4 kVA usado nesse ficheiro deve ser confirmado. Não deve ser copiado sem identificar a sua origem.

### Corrente da entrada residencial

Admitindo uma tensão composta de 400 V:

```text
Ib = S / (√3 × U)
Ib = 54,096 × 1000 / (√3 × 400)
Ib ≈ 78,0 A
```

O exemplo utiliza 84 A, provavelmente por considerar uma potência próxima de 95,5 kVA ou uma regra de arredondamento/contratação diferente. Esta diferença deve ser confirmada.

### Potências adotadas para as lojas

Para prosseguir com a folha de cálculo, considera-se:

- Loja A, maior e com arrumos: 20,7 kVA.
- Loja B, menor: 13,8 kVA.
- Potência comercial total: 34,5 kVA.

A Loja A recebe o maior escalão pela maior área, pelos arrumos e pela necessidade
de maior flexibilidade para a futura atividade comercial. Os arrumos não têm uma
carga fixa apenas por existirem; a carga deve corresponder aos equipamentos,
à iluminação, às tomadas e ao AVAC efetivamente previstos.

```text
P lojas = 20,7 + 13,8 = 34,5 kVA
```

Mantendo os restantes valores preliminares do projeto, a potência instalada total
é de 160,19 kVA e a potência simultânea estimada é de 117,686 kVA. Em 400 V
trifásicos, a corrente estimada é aproximadamente 169,9 A, pelo que a proteção
geral de referência passa a ser de 200 A, sujeita à validação de curto-circuito,
seletividade, capacidade de corte e condições do operador da rede.

### Infraestrutura para alimentação de veículos elétricos

Para uma garagem comum multifamiliar com 14 lugares:

```text
N = 0,8 + 0,2 × 14
N = 3,6
N final = 4 lugares com alimentação/preparados
```

Para uma zona dedicada com lugares marcados no pavimento:

```text
N = 0,9 + 0,1 × 14
N = 2,3
N final = 3 lugares com alimentação/preparados
```

No projeto adotado não existem boxes, wallboxes ou postos VE fixos. Existem três
lugares marcados no pavimento, com uma tomada normal de 230 V em cada um, para
utilização com o cabo/módulo de carregamento portátil do veículo.

Cada tomada é provisoriamente calculada a 3,68 kVA, equivalentes a 16 A a 230 V,
totalizando 11,04 kVA para as três tomadas. A representação em desenho e na folha
de cálculo deve indicar «lugar com tomada», não «posto VE» nem equipamento de
carregamento fixo. As tomadas devem permanecer em circuitos dedicados, com
proteções e características confirmadas de acordo com a Secção 722 da RTIEBT.

## Critérios de avaliação

- Organização e apresentação: 2 valores.
- Documentos iniciais: 3 valores.
- Memória descritiva e justificativa: 3 valores.
- Cálculos: 5,5 valores.
- Peças desenhadas: 6,5 valores.
- Total: 20 valores.

## Pontos fortes já identificados

- Enunciado identificado e convertido para DXF/PDF.
- Tipologia geral do edifício compreendida.
- Frações individualizadas e localização dos pisos conhecida.
- Entregáveis e critérios de avaliação extraídos dos documentos do curso.

## Pontos que ainda precisam de confirmação no desenho

- Cotas e áreas úteis.
- Alturas dos pisos.
- Localização exata da entrada de energia.
- Localização provável do quadro geral.
- Traçado das colunas montantes.
- Tipo de rede de distribuição no edifício.
- Localização dos contadores.
- Pontos exatos das tomadas e luminárias.
- Tipos e potências dos equipamentos.
- Localização do posto de alimentação da iluminação de segurança.
- Método de instalação e percurso das canalizações.
- Distância das colunas aos quadros parciais.
- Existência de canalizações técnicas, ductos ou shafts.
