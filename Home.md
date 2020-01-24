1. 1.Introdução

O IPTU é definido pela Constituição Federal de 1988, em seu artigo 156 e cria a competência para que os Municípios Instituam o imposto sobre a Propriedade Predial e Territorial Urbana. As Leis Complementares Federais, como Código Tributário Nacional e o Estatuto da Cidade, estabelecem as normas a serem seguidas pelos Municípios. As normas gerais estabelecidas pela Lei Complementar Federal, em relação ao IPTU, são as seguintes:

- Definição de Fato Gerador;
- Definição da Base de Cálculo do imposto;
- Definição dos Contribuintes.

Neste documento será descrito um método de avaliação imobiliária e cálculo de IPTU a ser implementado em sistema computacional parcial ou totalmente automatizado.

1. 2.A PGV e o Cadastro

A avaliação imobiliária para fins tributários consiste na apuração do valor venal do imóvel pela administração municipal que constituirá a base de cálculo do IPTU.

Sendo base de cálculo do IPTU o valor venal dos imóveis, os Municípios são obrigados à complicada tarefa de apurar o valor de cada imóvel localizado em sua área urbana. Mas, fazer avaliação individual, imóvel por imóvel, é quase impossível.

Diante de tal dificuldade, resolveu-se que o melhor caminho seria o de criar normas e critérios genéricos de procedimentos de avaliação. Aprovado esse critério genérico, este também teria de ser aplicado nos casos de avaliações individuais. Surgiu, então, a chamada Planta Genérica de Valores – PGV. Neste modelo o município registra os valores dos metros quadrados de terreno por face de quadra, incluindo os &quot;fatores de correção&quot; relativos à localização de cada lote na quadra, se de esquina, encravado, meio de quadra, encravado, etc. A PGV, portanto, tem por objetivo definir o valor venal dos imóveis localizados na zona urbana do Município.

Para tanto, utiliza várias particularidades dos terrenos para realizar esse cálculo, tais como, a localização, a topografia, a pedologia, os fatores de limitação e tantas outras especificações genéricas. As edificações também precisam ser identificadas em relação às suas características de construção, o tipo, o padrão de acabamento, o ano de construção e tantas outras informações. Contudo, não é a PGV que identifica a situação de cada imóvel. Tal função cabe ao Cadastro Imobiliário.

A PGV, para funcionar efetivamente, precisa de um cadastro imobiliário com todas as informações requeridas de cada imóvel. Se o cadastro for deficiente, pobre de informações, a PGV não vai, por si só, informar a contento os valores venais dos imóveis cadastrados.

1. 3.Visão de negócio

Atualmente, além do terreno, a PGV define também os valores de construção, por metro quadrado construído, de acordo com os vários tipos de edificações. Em geral, os Municípios adotam o custo de construção, por metro quadrado, e com base no tipo e padrão daquela edificação, aplicando-se os fatores de correção. Comumente, os fatores utilizados nas correções são relativos ao padrão de acabamento, à depreciação pela idade e estado de conservação da construção, os quais podem aumentar ou reduzir o valor original.

**Fato Gerador**

A propriedade, o domínio útil ou a posse do bem imóvel localizado na zona urbana.

**Zona Urbana**

Definida e delimitada em Lei Municipal, onde existam pelo menos dois dos seguintes melhoramentos, constituídos ou mantidos pelo Poder Público:

- Meio-fio ou calçamento, com canalização de águas pluviais;
- Abastecimento de água;
- Sistema de Esgoto Sanitário;
- Rede de iluminação pública, com ou sem posteamento, para distribuição domiciliar;
- Escola primária ou posto de saúde a uma distância máxima de 3(três) Km do imóvel considerado.

**Contribuinte**

É o proprietário, o titular do domínio útil ou possuidor de qualquer título, do bem imóvel.

**Base de Cálculo**

É o valor venal do imóvel tomado por fatores como:

- Localização do imóvel;
- Dimensões e áreas envolvidas;
- Confrontações e características das edificações;
- Infraestrutura do bairro.

