# ATIVIDADE 1 - DEFINIÇÃO DE PROJETO  

## 1) Membros de Equipe (nome completo e número de matrícula)  
- **GIANLUCA MARIANO SOBREIRO** - 22.122.011-4  
- **GUILHERME FORNAGIERO DE CARVALHO** - 22.122.016-3  
- **PAULO VINICIUS BESSA DE BRITO** - 22.122.005-6  
- **PEDRO AUGUSTO BENTO ROCHA** - 22.122.028-8  
- **THIAGO GARCIA SANTANA** - 22.122.003-1  

## 2) Título Original do TCC  
**IDENTIFICAÇÃO E REIDENTIFICAÇÃO CONTÍNUA DE PESSOAS EM AMBIENTES DE TRÁFEGO INTENSO UTILIZANDO ALGORITMOS DE VISÃO COMPUTACIONAL**  

## 3) Nome do orientador  
- Orientador: **Prof. Dr. Ricardo de Carvalho Destro**  
- Co-orientador: **Prof. Dr. Rogério Marcos Oréfice**  

## 4) Previsto desenvolver Interface?  
- ( ) Sim  
- (X) Não  

## 5) Objetivo do trabalho  
O objetivo do projeto é a solução e desenvolvimento de um sistema distribuído para o Metrô de São Paulo, capaz de gerar dados precisos sobre a circulação dos passageiros entre estações operadas pelo mesmo.  

Para isso, o foco é a **identificação/reidentificação de pessoas em tempo real** (utilizando um algoritmo de visão computacional pré-desenvolvido em um pacote Node) em um ambiente movimentado, e salvar esses dados em uma base de maneira assíncrona.  

Esses dados permitirão a geração de relatórios de fluxo de pessoas entre estações por terceiros ligados ao Metrô, de forma **diária ou semanal**.  

## 6) Qual o produto final?  
O produto final é um **sistema distribuído**, composto por:  
- Clientes (as câmeras das estações);  
- Servidores (servidores locais das estações e servidor pai do Metrô);  
- Bases de dados (temporária e definitiva), utilizadas para manipular/filtrar os dados de identificação de pessoas relevantes para a geração de relatórios.  

## 7) Quem é o usuário final deste produto?  
O **funcionário do Metrô de São Paulo** responsável pela análise de dados dos relatórios de fluxo, que terá acesso a uma base com informações simples e relevantes geradas pelo sistema.  

## 8) O que o usuário recebe de benefício ao usar esse produto?  
O usuário terá acesso a **dados e análises atualizadas** da circulação de pessoas no metrô.  

Isso permitirá:  
- Tomada de decisões mais rápidas, inteligentes e estratégicas;  
- Melhor entendimento sobre horários e locais de pico;  
- Planejamento de equipes em pontos necessários;  
- Planejamento de melhorias futuras nas linhas.  

## 9) Quais as funcionalidades da ferramenta (visão do usuário)?  
O sistema será responsável por:  
- Registrar e armazenar continuamente os dados de identificação e reidentificação de passageiros em tempo real;  
- Organizar essas informações para permitir a geração periódica de relatórios;  
- Fornecer relatórios sobre fluxo de circulação entre estações e períodos de maior movimento;  
- Apoiar o planejamento estratégico e operacional do Metrô.  

## 10) Quais tecnologias e ferramentas computacionais que pretendem usar neste projeto (TCC)?  
- **Cliente:** JavaScript, com o pacote …  
- **Algoritmo de visão computacional:** …  
- **Servidores:** .NET 8.0, AWS EC2, SQS e Lambda Functions  
- **Base de dados:** AWS RDS, com PostgreSQL  

## 11) Qual é o contexto de uso dessa aplicação?  
- **Quem:** Funcionário do Metrô que analisa dados de circulação.  
- **Onde:** O sistema de coleta de dados funciona nas estações do Metrô, enquanto o uso da informação acontece em um computador.  
- **Quando:** A coleta ocorre em **tempo real**; o funcionário utiliza os dados **periodicamente**, para gerar relatórios diários.  
- **Por quê:** Para obter informações sobre o fluxo de passageiros e otimizar as operações do Metrô.  