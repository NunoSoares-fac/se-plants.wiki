# Resumo

Neste repositório encontra-se a implementação do projeto "Watering From Twitter", desenvolvido pelo grupo 6 de Sistema Embutidos (FCUP 2021/2022).
A implementação de cada um dos sistemas encontram-se em branches próprios. O branch 'main' não contém código.

# Descrição e Objetivos do Projeto

O objetivo principal do projeto foi conseguir monitorizar e gerir duas plantas, escalável caso necessário, em simultâneo remotamente através do Android com auxílio do Twitter. 
Cada uma estará continuamente a ser monitorizada a nível de temperatura, luminosidade e humidade, com recurso a sensores ligados a uma placa Arduíno (por planta). 
Estes dados serão enviados para um RaspberryPi via WiFi e reencaminhados para um sistema Android com uma interface, a partir da qual um utilizador poderá ver os níveis das três variáveis medidas de cada planta, assim como ativar um atuador que representa o controlo da luminosidade de cada planta.
Para cada variável, existem limites que definem a transição entre o estado tolerável e o estado de stress e prejudicial para as plantas. Por exemplo, para a luminosidade, o valor limite define o nível de luminosidade mínimo para a planta sobreviver. Estes limites devem ser conhecidos pelo utilizador e capazes de ser alterados através do sistema Android.
Os dados monitorizados de cada planta também serão automaticamente “tweetados” na conta do Twitter da respetiva planta.


# Timeline

