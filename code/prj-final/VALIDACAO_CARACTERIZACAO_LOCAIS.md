# Validação da Caracterização dos Locais

Este documento explica a origem dos valores utilizados na [caracterização dos locais](./CARACTERIZACAO_LOCAIS.xlsx).

Os valores são uma proposta inicial baseada:

- na planta do [Projeto a Desenvolver](../../Pasta_Projeto_Final_.64333/content/PROJ%20A%20DESENVOLVER/PROJ%20A%20DESENVOLVER.dwg);
- na [RTIEBT - Edição Anotada](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf);
- no conhecimento geral da utilização dos locais de habitação.

**Antes da entrega, todos os valores devem ser confirmados pela planta, pela área real e pela interpretação do formador.**

## Fonte normativa principal

A classificação das influências externas está definida na:

- [Parte 3, Secção 32 - Influências externas](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=63)

Estrutura dos códigos:

- primeira letra: categoria geral;
- segunda letra: natureza da influência;
- algarismo: classe.

A regra geral é apresentada na [Secção 320.2](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=63).

Exemplos:

- `AA4` é uma influência da categoria ambientes relacionada com temperatura temperada;
- `BA1` é uma influência da categoria utilizações relacionada com pessoas comuns;
- `CA1` é uma influência da categoria construção relacionada com materiais não combustíveis.

## Temperatura e humidade

### AA4

Os locais interiores foram classificados inicialmente como [AA4 - temperatura temperada](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=63).

Foi escolhido este código porque a RTIEBT indica que locais interiores, em regra, são incluídos na classe **AA4**, compreendida entre -5°C e +40°C.

### AB5

Os locais interiores com temperatura controlada foram classificados inicialmente como [AB5](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=64).

O edifício é destinado a habitação e comércio. `AB5` é usado provisoriamente para locais abrigados com controlo parcial ou normal da temperatura e da humidade.

### AB4

As casas de banho foram classificadas inicialmente como `AB4`.

Foi escolhida esta classe para representar a possibilidade de humidade ambiente sem controlo especial. Este valor deve ser confirmado por análise da ventilação e das condições reais da divisão.

### AA7 e AB7

As varandas foram inicialmente classificadas como [AA7 e AB7](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=64).

Os códigos foram escolhidos porque uma varanda pode estar protegida da chuva e do vento, mas mantém uma relação direta com o exterior.

Se a varanda estiver completamente aberta ou não protegida, é necessário verificar outra classificação adequada à exposição real.

## Altitude

### AC1

Todas as áreas foram classificadas inicialmente como [AC1 - baixa altitude](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=64), por estar prevista uma localização em Portugal a uma altitude inferior a 2000 m.

Esta informação não aparece explicitamente na planta disponibilizada. É necessário confirmar a localização geográfica do edifício.

## Presença de água

### AD1

Os locais secos foram classificados como [AD1 - presença de água desprezável](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=65).

Inclui salas, quartos, circulação seca e arrumos sem condições especiais de humidade.

### AD2

É usado provisoriamente em:

- garagem e cave;
- cozinhas;
- varandas cobertas.

A intenção é representar humidade, condensação, vapor ou água sob a forma de gotas em condições normais.

Na cave, é necessário confirmar fugas, humidade ascendente, ventilação e sistemas de drenagem.

### AD3

É usado provisoriamente nas varandas e em locais sujeitos à água da chuva.

A [Secção 321.4](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=65) descreve `AD3` como chuva com uma direção que faça um ângulo com a vertical não superior a 60°.

### AD4

O código `AD4 - projeção de água` é usado provisoriamente nos volumes exterior ou molhados das casas de banho.

No entanto, a aplicação correta depende da definição dos volumes da Secção 701.

### AD7

O código [AD7 - imersão temporária](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=65) foi usado apenas como referência provisória no Volume 0.

Esta escolha está ligada ao quadro [701GA](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=443), mas não significa que toda a casa de banho esteja sujeita a imersão.

## Presença de corpos sólidos

### AE1

Os ambientes domésticos foram classificados inicialmente como [AE1 - desprezável](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=66).

É apropriado em locais habitacionais quando não existam poeiras, ferramentas pequenas ou produtos que possam entrar no equipamento.

## Corrosão e poluição

