## Test Cases

| instance group                      | number of instances | dimension  |
| ----------------------------------- | ------------------- | ---------- |
| cap41-44, cap51, cap61-64, cap71-74 | 13                  | 16 * 50    |
| cap81-84, cap91-94, cap101-104      | 12                  | 25 * 50    |
| cap111-114, cap121-124, cap131-134  | 12                  | 50 * 50    |
| capa, capb, capc                    | 3                   | 100 * 1000 |



## Computer Environment

- Operating System: Debian GNU/Linux 10
- Architecture: x86_64
- Processor: Intel(R) Core(TM) i7-3610QM CPU @ 2.30GHz
- Memory: 8GiB SODIMM DDR3 Synchronous 1600 MHz (0.6 ns)


## Results

### Columns Description
- _**instance**_: name of the dataset instance from ORLIB benchmark.
- _**dimension**_:  size of the instance; e.g. 16 * 50 means 16 candidate sites for facility locations and a total number of 50 customers.
- _**avg. generation**_: average generation number needed to obtain the optimal solution.
- _**avg. time**_: average time (in seconds) needed to obtain the optimal solution.
- _**max. generation**_: maximum generation number needed to obtain the optimal solution.
- _**max. time**_: maximum time (in seconds) needed to obtain the optimal solution.

| instance         | dimension  | avg. generation | avg. time | max. generation | max. time |
| ---------------- | ---------- | --------------- | --------- | --------------- | --------- |
| cap/40/cap41     | 16 * 50    | 7.5             | 0.086     | 11              | 0.129     |
| cap/40/cap42     | 16 * 50    | 8.05            | 0.092     | 12              | 0.139     |
| cap/40/cap43     | 16 * 50    | 8.55            | 0.097     | 13              | 0.149     |
| cap/40/cap44     | 16 * 50    | 7.28            | 0.082     | 12              | 0.136     |
| cap/50/cap51     | 16 * 50    | 8.56            | 0.098     | 13              | 0.149     |
| cap/60/cap61     | 16 * 50    | 7.53            | 0.085     | 11              | 0.125     |
| cap/60/cap62     | 16 * 50    | 7.82            | 0.089     | 12              | 0.136     |
| cap/60/cap63     | 16 * 50    | 8.93            | 0.101     | 15              | 0.167     |
| cap/60/cap64     | 16 * 50    | 7.72            | 0.088     | 11              | 0.128     |
| uncap/70/cap71   | 16 * 50    | 7.45            | 0.085     | 11              | 0.125     |
| uncap/70/cap72   | 16 * 50    | 8.29            | 0.095     | 13              | 0.148     |
| uncap/70/cap73   | 16 * 50    | 8.93            | 0.102     | 15              | 0.178     |
| uncap/70/cap74   | 16 * 50    | 7.37            | 0.083     | 12              | 0.133     |
| cap/80/cap81     | 25 * 50    | 13.64           | 0.169     | 27              | 0.311     |
| cap/80/cap82     | 25 * 50    | 15.4            | 0.189     | 25              | 0.292     |
| cap/80/cap83     | 25 * 50    | 21.32           | 0.249     | 236             | 2.46      |
| cap/80/cap84     | 25 * 50    | 12.45           | 0.151     | 40              | 0.461     |
| cap/90/cap91     | 25 * 50    | 13.97           | 0.173     | 24              | 0.302     |
| cap/90/cap92     | 25 * 50    | 15.74           | 0.193     | 32              | 0.377     |
| cap/90/cap93     | 25 * 50    | 23.02           | 0.268     | 282             | 2.97      |
| cap/90/cap94     | 25 * 50    | 11.61           | 0.141     | 46              | 0.529     |
| uncap/100/cap101 | 25 * 50    | 14.12           | 0.175     | 23              | 0.279     |
| uncap/100/cap102 | 25 * 50    | 16.23           | 0.198     | 28              | 0.327     |
| uncap/100/cap103 | 25 * 50    | 21.88           | 0.255     | 236             | 2.488     |
| uncap/100/cap104 | 25 * 50    | 11.72           | 0.142     | 23              | 0.267     |
| cap/110/cap111   | 50 * 50    | 46.79           | 0.58      | 784             | 8.945     |
| cap/110/cap112   | 50 * 50    | 64.67           | 0.779     | 395             | 4.389     |
| cap/110/cap113   | 50 * 50    | 108.2           | 1.258     | 616             | 6.813     |
| cap/110/cap114   | 50 * 50    | 27.74           | 0.35      | 87              | 1.025     |
| cap/120/cap121   | 50 * 50    | 51.5            | 0.634     | 518             | 5.954     |
| cap/120/cap122   | 50 * 50    | 51.74           | 0.632     | 350             | 4.06      |
| cap/120/cap123   | 50 * 50    | 100.95          | 1.177     | 821             | 9.225     |
| cap/120/cap124   | 50 * 50    | 30.75           | 0.384     | 165             | 1.867     |
| uncap/130/cap131 | 50 * 50    | 43.82           | 0.548     | 479             | 5.562     |
| uncap/130/cap132 | 50 * 50    | 61.05           | 0.739     | 451             | 5.14      |
| uncap/130/cap133 | 50 * 50    | 108.65          | 1.269     | 1035            | 11.365    |
| uncap/130/cap134 | 50 * 50    | 29.31           | 0.368     | 174             | 1.966     |
| uncap/a-c/capa   | 100 * 1000 | 75.59           | 1.22      | 447             | 6.388     |
| uncap/a-c/capb   | 100 * 1000 | 480.33          | 7.167     | 4709            | 68.835    |
| uncap/a-c/capc   | 100 * 1000 | 934.35          | 14.159    | 3417            | 51.471    |