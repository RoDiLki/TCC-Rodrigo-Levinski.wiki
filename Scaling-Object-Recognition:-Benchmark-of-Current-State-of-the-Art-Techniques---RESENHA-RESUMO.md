# Scaling Object Recognition: Benchmark of Current State of the Art Techniques
Neste artigo os autores apresentam como criaram seus casos de testes e como executaram os mesmos. Primeiramente eles apresentam como efetuaram a montagem da base de testes, o algoritmo deles identificava casas em meio a um banco de dados de aproximadamente 100 mil imagens. Para montar essa base eles inseriram fotos de 103 casas, as que seriam buscadas posteriormente, tiradas em 3 ângulos diferentes em 3 condições de luz diferentes do mesmo dia.
Para efetuar o reconhecimento das imagens eles utilizaram 3 métodos com duas abordagens diferentes para cada as quais são elencadas a baixo:
* SIFT/Match/Hough/RANSAC pipeline: no qual cada imagem é representada por um conjunto de recursos/marcadores extraídos de pontos interessantes (pontos que fazem a imagem se destacar), este conjunto retirado de cada objeto é colocado em um banco de dados. Durante o reconhecimento as características das imagens de teste são extraídas, e são comparadas com todas as características armazenadas no banco de dados procurando aproximadamente pelas mais parecidas, o que eles chamam de nearest neighbors. Possíveis combinações de objetos são checadas pelo algoritmo de RANSAC. E a imagem do banco que mais bater as características é considerada “igual”. 
* SIFT/Quantize/Rank : neste método as os recursos/marcadores são extraídos e quantificados em um dicionário de códigos de palavras visuais. Cada imagem é representada por um histograma de ocorrência dessas palavras visuais. Dada uma imagem de teste são extraídas essas características e quantificadas usando o dicionário de códigos calculado durante o treinamento, e seus histogramas são usados para computar sua similaridade com todas as imagens do banco de dados o que gera um renqueamento doas mais parecidas.

 
## Os 3 métodos testados por eles foram:
* Kd-tree and Kd-forest – A busca pelos nearest neigbors escala linearmente com o número de características do banco de dados, o tempo de execução se torna inaceitável quando o tamanho do banco de dados passa de milhões de características, assim elas funcionam melhor com baixas dimensões. O número de falsos matches pode ser reduzido usando um conjunto de Kd-trees, que é chamado de Kd-forest.
* Locality Sensitive Hashing  - A ideia do algoritmo LSH é construir um conjunto de funções hash tais que a probabilidade dos pontos próximos continuarem próximos após as transformações da função de hash é maior do que a probabilidade de dois pontos distantes continuarem próximos após a mesma transformação.
* Bag-of-Words Search – Nesse esquema cada imagem no banco de dados é representada como um vetor esparso de ocorrência de detalhes visuais. Cada imagem no banco de dados é representada como um histograma normalizado das ocorrências de detalhes visuais usando esquemas de ponderação, quanto menos frequentes as ocorrências menos detalhes visuais.  As imagens de teste são comparadas com todas as imagens no índice utilizando produto escalar medindo a distância entre os vetores gerados e da consulta no banco de dados



##Resultados dos experimentos para Kd-tree and Kd-forest
A performance de reconhecimento aumenta com o número de arvores na floresta (Kd-trees em Kd-forests), mas a partir da décima arvore não se tem mais muito ganho em performance, pelo menos nos testes realizados por eles. 
Locality Sensitive Hashing
A performance desse algoritmo é comparável com as Kd-tree mas seus resultados são levemente piores que elas, mas em contra partida LSH conseguem lidar com bancos de dados maiores de forma melhor sua performance permanece aproximadamente constante.
Bag-of-words Search
A performance deste terceiro algoritmo também decai com o aumento do banco de dados, mas por uma razão um pouco diferente. Nessa técnica a busca pelo vizinho mais próximo é entre as imagens representadas como histogramas ponderados e não individualmente entre cada característica.

##Observações importantes dos autores.
A performance dos métodos  Kd-trees e o bag-of-words decai conforme o banco de dados aumenta, mas isso não acontece com algoritmo de hash LSH que permanece constante para todos os bancos testados por eles.
LSH e Kd-trees requisitam a mesma quantidade de memória, e isso pode tornar o LSH preferível para grandes bancos de dados se a tendência continuar como eles descrevem.
O número de acertos com LSH diminui quando o banco de dados aumenta, mas mesmo assim sua performance se mantém constante enquanto a das Kd-trees diminui.
Memória RAM será o gargalo se testes e identificações com milhões de imagens é o objetivo, essa seria a parte essencial ser otimizada para permitir o trabalho com bancos maiores.

###KD-trees
 M. Muja and D. G. Lowe. Fast approximate nearest neighbors with automatic algorithm configuration. InInt. Conf. on Comp. Vision Theory and Applications, 2009