### AF1

Foi usado [AF1 - desprezável](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=67) para quase todos os locais.

Não foram identificadas na planta:

- proximidade do mar;
- ambiente industrial;
- produtos químicos permanentes;
- ambientes lavados com produtos agressivos;
- emissões corrosivas.

Se existir proximidade do mar, poluição industrial ou indeterminação não confirmada, poderá ser necessário analisar `AF2`.

## Impactos mecânicos

### AG1

Os locais de habitação foram classificados como [AG1 - impactos fracos](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=67).

O principal elemento utilizado nesta classificação é o equipamento não estar exposto a impactos frequentes.

### AG2

A garagem e os acessos foram classificados provisoriamente como `AG2 - impactos médios`.

Esta decisão é conservadora:

- veículos podem bater em elementos da construção;
- quadros e canalizações podem estar sujeitos a impacto;
- pode existir movimentação de objetos na cave.

Caso o risco seja realmente baixo, pode ser ajustado para `AG1`.

### IK02 e IK07

Os códigos IK devem seguir a correspondência indicada no [Quadro 51A(AG)](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=232):

- `AG1` corresponde a `IK02`;
- `AG2` corresponde a `IK07`.

Os valores não são automaticamente aplicáveis a todos os equipamentos. Cada luminária, tomada, quadro ou aparelhagem deve ser selecionada em função da sua localização.

## Vibrações

### AH1

Os locais foram classificados como [AH1 - vibrações fracas](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=67).

Foi utilizado um edifício de habitação como referência. Equipamentos com vibrações próprias devem ser analisados separadamente.

## Flora e bolores

### AK1

Os locais interiores foram inicialmente considerados como `AK1 - efeitos desprezáveis`.

Esta classificação deve ser revista na cave se existirem bolores persistentes, infiltrações ou falta de ventilação.

## Fauna

### AL1

Os locais foram inicialmente considerados como [AL1 - efeitos desprezáveis](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=68).

Não foram identificados sinais de aves, roedores ou insetos que criem risco elétrico relevante.

## Competência das pessoas

### BA1

Foi usado [BA1 - pessoas comuns](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=70) para habitações, lojas e áreas acessíveis ao público.

Os locais técnicos acessíveis apenas a pessoal especializado podem exigir uma classificação diferente.

## Resistência elétrica do corpo humano

### BB1

Os locais secos foram classificados como [BB1 - resistência normal](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=70).

Foi usado para:

- salas;
- quartos;
- cozinhas;
- circulação seca;
- varandas protegidas.

### BB2

É usado nas áreas molhadas ou onde o corpo humano possa estar molhado.

As casas de banho ficam inicialmente com `BB2` no exterior dos volumes mais restritos.

### BB3

Os volumes próximos da água foram classificados como [BB3 - resistência muito baixa](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=70).

Este código aplica-se aos volumes definidos pela [Secção 701.32](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=441), nomeadamente volumes onde existe maior risco de choque.

## Contactos das pessoas com o potencial da terra

### BC2

Os locais secos de habitação foram classificados como [BC2 - contactos reduzidos](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=71).

Foi considerado que as pessoas não permanecem permanentemente em contacto com elementos condutores.

### BC3

É usado nas casas de banho por existir contacto frequente com elementos condutores e superfícies condutoras.

O valor deve ser confirmado pelas regras da [Secção 701](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=440).

## Evacuação

### BD1

Foi escolhido [BD1 - evacuação normal](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=71) para habitações.

É necessário confirmar se existem estabelecimentos recebendo público ou frações que obriguem a outro nível de ocupação.

## Produtos tratados ou armazenados

### BE1

Foi usado `BE1 - riscos desprezáveis` provisoriamente.

Na cave e nos arrumos deve ser confirmado que não existem produtos inflamáveis armazenados.

Se existirem combustíveis, solventes ou outros materiais inflamáveis, pode ser necessário `BE2` ou `BE3`.

## Materiais de construção

### CA1

Foi usado [CA1 - materiais não combustíveis](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=72).

Esta é uma suposição baseada na falta de informação sobre madeira ou materiais combustíveis predominantes.

## Propagação de incêndio

### CB1

Foi usado [CB1 - propagação com riscos desprezáveis](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=72).

