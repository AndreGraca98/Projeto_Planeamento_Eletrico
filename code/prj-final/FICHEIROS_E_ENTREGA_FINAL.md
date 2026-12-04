# Ficheiros e etapas para finalizar o projeto

## Objetivo da entrega

O processo final deve ser organizado num conjunto único, com paginação
sequencial e versões editáveis das peças principais. A pasta de entrega pode
ser organizada da seguinte forma:

```text
00_CAPA
01_DOCUMENTOS_INICIAIS
02_MEMORIA_DESCRITIVA
03_CALCULOS
04_PECAS_DESENHADAS
05_ANEXOS
PROJETO_FINAL.pdf
```

> Antes da entrega, a memória, a folha de cálculo e o desenho devem conter os
> mesmos quadros, potências, circuitos, secções, calibres e comprimentos.

## 1. Capa, índice e PDF final

### Criar

- [ ] `00_CAPA.docx` e `00_CAPA.pdf`
  - nome do curso;
  - data de início do curso;
  - nome do formando;
  - mês e ano de entrega.
- [ ] `INDICE.pdf`
- [ ] `PROJETO_FINAL.pdf`, depois de todas as peças estarem concluídas

### Rever

- [ ] Paginação sequencial desde a capa, incluindo os apêndices.
- [ ] Identificação do autor e número/revisão em todas as peças.
- [ ] Ortografia, legendas, escalas e alinhamento das versões.

## 2. Documentos iniciais

### Preparar ou preencher

- [ ] Cartão de Cidadão e cartão da Ordem, se aplicável.
- [ ] Contrato, certificado ou declaração de seguro, quando exigida.
- [ ] Termo de Responsabilidade pelo Projeto.
- [ ] Ficha de Identificação do Projeto.
- [ ] Ficha eletrotécnica.
- [ ] Declaração de segurança/proteção das pessoas, se incluída no processo.
- [ ] Planta topográfica ou planta de localização.
- [ ] Caracterização Sumária da Instalação de Utilização em BT.
- [ ] Declaração/termo relativo ao projeto de acordo com o regime aplicável.

### Modelos disponíveis

- Termo de responsabilidade:
  `../../Pasta_Modelos_.64332/content/DGEG - DESPACHO 27 de 29_12_2017- MODELOS TR/1 - TERMO DE RESPONSABILIDADE PELO PROJECTO.docx`
- Caracterização sumária:
  `../../Pasta_Modelos_.64332/content/DGEG - DESPACHO 26 de 29_12_2017- CONSTITUIÇÃO PROJECTOS SIMPLIFICADOS/6 - CARACTERIZAÇÃO SUMÁRIA DA INSTALAÇÃO DE UTILIZAÇÃO BT.docx`
- O ficheiro `FICHA ELECTROTÉCNICA_Jose Carvalheiro.doc`, existente no
  enunciado, deve ser atualizado com os dados reais do projeto, ou substituído
  por uma ficha nova. Não deve conservar dados de outro trabalho.

## 3. Memória descritiva e justificativa

### Criar

- [ ] `MEMORIA_DESCRITIVA_JUSTIFICATIVA.docx`
- [ ] `MEMORIA_DESCRITIVA_JUSTIFICATIVA.pdf`

O ficheiro `Memória Descritiva - PLR.docx` não deve ser entregue como está. O
documento disponível trata de loteamento, posto de transformação e rede MT,
não deste edifício de habitação/comércio.

### Conteúdo obrigatório

