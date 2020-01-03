# WA analysis

The two-mode network WA has 12545 nodes, 7610 works, and 4935 authors. It has 20105 links.

[Results files](https://github.com/bavla/Tomo/tree/master/bib/res)

## Indegrees

The indegree of an author a is equal to the number of works that a coauthored.

```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      7942                    329.0000   Repovš Dušan
         2      8747                    322.0000   Perc Matjaž
         3      7886                    256.0000   Klavžar Sandi
         4      9416                    249.0000   Papageorgiou Nikolaos
         5      9042                    247.0000   Radulescu Vicentiu
         6      7690                    244.0000   Mohar Bojan
         7      8359                    174.0000   Škrekovski Riste
         8      9098                    153.0000   Banakh Taras
         9      7772                    152.0000   Žerovnik Janez
        10      7889                    147.0000   Šemrl Peter
        11      8327                    140.0000   Randić Milan
        12      7998                    135.0000   Brešar Matej
        13      7741                    130.0000   Marušič Dragan
        14      7692                    130.0000   Pisanski Tomaž
        15      8939                    113.0000   Dikranian Dikran
        16      8621                    110.0000   Romanovskij Valerij
        17      8465                    103.0000   Vidmar Gaj
        18      9048                     94.0000   Milanič Martin
        19      8445                     94.0000   Brešar Boštjan
        20      9364                     92.0000   Molica Bisci Giovanni
        21      8046                     91.0000   Forstnerič Franc
        22      8864                     85.0000   Cabello Justo Sergio
        23      9036                     84.0000   Stevanović Dragan
        24      7723                     79.0000   Globevnik Josip
        25      8513                     76.0000   Potočnik Primož
        26      9210                     74.0000   Szolnoki Attila
        27      8716                     71.0000   Fošner Ajda
        28      7805                     70.0000   Vukman Joso
        29      9040                     68.0000   Lusa Lara
        30      8030                     67.0000   Omladič Matjaž
        31      8751                     66.0000   Pohar Perme Maja
        32      8689                     64.0000   Klep Igor
        33      8911                     63.0000   Pasalic Enes
        34      8516                     62.0000   Kuzma Bojan
        35      9259                     61.0000   Pržulj Nataša
        36      7665                     60.0000   Batagelj Vladimir
        37      9328                     60.0000   Knor Martin
        38      8016                     58.0000   Stare Janez
        39      7935                     54.0000   Blejec Andrej
        40      8155                     53.0000   Drnovšek Roman
        41      8836                     53.0000   Kutnar Klavdija
        42      9258                     52.0000   Cristea Irina Elena
        43     11444                     50.0000   Gasiński Leszek
        44      9223                     50.0000   Dobson Edward Tauscher
        45      9065                     50.0000   Blagus Rok
        46      9109                     49.0000   Zdomskyy Lyubomyr
        47      8623                     48.0000   Peterin Iztok
        48      8035                     47.0000   Kovač Milena
        49      8664                     47.0000   Miklavič Štefko
        50      8507                     47.0000   Dolinar Gregor
--------------------------------------------------------
```

# Normalized WA

We apply the macro Norm2
https://github.com/bavla/biblio/tree/master/Pajek/macro
The size of the vector is equal to the number of rows (7610).
The fractional contribution is equal to the weighted indegree in the normalized network.
 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      7942                    157.1500   Repovš Dušan
         2      7690                    146.9929   Mohar Bojan
         3      8747                    125.9481   Perc Matjaž
         4      7886                    118.9786   Klavžar Sandi
         5      9416                    110.0833   Papageorgiou Nikolaos
         6      9042                    108.7000   Radulescu Vicentiu
         7      7889                    106.5000   Šemrl Peter
         8      7998                     89.4167   Brešar Matej
         9      7772                     77.5512   Žerovnik Janez
        10      8327                     76.0360   Randić Milan
        11      7723                     72.5000   Globevnik Josip
        12      9098                     67.7667   Banakh Taras
        13      8046                     65.8333   Forstnerič Franc
        14      8359                     64.7833   Škrekovski Riste
        15      7741                     60.3815   Marušič Dragan
        16      7692                     56.1600   Pisanski Tomaž
        17      8939                     53.7833   Dikranian Dikran
        18      9036                     46.8151   Stevanović Dragan
        19      8621                     44.3929   Romanovskij Valerij
        20      7805                     44.0000   Vukman Joso
        21      9364                     40.5000   Molica Bisci Giovanni
        22      8716                     38.4000   Fošner Ajda
        23      8445                     38.2452   Brešar Boštjan
        24      8864                     35.5139   Cabello Justo Sergio
        25      7666                     34.6667   Magajna Bojan
        26      8155                     34.1353   Drnovšek Roman
        27      9223                     33.8667   Dobson Edward Tauscher
        28      9048                     33.4845   Milanič Martin
        29      8030                     31.8020   Omladič Matjaž
        30      8513                     31.5667   Potočnik Primož
        31      8598                     30.3667   Moravec Primož
        32      8516                     30.0583   Kuzma Bojan
        33      8465                     29.6532   Vidmar Gaj
        34      7665                     29.0333   Batagelj Vladimir
        35      8689                     28.7833   Klep Igor
        36      8020                     28.7667   Krivec Rajmund
        37      9210                     28.7000   Szolnoki Attila
        38      8911                     28.7000   Pasalic Enes
        39      8330                     28.4500   Cimprič Jakob
        40      9258                     25.0833   Cristea Irina Elena
        41      9328                     24.7333   Knor Martin
        42      7691                     24.6167   Petkovšek Marko
        43      8664                     23.9500   Miklavič Štefko
        44      8092                     23.9167   Pavešić Petar
        45     11444                     23.8333   Gasiński Leszek
        46      9259                     22.7850   Pržulj Nataša
        47      7830                     22.7000   Gravner Janko
        48      9389                     22.3333   Simpson Alexander Keith
        49      8395                     21.6167   Bauer Andrej
        50      9384                     21.1667   Servadei Raffaella
--------------------------------------------------------
```

## Coauthorship network Co

Co = WA<sup>T</sup> * WA

Co[a,b] = number of works that authors a and b coauthored

### Link cut in Co at level 10

Edges with weight at least 10.

![Cut10](https://raw.githubusercontent.com/bavla/Tomo/master/bib/res/cut10.svg)

[PDF](https://github.com/bavla/Tomo/raw/master/bib/res/Cut10.pdf)

### Ps-cores of Co at level 20

For each node the sum of weights on incident edges is larger than 20.

![PsCore20](https://raw.githubusercontent.com/bavla/Tomo/master/bib/res/PsCore20.svg)

[PDF](https://github.com/bavla/Tomo/raw/master/bib/res/PsCore20.pdf)

## Fractional coauthorship network

The network N' is a Newman's normalization of the network WA. To compute it in Pajek we use the macro Norm2p

To get the fractional coauthorship network Ct' we compute the network N<sup>T</sup> * N', remove loops, and convert it to undirected network with sum weights.

### Ps-cores of Ct' at level 6

![CtPsCore6](https://raw.githubusercontent.com/bavla/Tomo/master/bib/res/CtPsCore6.svg)

[PDF](https://github.com/bavla/Tomo/raw/master/bib/res/CtPsCore6.pdf)

### General link islands of Ct' in the range [2,50]

There are 149 islands with the following distribution of their sizes

```
> table(as.vector(table(v4)))

   2    3    4    5    6    7    8    9   10   11   12   13   14   16   17   19   20   21
  41   25   15   12    7    5    2    4    4    2    7    3    1    3    2    1    3    1 
  25   26   30   31   33   40   42   47   49   50 3750 
   2    1    1    1    1    1    1    1    1    1    1 
```
We split them to three groups according to their sizes 
- 1-15, sizes 20-50
- 16-68, sizes 5-19
- 69-149, sizes 2-4 

**Islands 1-15**
![Islands 1-15](https://raw.githubusercontent.com/bavla/Tomo/master/bib/res/Islands1-15.svg)

[PDF](https://github.com/bavla/Tomo/raw/master/bib/res/Islands1-15.pdf)

**Islands 16-68**
![Islands 16-68](https://raw.githubusercontent.com/bavla/Tomo/master/bib/res/Islands16-68.svg)

[PDF](https://github.com/bavla/Tomo/raw/master/bib/res/Islands16-68.pdf)

**Islands 69-149**
![Islands 69-149](https://raw.githubusercontent.com/bavla/Tomo/master/bib/res/Islands69-149.svg)

[PDF](https://github.com/bavla/Tomo/raw/master/bib/res/Islands69-149.pdf)

