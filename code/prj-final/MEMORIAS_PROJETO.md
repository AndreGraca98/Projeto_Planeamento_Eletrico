# Memórias do Projeto

Este ficheiro resume decisões, cálculos e pontos pendentes das conversas de trabalho. Deve ser atualizado à medida que o projeto for confirmado.

## Enunciado e entrega

- Projeto: Projeto Individual de Instalação Elétrica de Baixa Tensão.
- Prazo indicado: 04/12/2026.
- Trabalho estimado no guia: 40 horas de autoestudo.
- Entregáveis: capa, documentos iniciais, memória descritiva e justificativa, folha de cálculo editável e peças desenhadas.
- Avaliação: organização 2 valores, documentos iniciais 3, memória 3, cálculos 5,5 e peças desenhadas 6,5.

## Edifício e planta

- O projeto tem cave, rés-do-chão, piso 1, piso 2 e piso 3.
- A cave tem inicialmente 17 lugares de estacionamento identificados no estudo atualizado.
- No rés-do-chão existem frações A e B, lojas, arrumos e instalações sanitárias.
- Os pisos 1 e 2 têm frações T1 e T2 identificadas pelas letras da planta.
- O piso 3 contém as frações M T1, N T2, O T2 e P T1.
- Locais típicos: quartos, sala comum, cozinha, casa de banho, IS, varanda e arrumos.

## Caracterização dos locais

- Os valores principais estão na [ficha Excel](./CARACTERIZACAO_LOCAIS.xlsx).
- A [nota de validação](./VALIDACAO_CARACTERIZACAO_LOCAIS.md) explica porquê e indica os limites das classificações provisórias.
- Locais interiores secos: AA4, AB5, AC1, AD1, AE1, AF1, AG1, AH1, AK1, AL1, BA1, BB1, BC2, BD1, BE1, CA1 e CB1.
- Garagem: inicialmente BE2 por risco de incêndio.
- Equipamentos da garagem até 2 m do piso: AG3 no contexto específico da RTIEBT; considerar IK08 a IK10.
- Casas de banho: seguir Secção 701 e o Quadro 701GA, com classificação por volumes.
- Todas as classificações devem ser confirmadas com o desenho, o formador e a legislação aplicável.

## Iluminação da cave

- Área aproximada utilizada no cálculo: 467 m².
- Cálculo baseado em 4000 lm por luminária, UF 0,50 e MF 0,80.
- Requisitos normativos: 30 lux nas zonas de estacionamento e 50 lux em circulação, rampas, passadeiras e escadas.
- Estimativa: 9 luminárias para 30 lux e 15 luminárias para 50 lux.
- Distribuição visual aproximada considerada: cerca de 20 luminárias em grelha uniforme.
- A grelha e o número final devem ser validados por cálculo fotométrico, por exemplo em DIALux ou Relux.
- Dados necessários: altura do teto, modelo do equipamento, curva fotométrica, refletâncias, pilares e dimensão exata das zonas.
- A iluminação de segurança deve respeitar os máximos de espaçamento da RTIEBT e existir em passadeiras, escadas e saídas.

## Localização do quadro elétrico na cave

- Colocar preferencialmente perto da entrada normal da cave e da entrada de energia.
- Escolher parede seca, ventilada e protegida de veículos.
- Fora de corredores estreitos, lugares de estacionamento, escadas e saídas.
- Deixar frente livre para abrir portas e executar manutenção.
- A localização deve ser compatível com a coluna montante e com o percurso da entrada.
- Instalação elétrica da garagem: considerar BE2 e AG3.
- Quadro em local com risco de incêndio: invólucro com proteção mínima IP4X/44.
- Impactos fortes a menos de 2 m do piso: selecionar resistência mecânica adequada, preferencialmente IK08 ou superior.
- Canalizações: cabos não propagadores da chama e proteção mecânica adequada.
- Confirmar IP, IK e colocação exata pelo fabricante e pelo formador.

## Mobilidade elétrica

- Garagem comum multifamiliar:

```text
N = 0,8 + (0,2 × n)
```

- Com 17 lugares:

```text
N = 0,8 + (0,2 × 17) = 4,2
N final = 5 lugares
```

- Zona dedicada ou boxes excluídos da alimentação multifamiliar:

```text
N = 0,9 + (0,1 × n)
```

- Com 17 lugares:

```text
N = 0,9 + (0,1 × 17) = 2,6
N final = 3 lugares
```

- Devem ser distinguidos equipamentos efetivamente equipados, infraestrutura preparada e lugares exclusivos das frações.
- Para novos edifícios, confirmar a aplicação atual da DL 39/2010, Portaria 220/2016 e Guia Técnico VE.

## Fonte normativa principal

- RTIEBT: Portaria 949-A/2006 alterada pela Portaria 252/2015.
- Secção 32: classificação das influências externas.
- Secção 412: proteção contra contactos directos.
- Secção 482.2: locais com risco de incêndio.
- Secção 513: acessibilidade dos equipamentos.
- Secção 522: seleção e instalação das canalizações.
- Secção 701: casas de banho.
- Secção 801.1.1.5: localização do quadro de entrada.
- Secção 801.2.8: parques de estacionamento cobertos.
- Secção 722: alimentação de veículos elétricos.

## Pontos ainda por confirmar

- Cotas e áreas exatas da cave.
- Altura do teto da garagem.
- Local exato da entrada de energia.
- Localização dos contadores.
- Percurso da coluna montante.
- Localização dos quadros parciais.
- Modelos e curvas fotométricas das luminárias.
- Potências dos equipamentos das frações.
- Existência real de banheiras ou chuveiros.
- Dimensões e exposição das varandas.
- Atividade comercial das lojas.
- Existência de depósitos inflamáveis ou arrumos especiais.
- Materiais combustíveis da construção.
- Aplicação final da carga para veículos elétricos.
