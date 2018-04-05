| Data | Versão | Descrição | Autor |
|----|------|-------------------------------|-----------|
| 03/04/2018 | 0.1 | Abertura do documento | Stéfane Souza |
| 03/04/2018 | 0.2 | Introdução, Representação da Arquitetura, Restrições e Metas Arquiteturais e Visão Lógica | Stéfane Souza |

## 1. Introdução
### 1.1 Finalidade
<p align ="justify"> A finalidade deste documento é apresentar a arquitetura escolhida para a construção do projeto. Serão expostas as visões arquiteturais utilizadas, tendo como objetivo deixar de forma explícita as decisões estabelecidas.

### 1.2 Escopo
<p align ="justify"> FGA - The Endless Game é um jogo de estratégia 2D direcionado para o público-alvo que são os alunos da Universidade de Brasília do Campus Game, especialmente alunos de Engenharia de Software. Este documento foi construído sobre a visão arquitetural utilizada na implementação do projeto.

## 2. Representação da Arquitetura
<p align ="justify"> A arquitetura adotada para o desenvolvimento do projeto é a Model-View-Controller (MVC) que é adotada pelo Java.

* Model: É a que manipula informações de forma mais detalhada, sendo responsável pela leitura e escrita de dados, e também de suas validações. 

* View: É a responsável por formatar as informações e apresentá-las ao usuário de forma organizada.

* Controller: É responsável por receber todas as requisições do usuário. Esta é usada para comunicação com a Model e renderização das Views, com informações procedentes da Model.
 
![MVC](https://i.imgur.com/Y7CXiZc.png)   
[Processo do MVC](https://commons.wikimedia.org/wiki/File%3AMVC-Process.svg)   

## 3. Restrições e Metas Arquiteturais
<p align ="justify"> O projeto utilizará a linguagem Java e o ambiente de desenvolvimento é o Eclipse. O game será desenvolvido usando a biblioteca JPlay e deve seguir os requisitos não-funcionais listados no NFR como desempenho, entretenimento, diversão, familiaridade com o jogo e outros. 

## 4. Visão Lógica
<p align ="justify"> FGA - The Endless Game será desenvolvido em Java com a utilização da biblioteca JPlay, seguindo os padrão de Model, View e Controller. Interagindo com um jogador (one player) e tendo <i>Game Controller</i> como responsável pelo funcionamento geral do jogo.

### 4.1 Diagrama de Classe