**Alíquota**

As alíquotas são valores percentuais que incidem sobre a base de cálculo quando é praticado o fato gerador, resultando no valor do imposto. No caso do IPTU as alíquotas são fixadas por lei em cada município.

A Constituição Federal de 1988 permite ao IPTU a aplicação de alíquotas progressivas ou progressivas gradativas.

- A alíquota progressiva vai aumentando à medida que aumenta a base de cálculo, ou o valor venal do imóvel;
- A alíquota progressiva gradativa aumenta, gradativamente, a cada faixa na qual o valor da base de cálculo se enquadra, de forma semelhante ao imposto de renda.

**Incidência**

1° de janeiro de cada exercício sobre todos os imóveis localizados na zona urbana.

Nota: O valor venal dos imóveis também poderá ser utilizado como base de cálculo do Imposto sobre Transmissão de Bens Imóveis (ITBI).

**Fatores de Correção**

Os fatores de correção são índices aplicados ao cálculo do imposto e que podem manter (fc = 1), aumentar (fc \&gt; 1) ou diminuir (fc \&lt; 1) o valor final da avaliação do valor venal do imóvel.

1. 4.Detalhamento do modelo de avaliação de imóveis

O modelo de avaliação de imóveis leva em consideração características e fatores de correção que são próprios do terreno e características e fatores de correção que são próprios das edificações.

As características podem ser entendidas como atributos físicos próprios dos imóveis, enquanto os fatores de correção são pesos que podem (ou não) ser aplicados na tentativa de qualificar o imóvel. Desta forma é possível categorizar os imóveis e promover o que podemos chamar de justiça social: a imóveis de maior categoria, em tese, deverão pagar, proporcionalmente, um valor maior, por valerem mais.

Uma das formas de se materializar este modelo é pela atribuição de uma escala de pontuação às características do imóvel e outra escala para os fatores de correção (pesos). O somatório da pontuação das características multiplicado pelo produtório dos fatores de correção oferece um índice normalizado do imóvel em relação a todos os outros imóveis do município, conforme fórmula abaixo:

Onde:

- _n_ representa a quantidade de características previstas no CTM do município;
- _m_ representa a quantidade de fatores de correção;
- _i_ representa as duas qualificações das características dos imóveis:
                - características do terreno
                - características da edificação

O valor do imposto é calculado sobre o valor venal do imóvel, obtido a partir de uma avaliação de critérios estabelecidos em lei municipal. Cada critério possui uma classificação, na qual o agente público deverá enquadrar o imóvel e sua respectiva pontuação. O somatório de todas as pontuações nos mais variados critérios posicionará o imóvel em uma outra tabela de correspondência ao respectivo valor venal - normalmente por m². A esta metodologia se aplica a denominação de &quot;pontos fatores&quot;.

Abaixo, exemplo de estrutura de uma lei de IPTU no que se referem aos elementos da PGV (normalmente expressos nos anexos das leis municipais):

I – elementos utilizados para determinação do valor do metro quadrado de terreno. Incluem-se o preço de transações no mercado imobiliário; características da rua ou bairro; serviços públicos no local do imóvel (água, esgoto, energia elétrica, coleta de lixo, asfaltamento, iluminação pública, etc.); serviços públicos comunitários nas proximidades (transporte público, escola, posto de saúde, creche, delegacia de polícia, etc.); serviços de iniciativa privada nas proximidades (comércio, clínicas, escolas particulares, fábricas, etc.).

II – mapeamento da zona urbana, com a definição das regiões coincidentes com os valores dos terrenos.

III – tabela dos fatores de correção dos terrenos:

- Fator de Testada (uma frente, duas frentes, encravado etc.);
- Fator de Limitação (murado, cerca viva, sem muro etc.);
- Fator de Pedologia (terreno normal, arenoso, inundável, rochoso etc.);
- Fator de Topografia (terreno plano, em aclive, em declive, etc.);
- Fator Gleba (terreno até 500m², acima de 500m² até 1.000m² etc.);
- Fator de Ocupação (terreno vago, terreno com construção paralisada, terreno construído etc.).

