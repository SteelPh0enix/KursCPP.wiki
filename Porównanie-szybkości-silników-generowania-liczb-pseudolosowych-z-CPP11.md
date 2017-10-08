# Wstęp

Wiele osób nadal korzysta z przestarzałego ``std::rand`` do generowania liczb pseudolosowych w języku C++. Z racji że w C++11 pojawiła się biblioteka ``<random>``, która oferuje znacznie więcej lepszych (pod wieloma względami) metod generowania liczb pseudolosowych, postanowiłem empirycznie sprawdzić jeden z podstawowych parametrów jaki może interesować potencjalnego programistę - szybkość generowania.

Do testów wykorzystałem [biblioteki do mikrobenchmarków od Google](https://github.com/google/benchmark). Zrobiłem testy dla wszystkich dostępnych w STLu silników generowania liczb z użyciem jednolitej dystrybucji liczb całkowitych oraz rzeczywistych. Efekty przedstawiają sie następująco:

```
Run on (4 X 2394 MHz CPU s)
10/08/17 19:42:52
--------------------------------------------------------------------------------------------------
Benchmark                                                           Time           CPU Iterations
--------------------------------------------------------------------------------------------------
old_rand                                                           14 ns         14 ns   49777778
old_rand_int_range/1234/12345678                                   14 ns         15 ns   44800000
old_rand_real_range/1234/12345678                                  15 ns         15 ns   49777778
random_uniform_int_dist<std::minstd_rand0>/1234/12345678            8 ns          8 ns   74666667
random_uniform_int_dist<std::minstd_rand>/1234/12345678             7 ns          7 ns   89600000
random_uniform_int_dist<std::mt19937>/1234/12345678                10 ns         10 ns   74666667
random_uniform_int_dist<std::mt19937_64>/1234/12345678             22 ns         22 ns   29866667
random_uniform_int_dist<std::ranlux24_base>/1234/12345678          21 ns         20 ns   37333333
random_uniform_int_dist<std::ranlux48_base>/1234/12345678          25 ns         21 ns   29866667
random_uniform_int_dist<std::ranlux24>/1234/12345678              139 ns        138 ns    4977778
random_uniform_int_dist<std::ranlux48>/1234/12345678              287 ns        289 ns    2488889
random_uniform_int_dist<std::knuth_b>/1234/12345678                25 ns         25 ns   28000000
random_uniform_real_dist<std::minstd_rand0>/1234/12345678          15 ns         15 ns   44800000
random_uniform_real_dist<std::minstd_rand>/1234/12345678           13 ns         13 ns   56000000
random_uniform_real_dist<std::mt19937>/1234/12345678               12 ns         12 ns   56000000
random_uniform_real_dist<std::mt19937_64>/1234/12345678            19 ns         18 ns   40727273
random_uniform_real_dist<std::ranlux24_base>/1234/12345678         27 ns         25 ns   26352941
random_uniform_real_dist<std::ranlux48_base>/1234/12345678         17 ns         18 ns   40727273
random_uniform_real_dist<std::ranlux24>/1234/12345678             238 ns        241 ns    2986667
random_uniform_real_dist<std::ranlux48>/1234/12345678             541 ns        544 ns    1120000
random_uniform_real_dist<std::knuth_b>/1234/12345678               49 ns         49 ns   11200000
```