- [ ] Objetivo e âmbito.
- [ ] Caracterização do imóvel.
- [ ] Alimentação, entrada e ponto de ligação à rede.
- [ ] Potências, tensões e esquema de alimentação.
- [ ] Instalações de utilização coletivas.
- [ ] Instalações de utilização individuais.
- [ ] Classificação dos locais e influências externas.
- [ ] Quadro geral, quadro de colunas, caixas de coluna e quadros parciais.
- [ ] Tomadas, equipamentos e comandos.
- [ ] Iluminação normal.
- [ ] Iluminação de segurança.
- [ ] Proteção das pessoas.
- [ ] Proteção contra curto-circuito e sobreintensidades.
- [ ] Proteção diferencial e continuidade do PE.
- [ ] Elétrodo de terra e ligações equipotenciais.
- [ ] Canalizações, métodos de instalação, cabos e selagens.
- [ ] Dimensionamento da entrada, colunas, circuitos e canalizações.
- [ ] Infraestrutura para veículos elétricos efetivamente adotada.
- [ ] Normas, regulamentos, documentos técnicos e fichas de fabricantes.
- [ ] Ensaios, verificação, manutenção e identificação.

O ficheiro [MEMORIAS_PROJETO.md](./MEMORIAS_PROJETO.md) pode ser usado como
matéria-prima, mas ainda não constitui a memória final.

## 4. Folha de cálculo editável

### Atualizar

- [ ] [Folha_de_Calculo_14_Fracoes.xlsx](./Folha_de_Calculo_14_Fracoes.xlsx)

A folha deve permanecer em formato editável. Não deve ser entregue enquanto
contiver células com `A PREENCHER` ou hipóteses não justificadas.

### Cálculos a concluir

- [ ] Potências instaladas e previstas de cada fração, loja e serviço comum.
- [ ] Fatores de simultaneidade aplicados.
- [ ] Distribuição e equilíbrio de fases.
- [ ] Corrente de projeto `Ib`.
- [ ] Corrente de calibração `In`.
- [ ] Corrente admissível `Iz`, após correções.
- [ ] Método de instalação e fator de correção.
- [ ] Secções dos condutores de fase, neutro e PE.
- [ ] Proteção contra sobrecarga e curto-circuito.
- [ ] Proteção diferencial e seletividade.
- [ ] Poder de corte e corrente de curto-circuito aplicáveis.
- [ ] Queda de tensão em cada troço e queda acumulada até à utilização.
- [ ] Diâmetro das canalizações e condição de ocupação.
- [ ] Entrada, coluna montante, quadros, circuitos individuais e serviços comuns.
- [ ] Iluminação da cave e iluminação de segurança.
- [ ] Circuitos dos três lugares com tomada.
- [ ] Terra, continuidade dos condutores de proteção e equipotenciais.
- [ ] Resumo final coerente com os esquemas e o desenho.

### Divergência a resolver

- [ ] Explicar e corrigir a diferença entre os 95,5 kVA/84 A existentes no
  exemplo e os 96,6 kVA/78 A calculados para 14 habitações.
- [ ] Não copiar valores antigos sem demonstrar a respetiva origem.

A folha `Folha de Cálculo_Jose Carvalheiro.xlsx` é apenas uma referência e não
contém fórmulas demonstrativas suficientes para servir de folha final.

## 5. Classificação dos locais

### Atualizar e confirmar

- [ ] `Classificacao dos locais.xlsx`
- [ ] [CARACTERIZACAO_LOCAIS.xlsx](./CARACTERIZACAO_LOCAIS.xlsx)
- [ ] [VALIDACAO_CARACTERIZACAO_LOCAIS.md](./VALIDACAO_CARACTERIZACAO_LOCAIS.md)

### Pontos ainda provisórios

- [ ] Volumes das casas de banho.
- [ ] Exposição, cobertura e proteção das varandas.
- [ ] Humidade, drenagem e materiais armazenados na cave.
- [ ] Uso das lojas, arrumos e potência dos equipamentos.
- [ ] Altura, materiais de construção e compartimentação do edifício.
- [ ] Localização geográfica e exposição exterior.
- [ ] Graus IP e IK por equipamento e não apenas por espaço.
- [ ] Classificação BE/CB após confirmação do risco de incêndio.

## 6. Peças desenhadas

### Atualizar

- [ ] `PROJ A DESENVOLVER.dwg`

Guardar as versões finais como:

- [ ] `PROJETO_ELETRICO_FINAL.dwg`
- [ ] PDFs separados por planta/esquema
- [ ] conjunto completo em `PROJETO_ELETRICO_FINAL.pdf`

