## Individual Representation

For representing each individual/solution in the population, a binary string of a length equal to the number of candidate sites for facility locations is used. Each bit of the string/chromosome indicates whether the corresponding candidate site is to be used as a facility location or not.

## Individual Evaluation

After producing each new individual, for every customer a link that has the minimum cost is made to an established facility and the associated cost is calculated as follows:

![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/1.svg)

Subject to:

![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/2.svg)

![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/3.svg)

Where:

- ![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/4.svg)

- ![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/5.svg)

- ![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/6.svg)

- ![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/7.svg)

- ![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/8.svg)

- ![](https://github.com/KowsarAtz/ga-uflp/blob/KraticaGA-SPLP/formulationImages/9.svg)