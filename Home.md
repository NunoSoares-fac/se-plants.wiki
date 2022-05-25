Welcome to the se-plants wiki!

# Descrição e Objetivos do Projeto

O objetivo principal do projeto é conseguir monitorizar e gerir duas plantas em simultâneo remotamente através do Android com auxílio do Twitter. 
Cada uma estará continuamente a ser monitorizada a nível de temperatura, luminosidade e humidade, com recurso a sensores ligados a uma placa Arduíno (por planta). 
Estes dados serão enviados para um RaspberryPi via WiFi e reencaminhados para um sistema Android com uma interface, a partir da qual um utilizador poderá ver os níveis das três variáveis medidas de cada planta, assim como ativar um atuador que representa o controlo da luminosidade de cada planta.
Para cada variável, existem limites que definem a transição entre o estado tolerável e o estado de stress e prejudicial para as plantas. Por exemplo, para a luminosidade, o valor limite define o nível de luminosidade mínimo para a planta sobreviver. Exclusivamente para a luminosidade, simulamos um atuador que será ativado automaticamente caso esse limite seja ultrapassado, e desativado quando for restabelecido. Estes limites devem ser conhecidos pelo utilizador e capazes de ser alterados através do sistema Android.
Através do RaspberryPi, os dados monitorizados de cada planta também serão automaticamente “tweetados” na conta do Twitter da respetiva planta.

# Timeline

![image](https://user-images.githubusercontent.com/61277995/170240519-10bdaf73-f1e2-4fec-a234-8fb79527486d.png)