### Plantas mínimas

- [ ] Cave.
- [ ] Rés-do-chão.
- [ ] Piso 1.
- [ ] Piso 2.
- [ ] Piso 3.

### Conteúdo obrigatório

- [ ] Entrada de energia e portinhola.
- [ ] Localização dos contadores.
- [ ] Quadro de colunas.
- [ ] Coluna montante, caixas e derivações.
- [ ] Quadros das frações e dos serviços comuns.
- [ ] Tomadas, equipamentos, comandos e ligações fixas.
- [ ] Iluminação normal.
- [ ] Iluminação de segurança.
- [ ] Classificação dos locais.
- [ ] Canalizações, ductos/shafts e traçados.
- [ ] Locais com risco associado a água ou humidade.
- [ ] Elétrodo de terra, PE e equipotenciais.
- [ ] Pormenores de execução relevantes.
- [ ] Três lugares com tomada, sem os designar como wallboxes ou postos fixos.
- [ ] Legenda e simbologia.

### Esquemas obrigatórios

- [ ] Esquema unifilar da entrada.
- [ ] Esquema unifilar do quadro geral/de colunas.
- [ ] Esquemas unifilares dos quadros de piso, frações, lojas e cave.
- [ ] Identificação de origem, destino, potência, corrente, secção e proteção.

## 7. Dados que ainda bloqueiam a conclusão

- [ ] Cotas e áreas úteis.
- [ ] Altura dos pisos e da cave.
- [ ] Local exato da entrada e dos contadores.
- [ ] Localização final do quadro geral e dos quadros parciais.
- [ ] Percurso da coluna montante e dos ramais.
- [ ] Comprimentos reais de todos os troços.
- [ ] Método de instalação de cada circuito.
- [ ] Ductos técnicos, shafts e passagens disponíveis.
- [ ] Potências reais de placas, fornos, termoacumuladores, AVAC e equipamentos.
- [ ] Atividade comercial prevista para as lojas.
- [ ] Alimentação e localização da iluminação de segurança.
- [ ] Dados da rede e condições do operador.
- [ ] Materiais de construção e compartimentação contra incêndio.

## 8. Revisão final

### Coerência

- [ ] Os nomes dos quadros e circuitos coincidem em cálculo, memória e desenho.
- [ ] As potências e correntes coincidem nas três peças.
- [ ] As secções e calibres dos circuitos são iguais em todos os documentos.
- [ ] As quedas de tensão são acumuladas até cada utilização.
- [ ] A planta, os esquemas e o mapa de quantidades usam a mesma nomenclatura.

### Verificação normativa

- [ ] Todas as referências normativas indicam a edição aplicável.
- [ ] As hipóteses não demonstradas estão identificadas e justificadas.
- [ ] Valores ou exceções incertos foram confirmados na fonte normativa.
- [ ] Foram verificadas as regras da RTIEBT e os requisitos do operador.

### Ficheiros a entregar

- [ ] PDF final completo.
- [ ] Memória em formato editável.
- [ ] Folha de cálculo em formato editável.
- [ ] DWG final.
- [ ] Documentos iniciais preenchidos.
- [ ] Classificação dos locais.
- [ ] Plantas e esquemas separados, se solicitado.
- [ ] Cópia de segurança da pasta final.

### Ficheiros a não incluir

- [ ] `.bak`
- [ ] `.dwl`
- [ ] `.dwl2`
- [ ] versões antigas ou modelos não preenchidos
- [ ] notas provisórias não integradas na memória final
- [ ] ficheiros duplicados ou com dados de outro formando

## Estado atual

A documentação existente está sobretudo em fase de base, estudo ou modelo. Os
maiores bloqueios são:

1. criar a memória específica deste edifício;
2. completar a folha de cálculo sem campos provisórios;
3. confirmar cargas, comprimentos e métodos de instalação;
4. concluir os esquemas unifilares e o desenho;
5. preencher os documentos iniciais;
6. realizar a revisão cruzada entre desenho, memória e cálculos.
