# Resumo

Neste repositório encontra-se a implementação do projeto "Watering From Twitter", desenvolvido pelo grupo 6 de Sistema Embutidos (FCUP 2021/2022).
A implementação de cada um dos sistemas encontram-se em branches próprios. O branch 'main' não contém código.

# Descrição e Objetivos do Projeto

O objetivo principal do projeto é conseguir monitorizar e gerir duas plantas em simultâneo remotamente através do Android com auxílio do Twitter. 
Cada uma estará continuamente a ser monitorizada a nível de temperatura, luminosidade e humidade, com recurso a sensores ligados a uma placa Arduíno (por planta). 
Estes dados serão enviados para um RaspberryPi via WiFi e reencaminhados para um sistema Android com uma interface, a partir da qual um utilizador poderá ver os níveis das três variáveis medidas de cada planta, assim como ativar um atuador que representa o controlo da luminosidade de cada planta.
Para cada variável, existem limites que definem a transição entre o estado tolerável e o estado de stress e prejudicial para as plantas. Por exemplo, para a luminosidade, o valor limite define o nível de luminosidade mínimo para a planta sobreviver. Exclusivamente para a luminosidade, simulamos um atuador que será ativado automaticamente caso esse limite seja ultrapassado, e desativado quando for restabelecido. Estes limites devem ser conhecidos pelo utilizador e capazes de ser alterados através do sistema Android.
Através do RaspberryPi, os dados monitorizados de cada planta também serão automaticamente “tweetados” na conta do Twitter da respetiva planta.

# Timeline

![image](https://user-images.githubusercontent.com/61277995/170240519-10bdaf73-f1e2-4fec-a234-8fb79527486d.png)

#Etapas

## Montagem do hardware
Nesta fase montamos todos os sensores no arduino, temperatura/humidade (DHT22), luminusidade (LDR) e colocamos nas plantas para perceber quais são os valores habituais e eventuais thresholds a serem definidos no futuro. 

## Codigo Arduino
Neste componente foi desenvolvido o código para ler os valores dos sensores montados no arduíno bem como a parte que envia as mensagens UDP por WI-FI com estes valores para o servidor que está á escuta no Raspberry PI. 

## Servidor no Raspberry PI
No RPi foi desenvolvido um servidor em nodejs que recebe as mensagens vindas do arduíno, guardando os valores atuais num ficheiro json, valores estes que serão usados para fazer o tweet

## App Android
No Android foi feita uma interface que mostra os valores atuais de cada planta, uma página que permite alterar os valores de threshold para os quais os atuadores vão ligar, bem como uma página que permitirá ligar cada atuador.

#Estado de desenvolvimento

### 17 Maio
Nesta fase tinhamos a parte do hardware montada bem como o servidor do Raspberry Pi pronto para receber comunicações, estando de acordo com a timeline prevista. 
Da parte do Android ainda não temos nada desenvolvido, constituindo a parte do projeto que está atrasada em relação ao previsto. Este atraso deveu-se em parte á semana académica, com a maior parte dos membros do grupo a ficarem doentes, o que impossibilitou o trabalho presencial, essencial nesta fase.
Nas próximas semanas iremos interligar os sistemas e avançar com a parte do Android.