![image](https://user-images.githubusercontent.com/61277995/170240519-10bdaf73-f1e2-4fec-a234-8fb79527486d.png)

#Estado de desenvolvimento

### 17 Maio
Nesta fase tinhamos a parte do hardware montada bem como o servidor do Raspberry Pi pronto para receber comunicações, estando de acordo com a timeline prevista. 
Da parte do Android ainda não temos nada desenvolvido, constituindo a parte do projeto que está atrasada em relação ao previsto. Este atraso deveu-se em parte á semana académica, com a maior parte dos membros do grupo a ficarem doentes, o que impossibilitou o trabalho presencial, essencial nesta fase.
Nas próximas semanas iremos interligar os sistemas e avançar com a parte do Android.

### 30 Maio
Nesta fase, o software para Arduíno e RaspberryPi já se encontra finalizado, seguindo-se os testes de ligação.
A parte do Android está em início de desenvolvimento e irá receber atenção total por parte do grupo durante os próximos dias.

### 04 junho
Nesta fase já conseguimos concluir todos os objetivos propostos no início do projeto. No entanto iremos trabalhar em alguns objetivos adicionais para melhorar o sistema, entre os quais a possibilidade de registar no twitter a mudança de thresholds ou dos atuadores.

# Principais dificuldades
A dificuldade principal deu-se no desenvolvimento da aplicação Android. Uma vez que não possuímos experiência no Android Studio tivemos de usar algum do tempo previsto para estudar esta tecnologia. No entanto conseguimos recuperar esse tempo e desenvolver a aplicação como estava previsto.


# Desenvolvimentos

## Montagem do hardware
Nesta fase montamos todos os sensores no arduino, temperatura/humidade (DHT22), luminusidade (LDR) e colocamos nas plantas para perceber quais são os valores habituais e eventuais thresholds a serem definidos no futuro.
A nível de hardware, cada planta necessita dos seguintes componentes para ser monitorizada:
1 Arduíno
Placa Wi-Fi
1 Sensor LDR
1 Sensor DHT22
3 Leds de cores diferentes
Cabos
Resistências
Carregador

## Codigo Arduino
Podemos distinguir o trabalho feito neste campo em dois componentes, a comunicação com o hardware de cada planta e a comunicação com o Raspberry PI.
Na parte da comunicação com o hardware da planta foi desenvolvido código que permite ler os valores de cada sensor. No caso do sensor de luminosidade, o valor lido era analógico e pode ser lido através da função “analogRead”, que recebe como argumento a porta onde está ligado o sensor.
Já para ler as informações do DHT22, sensor de humidade e temperatura, foi utilizada a biblioteca “DHT sensor library” da Adafruit Industries (https://github.com/adafruit/DHT-sensor-library). Com esta biblioteca através das funções “readHumidity” e “readTemperature” conseguimos aceder a estes valores.
Para a comunicação usamos pacotes UDP com um JSON no interior. Estes pacotes são enviados do Arduino para Raspberry PI usando a wifi shield. Para a criação do JSON, todo o conteúdo é escrito usando funções nativas do C. Encontramos principalmente dificuldade, pois o sprinf() não tem suporte para “%f” no Arduino. Tivemos que recorrer uma função auxiliar para fazer a conversão de float para char[]. Após as mensagens estarem construidas são enviados dentro do JSON os dados dos valores lidos dos sensores. Do Raspberry PI é enviado a informação de quais atuadores terão que ser ligados e desligados (neste caso, os atuadores são os leds). Por fim adaptamos o código para que os pacotes sejam enviados com atraso mínimo 500ms entre cada pacotes nos sensores. Isto melhora a reação ao ler mensagem enviadas pelo Raspberry PI, visto que não é sempre aplicado o delay().
 

## Servidor no Raspberry PI
O Raspberry Pi funciona como o cérebro de todo o sistema, onde foi desenvolvido um servidor em NodeJS que vai ser usado para passar informação bidirecional entre o Arduíno e o Android.
É também neste componente que foi implementada a comunicação com o Twitter, para isso foi usado o módulo “twit”, uma API Client para Twitter que facilitou o envio de Tweets com o estado da planta. Para que este módulo funcione são necessárias as API Keys do Twitter que só estão disponíveis para contas developer.

Para permitir a comunicação com o Android e Raspberry PI foi desenvolvida uma API Rest com os seguintes End Points:
/info (GET) - Estado atual de cada planta.
/infoL (GET) - Dados dos leds, se estão ligados ou não.
/infoT (GET) - Obter os valores atuais dos thresholds em vigor.
/update (PATCH) - Ligar/desligar atuadores
/updateT (PATCH) - Modificar o valor dos thresholds

Para a comunicação com os arduinos foi criado um canal UDP. Este canal é responsável por transferir os valores atuais dos sensores para o Raspberry PI e por enviar o estado dos atuadores, que são calculados a partir dos thresholds definidos no Raspberry PI, do Raspberry para o Arduino.
Para mudar os estados dos LEDs usamos a função "update_led_state". Em suma, verificamos se os valores provenientes dos sensores estão dentro dos thresholds, caso não estejam, o valor dos LEDs passa para “1” que simboliza o atuador ligado. Também temos um ficheiro JSON “led_forced.json” que tem como tarefa ligar o atuador caso essa seja a indicação dada pelo utilizador no android.
Para diferenciar os dados dos sensores das 2 plantas nós usamos o IP de cada arduino. O array ips é responsável por guardar os IPs das duas plantas. 
Depois, em resposta aos dados enviados pelo Arduíno, o Raspberry verifica os thresholds e atualiza o estado dos leds que acaba por enviar para o Arduíno. Cada planta só recebe os dados correspondentes ao seu conjunto de LEDs.
 


## App Android
O sistema Android foi desenvolvido através do IDE “Android Studio” e em Java. O objetivo era desenvolver uma interface simples que mostrasse os dados de uma planta, e utilizar a framework “RestAssured” para facilitar as comunicações com o RaspberryPi.
Relativamente à interface, apesar do design ser simples, apresenta as funções necessárias para atingir os requisitos funcionais e de performance.
Por um lado, os dados obtidos do servidor (que por sua vez os obtém do Arduino) são demonstrados e  são atualizados a cada 2 segundos, tal como o estado dos atuadores (junto ao label “Active”) e inclusive os thresholds superior e inferior de cada variável.
Por outro lado, o utilizador pode modificar qualquer um dos thresholds (o botão “Change Thresholds” muda todos em simultâneo, mas os que não estiverem preenchidos são enviados com o valor atual) e inclusive ativar forçosamente um atuador, mantendo-o ligado até que este o desligue (ou reinicie a aplicação).
Apenas é possível ver os dados de uma planta de cada vez. Para ver os dados da outra planta, deve-se usar o botão “Change Plant”. Esta alteração é apenas no lado do cliente! Os nomes das plantas estão hardcoded, assim como o hostname do servidor.
O projeto partiu de um template fornecido pelo IDE, mas ao acrescentar a library externa do RestAssured, a compilação falhava. Tivemos de acrescentar algumas configurações no ficheiro de compilação Gradle do projeto. Porém, não foi suficiente, pois mais tarde encontrámos novos problemas ao utilizar a biblioteca do RestAssured, pelo que tivemos de reimplementar os pedidos REST utilizando código nativo Java. Para além disso, sem causa aparente, o debug através do IDE tornou-se impossível, porque era sempre levantada a exceção “DeadSystemException”. Testámos sempre  a aplicação num emulador no IDE com a versão 32 da API do Android.

# Resultados

Quantos aos resultados do trabalho, conseguimos criar uma "smart plant" com sucesso, capaz de publicar o estado no Twitter com a periodicidade programada.
O estado de cada planta está a ser publicado no Twitter a cada 10 segundos, de forma a podermos demonstrar a funcionalidade do sistema, no entanto, para um caso de uso normal, este valor deve ser aumentado de forma a não sobrecarregar a conta da planta com informações redundantes.
Um extra que conseguimos obter foi também a publicação de um Tweet quando se altera algum dos thresholds ou dos atuadores, indicando o valor antigo e o novo valor.
Todos os tweets feitos podem ser consultados na seguinte conta: https://twitter.com/BeepBopPlant 