Uma fórmula usualmente utilizada para calcular o valor venal do terreno tem a seguinte estrutura:

**VVT = AT x V**** o **** x FC ****1**  **x FC**** 2 **** x FC ****3**  **x FC**** 4 **** x FC ****5**  **x FC**** 6 **** x FC ****7**  **x ... x FC**** n**

 onde:

- VVT = Valor Venal do Terreno
- AT = Área do terreno expressa em m²
- V = Valor do m² do terreno por logradouro
- FC1 = Fator de correção de depreciação do logradouro
- FC2 = Fator de correção de testada
- FC3 = Fator de correção de limitação
- FC4 = Fator de correção de pedologia
- FC5 = Fator de correção de topografia
- FC6 = Fator de correção de dimensão
- FC7 = Fator de correção de situação
- FCn = representa outros fatores de correção presentes na legislação municipal.

Já em relação ao valor venal de construção, uma fórmula aplicada pode ser a seguinte:

**VVC = AC x P**** m **** x FC ****1**  **x FC**** 2 **** x FC ****3**  **x FC**** 4 **** x FC ****5**  **x ... x FC**** n**

onde:

- VVC = Valor Venal da construção
- AC = Área da construção expressa em m²
- Pm = Preço médio do m² da construção, tipo por logradouro
- FC1 = Fator de Situação da Construção
- FC2 = Fator de Estrutura da Construção
- FC3 = Fator de Padrão da Construção
- FC4 = Fator de Revestimento Externo da Construção

- FC5 = Fator de Depreciação da Construção
- FCn = representa outros fatores de correção presentes na legislação municipal.

Ao se aplicar a alíquota prevista para o valor total do imóvel se chega ao valor do imposto. Cabe aqui a observação de que o valor da alíquota também pode ser indexado da mesma forma que o valor venal do imóvel, por critérios que poderão, ou não, serem diferentes em conteúdo em relação aos critérios de avaliação do valor venal, mas de metodologia similar na formação do valor a ser aplicado.

Percebe-se, então, que o cálculo do imposto é uma sequência encadeada de um número &quot;n&quot; de enquadramentos do tipo chave-valor na qual a saída de um enquadramento é a entrada de outro e que, ao final, se chega em uma nova estrutura dessa mesma natureza, na qual a **chave** representará o valor do imóvel e o **valor** será o respectivo valor do imposto. A legislação do município é que determinará a quantidade de enquadramentos.

1.
  1. 4.1.Informações do Terreno
    1. 4.1.1.Características

Todo terreno possui características gerais e comuns. Na zona urbana, algumas informações básicas devem estar disponíveis para se iniciar a avaliação do valor venal do terreno:

- Metragem quadrada, normalmente expressa em m2;
- Testada, frente ou metragem linear do terreno que fica de frente para a rua, estrada ou passeio, normalmente expressa em m;
- Se o terreno é ou não murado;
- Se o terreno tem o passeio ou não;
- Outras características mensuráveis de modo objetivo.

Outro tipo de características levam em conta os melhoramentos ou equipamentos públicos e que possuem um aspecto mais subjetivo, mas que ainda podem ser quantificados de alguma forma:

- Rede de água;
- Rede de esgoto;
- Rede elétrica;
- Rede telefônica;
- Meio fio;
- Pavimentação;
- Outros segundo a legislação do município.

Valor Venal do Terreno (VVT) = Área terreno \* valor M² do terreno \* FCT \* FCA \* FI

Onde:

- FCT Fator de correção do terreno
- FCA Fator de correção da área
- FI Fração Ideal

Valor Venal da Edificação (VVE) = Área da unidade \* valor M² da edificação \* FCE \* FDE

Onde:

- FCE Fator de correção da edificação
- FDE Fator de depreciação da edificação

Apurado o valor venal do imóvel, aplica-se sobre o mesmo uma alíquota que obedece os critérios de setorização e tipo do imóvel conforme exemplo ilustrado na tabela abaixo:

