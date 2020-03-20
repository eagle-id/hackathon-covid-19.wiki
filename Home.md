# Bem-vindos ao hackathon-covid-19 wiki!

Aqui detalharemos como funcionará cada módulo que deverá ser desenvolvido durante o período deste Hackathon. Os 3 desafios consistem em:

### Chatbot para auto-exame
Este desafio consiste em elaborar um chatbot que permita o usuário realizar o auto-exame para verificar a possibilidade de infecção pelo **COVID-19** e quais medidas deverão ser seguidas caso haja suspeita. O objetivo é realizar uma triagem inicial, para evitar o superlotamento de postos de saúdes e hospitais, acalmar a população recomendado cuidados básicos como e assepsia e evitar contato com pessoas possivelmente infectadas e por fim direcionar pessoas com quadros mais avançados para um posto de saúde mais próximo. Para aceitar este desafio basta clicar aqui.

### Chat para atendimento via mensagem

### Chat por vídeo para tele-consulta

# 1 - Chatbot para Auto-exame

## Requisitos
### Dados Pessoais
Em um primeiro momento, o usuário deverá ser capaz de preencher os seguintes dados:
* Nome Completo
* Data de Nascimento
* Telefone
### Sintomas
A solução deverá conter uma lista com os sintomas comuns ao corona vírus e doenças similares (gripe, rinite, pneumonia, etc..), para que o usuário possa selecionar quais sintomas está sentindo no momento. Esta funcionalidade deverá:

1. Permitir que o usuário selecione quais sintomas está sentindo no momento

2. Possibilitar que o usuário preencha informações relevantes que o identifiquem como alguém do **Grupo de Risco** como: 

* Se é portador de doenças crônicas - **Hipertensão arterial, Diabetes, Câncer, etc..**
* Se possui doenças cardiovasculares ou pulmonares - **Asma, Bronquite, Arritmia Cardíaca, etc..**
* Gestantes

_**Obs:** Idosos também fazem parte do Grupo de Risco, porém esse dado deverá ser coletado no preenchimento dos [**Dados Pessoais**](https://github.com/eagle-id/hackathon-covid-19/wiki/_new#dados-pessoais)_

3. Ser capaz de diferenciar sintomas graves de sintomas considerados leves. Ex:
* **Sintomas graves:** Insuficiência respiratória, febre alta persistente (acima de 39° por 3 dias seguidos ou mais);
* **Sintomas leves:** Coriza, dor de cabeça

**OBS:** De acordo com a Organização Mundial de Saúde, os sintomas específicos variam, porém o quadro geral de sintomas seria este: 

`Os sintomas mais comuns do COVID-19 são febre, cansaço e tosse seca. Alguns pacientes podem ter dores, congestão nasal, corrimento nasal, dor de garganta ou diarréia. Esses sintomas geralmente são leves e começam gradualmente. Algumas pessoas são infectadas, mas não apresentam sintomas e não se sentem mal. A maioria das pessoas (cerca de 80%) se recupera da doença sem precisar de tratamento especial. Cerca de 1 em cada 6 pessoas que recebe COVID-19 fica gravemente doente e desenvolve dificuldade em respirar. As pessoas idosas e as que têm problemas médicos subjacentes, como pressão alta, problemas cardíacos ou diabetes, têm maior probabilidade de desenvolver doenças graves. Pessoas com febre, tosse e dificuldade em respirar devem procurar atendimento médico.`

Link para maiores informações: [Q&A Sobre Corona Vírus - OMS (em inglês)](https://www.who.int/news-room/q-a-detail/q-a-coronaviruses)