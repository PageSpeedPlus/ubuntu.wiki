**Inhaltsverzeichnis:**

1. [CPU Benchmark](#cpu-benchmark)
2. [Daten IO Benchmark](s#daten-io-benchmark)
3. [MySQL Benchmark](#mysql-benchmark)
4. [GPU Benchmark](#gpu-benchmark)
5. [DNS-Resolver Benchmark](#dns-resolver-performance-benchmark)


## Benchmark Ihres Systems (CPU, Daten IO, MySQL) durchführen mit `sysbench`

[sysbench](http://sysbench.sourceforge.net/) ist eine Benchmarksuite, welche es Ihnen erlaubt sich schnell einen Überblick über die Leistung Ihres Systems zu verschaffen, welcher wichtig ist, wenn Sie vorhaben eine Datenbank unter hoher Last laufen zu lassen. Dieses Tutorial erklärt Ihnen, wie Sie mit `sysbench` Ihre CPU, Daten IO und MySQL Leistung benchmarken.

Für die Richtigkeit der Inhalte dieses Tutorials gebe ich keinerlei Garantie.

**Installation von `sysbench`**

Unter Debian/Ubuntu kann `sysbench` wie folgt installiert werden:

```bash
apt-get install sysbench
```

Schauen Sie sich außerdem `man sysbench` an um mehr über seine Parameter zu erfahren.

Ich werde nun drei einfache, grundlegende Tests durchführen um die CPU-, Daten IO- und MySQL Leistung zu messen.

### CPU Benchmark

Sie können Ihre CPU Leistung wie folgt benchmarken:

```bash
sysbench –test=cpu –cpu-max-prime=20000 run
```

**Ausgabe:**

```bash
    sysbench 0.4.12: multi-threaded system evaluation benchmark
    
    Running the test with following options:  
    Number of threads: 1
    
    Doing CPU performance benchmark
    
    Threads started!  
    Done.
    
    Maximum prime number checked in CPU test: 20000
    
    Test execution summary:  
    total time: 23.8724s  
    total number of events: 10000  
    total time taken by event execution: 23.8716  
    per-request statistics:  
    min: 2.31ms  
    avg: 2.39ms  
    max: 6.39ms  
    approx. 95 percentile: 2.44ms
    
    Threads fairness:  
    events (avg/stddev): 10000.0000/0.00  
    execution time (avg/stddev): 23.8716/0.00
```

Sie werden eine Menge Zahlen sehen, die wichtigste ist jedoch total time (gesamte Zeit):

```bash
total time: `23.8724s`
```

Natürlich müssen Sie die Benchmarks mit anderen Systemen vergleichen um herauszufinden, ob Sie gut darstehen.

### Daten IO Benchmark

Um die Daten IO Leistung zu messen benötigen Sie zu allererst eine Datei, welche viel größer ist als Ihr Arbeitsspeicher (andernfalls wird Ihr System den Arbeitsspeicher zum cachen benutzen und damit die Benchmarkergebnisse verfälschen) – 150GB ist hierfür ein guter Wert:

```bash
sysbench –test=fileio –file-total-size=150G prepare
```

Anschließend können Sie die Benchmarks ausführen:

```bash
sysbench –test=fileio –file-total-size=150G –file-test-mode=rndrw –init-rng=on –max-time=300 –max-requests=0 run
```
**Ausgabe:**

```bash
    sysbench: /usr/lib/libmysqlclient.so.18: no version information available (required by sysbench)
    
    sysbench 0.4.12: multi-threaded system evaluation benchmark
    
    Running the test with following options:  
    Number of threads: 1  
    Initializing random number generator from timer.
    
    Extra file open flags: 0  
    128 files, 1.1719Gb each  
    150Gb total file size  
    Block size 16Kb  
    Number of random requests for random IO: 0  
    Read/Write ratio for combined random IO test: 1.50  
    Periodic FSYNC enabled, calling fsync() each 100 requests.  
    Calling fsync() at the end of test, Enabled.  
    Using synchronous I/O mode  
    Doing random r/w test  
    Threads started!  
    Time limit exceeded, exiting…  
    Done.
    
    Operations performed: 600 Read, 400 Write, 1186 Other = 2186 Total  
    Read 9.375Mb Written 6.25Mb Total transferred 15.625Mb (53.316Kb/sec)  
    3.33 Requests/sec executed
    
    Test execution summary:  
    total time: 300.0975s  
    total number of events: 1000  
    total time taken by event execution: 158.7611  
    per-request statistics:  
    min: 0.01ms  
    avg: 158.76ms  
    max: 2596.96ms  
    approx. 95 percentile: 482.29ms
    
    Threads fairness:  
    events (avg/stddev): 1000.0000/0.00  
    execution time (avg/stddev): 158.7611/0.00
```

Die wichtige Zahl ist der  Kb/sec  Wert:

```bash
Read 9.375Mb Written 6.25Mb Total transferred 15.625Mb (53.316Kb/sec)
```

Nach dem Benchmark sollten Sie die 150GB Datei wieder löschen:

```bash
sysbench –test=fileio –file-total-size=150G cleanup
```

### MySQL Benchmark

Um die MySQL Leistung zu messen müssen Sie zuerst eine Testtabelle in der Datenbank  testerstellen, welche 1,000,000 Datenreihen hat:

```bash
sysbench –test=oltp –oltp-table-size=1000000 –mysql-db=test –mysql-user=root –mysql-password=yourrootsqlpassword prepare
```

**Output:**

```bash
sysbench 0.4.12: multi-threaded system evaluation benchmark

No DB drivers specified, using mysql  
Creating table ’sbtest’…  
Creating 1000000 records in table ’sbtest’…  
```

Im Anschluss können Sie die MySQL Benchmarks wie folgt durchführen:

```bash
sysbench –test=oltp –oltp-table-size=1000000 –mysql-db=test –mysql-user=root –mysql-password=yourrootsqlpassword –max-time=60 –oltp-read-only=on –max-requests=0 –num-threads=8 run
sysbench –test=oltp –oltp-table-size=1000000 –mysql-db=test –mysql-user=root –mysql-password=yourrootsqlpassword –max-time=60 –oltp-read-only=on –max-requests=0 –num-threads=8 run
```

**Output:**

```bash
    sysbench 0.4.12: multi-threaded system evaluation benchmark
    
    No DB drivers specified, using mysql  
    Running the test with following options:  
    Number of threads: 8
    
    Doing OLTP test.  
    Running mixed OLTP test  
    Doing read-only test  
    Using Special distribution (12 iterations, 1 pct of values are returned in 75 pct cases)  
    Using „BEGIN“ for starting transactions  
    Using auto_inc on the id column  
    Threads started!  
    Time limit exceeded, exiting…  
    (last message repeated 7 times)  
    Done.
    
    OLTP test statistics:  
    queries performed:  
    read: 2253860  
    write: 0  
    other: 321980  
    total: 2575840  
    transactions: 160990 (2683.06 per sec.)  
    deadlocks: 0 (0.00 per sec.)  
    read/write requests: 2253860 (37562.81 per sec.)  
    other operations: 321980 (5366.12 per sec.)
    
    Test execution summary:  
    total time: 60.0024s  
    total number of events: 160990  
    total time taken by event execution: 479.3419  
    per-request statistics:  
    min: 0.81ms  
    avg: 2.98ms  
    max: 3283.40ms  
    approx. 95 percentile: 4.62ms
    
    Threads fairness:  
    events (avg/stddev): 20123.7500/63.52  
    execution time (avg/stddev): 59.9177/0.00
```

Die wichtige Zahl ist der Wert von transactions (pro Sekunde):

```bash
transactions: 160990 (2683.06 per sec.)
```

Um das System danach zu bereinigen (also die Tabelle zu entfernen) benutzen Sie:

```bash
sysbench –test=oltp –mysql-db=test –mysql-user=root –mysql-password=yourrootsqlpassword cleanup
```

#### Links

-   sysbench:  [http://sysbench.sourceforge.net/](http://sysbench.sourceforge.net/)
- [Benchmark von CPU, Daten IO & MySQL](https://www.howtoforge.de/anleitung/benchmark-ihres-systems-cpu-daten-io-mysql-durchfuhren-mit-sysbench/)

## GPU benchmark

Linux is not famous for its gaming abilities and possibilities, and it is only natural that there aren't many GPU benchmarking tools available with which users can test their graphics hardware. There are however some benchmarking suites that can help you determine the various aspects of your GPU performance with precision. These are very important for the drawing of solid conclusions, technical and numerical comparison, or for the satisfaction of a plain interest on how (well) things work. Technically speaking, all of the available GPU benchmarking tools in Linux only test under the OpenGL renderer of course. While your GPU may be compatible with some versions of Direct3D, it is not possible to test this renderer under Linux.

### GLX-Gears

GLX gears is a popular OpenGL test that is part of the “mesa-utils” package. Install the package on Ubuntu with this command:

```
sudo apt-get install mesa-utils
```

You can invoke it by typing “glxgears” on a terminal.

```
glxgears
```

This will open up a window with an OpenGL rendering of a simple arrangement of three rotating gears. The frame rate is measured and printed out on the terminal every five seconds. This tool is very old, very basic and only tests a small portion of today's OpenGL capabilities. Back in the old days, it was used to determine if the proprietary driver was installed and running properly as open source drivers were performing awfully enough to be perfectly noticeable during this test. Nowadays, you won't notice any difference between the two (in glxgears).

[![](https://www.howtoforge.com/images/linux_gpu_benchmark/pic_1.jpg)](https://www.howtoforge.com/images/linux_gpu_benchmark/big/pic_1.jpg)

### GL Mark 2

GL mark is a much richer benchmarking tool developed by the kind people behind the Linaro distribution. Contrary to glxgears, glmark offers a rich set of tests that concern different aspects of your graphics unit performance (buffering, building, lighting, texturing etc), allowing for a much more comprehensive and meaningful test. Each test is conducted for 10 seconds and the frame rate is counted individually. In the end, users get a performance score based on all previous tests. I like this tool for its simplicity and flawless operation. You can find it as a pre-built package in most distributions under the name “glmark2”. Install it with:

```
sudo apt-get install glmark2
```

on Ubuntu.

After installing it, you may run it by typing “glmark2” on a terminal.

```
glmark2
```

[![](https://www.howtoforge.com/images/linux_gpu_benchmark/pic_2.jpg)](https://www.howtoforge.com/images/linux_gpu_benchmark/big/pic_2.jpg)

[![](https://www.howtoforge.com/images/linux_gpu_benchmark/pic_3.jpg)](https://www.howtoforge.com/images/linux_gpu_benchmark/big/pic_3.jpg)

### Unigine Benchmark Products

Finally, for users that seek something more advanced that the previous two tools, there are four benchmark tools that use the Unigine 3D engine. These are the Valley, Heaven, Tropics and Sanctuary which offer free versions that can be  [downloaded](https://unigine.com/products/heaven/download/) from the Unigine website. These benchmarking tools boast real-time ambient occlusion, interplaying lights from different sources, HDR renderings, realistic water and a dynamic sky with atmospheric light scattering. Users may also set the anti-aliasing levels, texture quality and filtering, anisotropy and shader quality. Besides hitting that “benchmark” button that will test your hardware in 10 steps, you may also wander around freely, change the time of day (which changes the lighting of the world) and accurately determine the conditions that “bend” your hardware the most.

[![](https://www.howtoforge.com/images/linux_gpu_benchmark/pic_4.jpg)](https://www.howtoforge.com/images/linux_gpu_benchmark/big/pic_4.jpg)

[![](https://www.howtoforge.com/images/linux_gpu_benchmark/pic_5.jpg)](https://www.howtoforge.com/images/linux_gpu_benchmark/big/pic_5.jpg)

## DNS-Resolver Performance Benchmark

Benötigte Zeit für eine einzelne DNS Abfrage in der Shell ausgeben:

```bash
dig google.com | grep "Query time"
```
Evtl. Paket “`dnsutils`” für “`dig`”-Kommando nach installieren:

```bash
apt-get update && apt-get -y install dnsutils
```





