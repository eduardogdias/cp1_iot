# CP1 - IoT - Análise de Dados de Consumidores de Energia


## Integrantes:
- André Geraldi Marcolongo - RM555285
- Eduardo Guilherme Dias - RM557886
- Gabriel Alves Thomaz - RM558637
- Pedro Abrantes Andrade - RM558186


---

1. Faça o clone do projeto:
````
git clone https://github.com/eduardogdias/cp4_iot.git
````

2. Abra o arquivo txt do Notebook Python, e cole o link no navegador.
3. Abra o arquivo `.ows` no Orange
**OBS:** Importe o arquivo `household_power_consumption.txt` no Import Options, insira o delimitador da célula para "Semicolon"
![](images/image1.png)
![](images/image2.png)
![](images/image3.png)

---

## Dataset 1: Individual Household Electric Power Consumption

Este conjunto de dados contém 2.075.259 medições de consumo de energia elétrica realizadas em uma residência localizada em Sceaux, França, entre dezembro de 2006 e novembro de 2010 (47 meses). As medições foram coletadas a cada minuto e incluem informações sobre o consumo de energia ativa e reativa, tensão elétrica, corrente e o consumo específico de energia em diferentes partes da casa (cozinha, aquecimento, outros aparelhos). Alguns valores estão ausentes em aproximadamente 1,25% das medições, o que é importante para quem for utilizar os dados, pois é preciso considerar essas lacunas na análise.

**Colunas:**

- Date: A data e hora da medição (formato: dd/mm/yyyy hh:mm:ss).
- Global_active_power: Potência ativa global (em kilowatts). Representa o consumo total de energia na casa.
- Global_reactive_power: Potência reativa global (em kilovolt-amperes reativos). Refere-se à energia consumida pelos aparelhos que não realizam trabalho útil, como motores e transformadores.
- Voltage: Tensão elétrica média (em volts) durante a medição.
- Global_intensity: Intensidade global (em amperes), que representa o total de corrente elétrica consumida.
- Sub_metering_1: Consumo de energia (em watt-horas) para a cozinha (aparelhos como fogões e micro-ondas).
- Sub_metering_2: Consumo de energia (em watt-horas) para aquecimento ou ar-condicionado.
- Sub_metering_3: Consumo de energia (em watt-horas) para outros aparelhos elétricos na residência, como máquinas de lavar, televisores e outros.

## Dataset 2: Appliances Energy Prediction

Este conjunto de dados contém informações coletadas durante 4,5 meses a cada 10 minutos, sobre o consumo de energia de aparelhos domésticos, além das condições ambientais da casa (temperatura e umidade), monitoradas por uma rede de sensores sem fio ZigBee. Os dados incluem medições de energia e dados meteorológicos de uma estação próxima (Chievres Airport, Bélgica), com o objetivo de prever o consumo de energia de diferentes aparelhos domésticos. Os dados também incluem duas variáveis aleatórias para testar modelos de regressão e filtrar atributos não preditivos.

**Colunas:**

- Appliance: Identificação do aparelho. Pode se referir a vários tipos de aparelhos como ventiladores, aquecedores ou ar-condicionado.
- Room: O cômodo da casa onde o aparelho está localizado, como sala de estar ou cozinha.
- Temperature: Temperatura ambiente (em °C) no momento da medição.
- Humidity: Nível de umidade (em %).
- Energy: A quantidade de energia consumida pelo aparelho (em kWh).
- Hour: A hora do dia em que a medição foi realizada.
- Day_of_week: O dia da semana em que a medição foi realizada, indicando se a medição ocorreu em um dia útil ou fim de semana.