| **Lotes Sem Edificação (terreno baldio)** |
| --- |
| Muro e Passeio | Setor 1 | Setor 2 | Setor 3 |
| Alíquota(%) | Alíquota(%) | Alíquota(%) |
| Com muro e com passeio | 1,5 | 0,750 | 0,300 |
| Sem muro e sem passeio | 3,0 | 1,5 | 0,500 |
| Com muro e sem passeio | 2,25 | 1,125 | 0,375 |
| Sem muro e com passeio | 2,25 | 1,125 | 0,375 |
|    |   |   |   |
| **Lotes Com Edificação ** |
| Área Construída |   |
| Até 50,00 m² | 0,125 | 0,125 | 0,100 |
| De 50,01 a 75 m² | 0,225 | 0,200 | 0,150 |
| Acima de 75,00 m² | 0,375 | 0,300 | 0,225 |

Considerações adicionais:

- Para todos os imóveis será cobrado a TCRSU - Taxa de Coleta e Processamento de Resíduos Sólidos Urbano;
- A taxa será cobrada mediante o valor correspondente ao rateio entre os gastos do Município com a execução dos serviços públicos prestados e/ou colocados à disposição;
- O valor mínimo para efeito de cobrança, dos imóveis prediais será o equivalente a 15 m² (quinze metros quadrados) de área construída, possuindo o imóvel área inferior a essa, terá para efeito de cálculo os 15 m² (quinze metros quadrados) de área construída;
- O valor máximo a ser cobrado será o equivalente a 2.000 m² de área construída.

#### Valores Genéricos da Edificação

| **Tipo** | **Categoria** | **Valor m² Edificação (R$)** |
| --- | --- | --- |
| Residencial | Precário - Pontuação até 39 | 388,43 |
| Popular - Pontuação de 40 a 50 | 776,86 |
| Médio - Pontuação de 51 a 68 | 1.105,55 |
| Fino - Pontuação de 69 a 88 | 1.417,70 |
| Luxo - Pontuação acima de 88 | 1.700,91 |
| Serviço,
Comércio ou
Indústria | Precário - Pontuação até 29 | 576,63 |
| Popular - Pontuação de 30 a 45 | 720,81 |
| Médio - Pontuação de 46 a 55 | 901,05 |
| Fino - Pontuação acima de 55 | 1.081,24 |
| Galpões | Precário - Pontuação até 29 | 297,58 |
| Popular - Pontuação de 30 a 45 | 371,96 |
| Médio - Pontuação de 46 a 55 | 464,92 |
| Fino - Pontuação acima de 55 | 557,90 |
| Telheiro | Popular - Pontuação todos | 185,98 |

Referências:

[http://servico.uberaba.mg.gov.br/tributos/calculo\_imposto.php](http://servico.uberaba.mg.gov.br/tributos/calculo_imposto.php)

[http://servico.uberaba.mg.gov.br/tributos/imposto\_gerado\_iptu.php](http://servico.uberaba.mg.gov.br/tributos/imposto_gerado_iptu.php)

[http://consultormunicipal.adv.br/artigo/tributos-municipais/14-02-2019-a-planta-generica-de-valores-para-efeitos-de-calculo-do-iptu/](http://consultormunicipal.adv.br/artigo/tributos-municipais/14-02-2019-a-planta-generica-de-valores-para-efeitos-de-calculo-do-iptu/)

AVALIAÇÃO IMOBILIÁRIA PARA FINS TRIBUTÁRIOS EM CURITIBA, SÃO PAULO, BELO HORIZONTE E RIO DE JANEIRO

CRITÉRIOS AVALIAÇÃO IMOBILIÁRIA PARA FINS TRIBUTÁRIOS - MANUAL PRÁTICO

IMPOSTO SOBRE A PROPRIEDADE PREDIAL E TERRITORIAL URBANA (IPTU)

NBR-12721: [https://central3.to.gov.br/arquivo/176706/](https://central3.to.gov.br/arquivo/176706/)