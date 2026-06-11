# Segmentação de Peças Automotivas com YOLO26

## Sobre o Projeto

Este projeto apresenta a aplicação do modelo YOLO26 para a tarefa de segmentação de peças automotivas utilizando o conjunto de dados Carparts Segmentation.

O objetivo é identificar e segmentar automaticamente diferentes componentes de veículos em imagens, permitindo a comparação entre diferentes versões do modelo YOLO26 quanto à qualidade das segmentações geradas, desempenho e custo computacional.

Foram avaliadas diferentes arquiteturas da família YOLO26:

* YOLO26n-seg (Nano)
* YOLO26s-seg (Small)
* YOLO26m-seg (Medium)

## Dataset

O conjunto de dados utilizado foi o **Carparts Segmentation Dataset**, contendo imagens de veículos anotadas com diferentes categorias de peças automotivas.

As principais classes incluem:

* Para-choque dianteiro e traseiro
* Portas
* Capô
* Retrovisores
* Lanternas
* Vidros
* Rodas
* Porta-malas

## Execução do Projeto

O notebook disponibiliza duas formas de utilização:

### 1. Treinar os modelos

O notebook contém todas as etapas necessárias para:

* Configuração do ambiente;
* Treinamento dos modelos YOLO26;
* Avaliação dos resultados;

Esta opção é recomendada para quem deseja reproduzir integralmente os experimentos realizados.

### 2. Utilizar modelos já treinados

Também é possível utilizar os pesos previamente treinados disponibilizados pelo projeto.

Nesse caso, basta:

1. Baixar os arquivos de pesos disponibilizados;
3. Executar a seção de testes e inferência.

Dessa forma, não é necessário repetir o treinamento, reduzindo significativamente o tempo de execução.

## Testes e Inferência

O notebook possui uma seção específica para realização de testes em imagens externas.

As imagens de teste são carregadas a partir de uma pasta contendo os arquivos a serem processados.

Os modelos executam a segmentação das peças automotivas e salvam os resultados em diretórios separados, facilitando a comparação visual entre as diferentes arquiteturas avaliadas.

Contato: nicholas.silva@al.infnet.edu.br