A escolha só pode ser confirmada após análise da altura do edifício, compartimentação, galerias e caminhos de propagação do incêndio.

## Classificação IP usada

### IP20

Foi usado em locais interiores secos como código provisório.

Significa proteção contra penetração de corpos sólidos superiores a 12 mm.

Para equipamentos acessíveis ao público, é necessário confirmar a proteção contra contactos diretos. Em geral, não deve ser inferior a [IP2X](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=231), exceto em locais com pessoas instruídas ou qualificadas.

A regra geral de invólucros e barreiras está na [Secção 412.2](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=112). O texto exige que as partes activas estejam colocadas atrás de invólucros ou barreiras com, pelo menos, **IP2X**.

A relação entre a presença de corpos sólidos e o grau IP está no [Quadro 51A(AE)](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=231).

### IP44

Foi usado provisoriamente em:

- varandas;
- zonas húmidas das cozinhas;
- algumas áreas das casas de banho.

Significa proteção contra:

- objetos sólidos superiores a 1 mm;
- projeções de água de todas as direções.

Deve ser aplicado apenas à zona efetivamente exposta à água.

A proteção das canalizações sujeitas à presença de água está na [Secção 522.3](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=246).

A correspondência entre presença de água e graus de proteção está no [Quadro 51A(AD)](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=231).

### IP67

Foi usado apenas como referência provisória no Volume 0.

Representa:

- proteção total contra a poeira;
- imersão temporária.

Não deve ser aplicado automaticamente a todos os equipamentos da casa de banho.

Os limites dos volumes e as condições aplicáveis estão na [Secção 701.32](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=441) e no [Quadro 701GA](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=443).

Os equipamentos permitidos em cada volume estão na [Secção 701.55](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=449).

## Casas de banho

Para uma casa de banho com banheira ou chuveiro, devem ser consideradas as regras da [Secção 701](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=440).

É necessário identificar:

- Volume 0;
- Volume 1;
- Volume 2;
- Volume 3;
- Volume exterior.

O [Quadro 701GA](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=443) apresenta, por exemplo:

| Volume | Temperatura | Humidade | Água | Resistência do corpo | Contactos |
|---|---|---|---|---|---|
| 0 | AA4 | AB4 | AD7 | BB3 | BC3 |
| 1 | AA4 | AB4 | AD4 | BB3 | BC3 |
| 2 | AA4 | AB4 | AD3 | BB2 | BC3 |
| 3 | AA4 | AB4 | AD2 | BB2 | BC3 |

## Cozinha

O código IP44 foi colocado apenas junto à bancada húmida.

Não deve ser aplicado a toda a cozinha sem confirmação.

Os critérios devem ser separados entre:

- zona geral da cozinha;
- zona junto à banca;
- zona junto à placa;
- equipamentos fixos;
- equipamento que produza vapor ou calor.

## Garagem e cave

Os lugares de estacionamento foram classificados provisoriamente com:

- `IP20`;
- `IK07`;
- `AA4`;
- `AB5`;
- `AD2`;
- `AG2`.

O IK07 é conservador e deve ser confirmado pela altura da infraestrutura, proteção das caixas e risco real de impacto dos veículos.

AD2 é provisório até confirmar humidade, lavagens e drenagem.

## Lojas e rés-do-chão

Os locais comerciais foram classificados como [BA1](../..//Pasta_Legislao_.64331/content/RTIEBT%20-%20Edição%20Anotada_AP.pdf#page=70) para público não instruído.

Pode ser necessário:

- confirmar a densidade de ocupação;
- confirmar a existência de balcões;
- confirmar a atividade;
- analisar o risco de incêndio;
- verificar a existência de cortinas metálicas ou equipamentos específicos.

## Trabalhos seguintes

Antes de entregar a caracterização dos locais, devem ser realizados:

1. confirmação das tipologias de todas as frações;
2. medição ou obtenção das áreas;
3. confirmação das casas de banho e volumes;
4. confirmação das varandas;
5. confirmação da atividade das lojas;
6. confirmação da altura do edifício;
7. confirmação dos materiais de construção;
8. confirmação da localização geográfica;
9. confirmação da utilização das lojas e arrumos;
10. aprovação ou correção dos códigos pelo formador.
