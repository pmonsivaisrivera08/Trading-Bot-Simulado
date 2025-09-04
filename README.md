

Trading Bot Simulator with Moving Average Crossover Strategy
This project is a basic trading bot simulator, developed in Python, that implements a "moving average crossover" strategy. Its purpose is to demonstrate in a simple way how an algorithmic trading strategy can work in a simulated environment, using randomly generated price data.

🚀 Features
Moving Average Crossover Strategy (MACD): The bot uses two exponential moving averages (a short-term and a long-term one) to generate buy and sell signals.

Buy Signal: When the short-term moving average crosses above the long-term moving average.

Sell Signal: When the short-term moving average crosses below the long-term moving average.

Complete Simulation: The code simulates a 200-day trading period, showing buy and sell operations in real time.

Capital Management: The bot starts with a fixed initial capital and calculates the final return, indicating whether there was a profit or a loss.

Easy to Understand: The code is designed to be clear and educational, ideal for those who are new to developing trading bots.

💻 Technologies Used
Python: The main programming language.

Pandas: A fundamental library for analyzing and manipulating price data.

📝 Usage
Clone this repository:
git clone https://github.com/your-username/your-repository-name.git

Install the dependencies:
pip install pandas

Run the script:
python your_file_name.py

📈 Simulation Results
When you run the script, you'll see a log of the trading operations and a final summary with the strategy's performance. In the current simulation, for example, the results showed a loss, which underscores the importance of market volatility and optimizing strategies.

Bash

--- Simulation Results ---
Initial Capital: 10000.00 USD
Final Capital: 9041.68 USD
LOSS: -958.32 USD
This project can serve as a starting point for experimenting with different trading strategies, technical indicators, and risk management.
__________________________________________________________________
Simulador de Bot de Trading con Estrategia de Cruce de Medias Móviles
Este proyecto es un simulador de un bot de trading básico, desarrollado en Python, que implementa una estrategia de "cruce de medias móviles" (Moving Average Crossover). Su propósito es demostrar de forma sencilla cómo una estrategia de trading algorítmico puede funcionar en un entorno simulado, utilizando datos de precios generados aleatoriamente.

🚀 Características
Estrategia de Cruce de Medias Móviles (MACD): El bot utiliza dos medias móviles exponenciales (una corta y una larga) para generar señales de compra y venta.

Señal de Compra: Cuando la media móvil corta cruza por encima de la media móvil larga.

Señal de Venta: Cuando la media móvil corta cruza por debajo de la media móvil larga.

Simulación Completa: El código simula un período de trading de 200 días, mostrando las operaciones de compra y venta en tiempo real.

Gestión de Capital: El bot comienza con un capital inicial fijo y calcula el rendimiento final, indicando si hubo una ganancia o una pérdida.

Fácil de Entender: El código está diseñado para ser claro y didáctico, ideal para quienes se inician en el desarrollo de bots de trading.

💻 Tecnologías Utilizadas
Python: El lenguaje de programación principal.

Pandas: Biblioteca fundamental para el análisis y manipulación de los datos de precios.

📝 Uso
Clona este repositorio:
git clone https://github.com/tu-usuario/nombre-del-repositorio.git

Instala las dependencias:
pip install pandas

Ejecuta el script:
python nombre_del_archivo.py

📈 Resultados de la Simulación
Al ejecutar el script, verás un registro de las operaciones de trading y un resumen final con el rendimiento de la estrategia. En la simulación actual, por ejemplo, los resultados mostraron una pérdida, lo que subraya la importancia de la volatilidad del mercado y de optimizar las estrategias.

Bash

--- Resultados de la Simulación ---
Capital Inicial: 10000.00 USD
Capital Final: 9041.68 USD
PÉRDIDA: -958.32 USD
Este proyecto puede ser un punto de partida para experimentar con diferentes estrategias de trading, indicadores técnicos y gestión de riesgos.
