This wiki shows the analysis speed of Vaporetto and other tokenizers and morphological analyzers.

# Experimental Setup

We compared the following softwares:

* [KyTea](http://www.phontron.com/kytea/) (2020-04-03)
* [Vaporetto](https://github.com/legalforce-research/vaporetto) (v0.3.0)
* [MeCab](https://taku910.github.io/mecab/) (2020-09-14)
* [Kuromoji](https://github.com/atilika/kuromoji) (v0.9.0)
* [Lindera](https://github.com/lindera-morphology/lindera) (v0.8.1)
* [Sudachi](https://github.com/WorksApplications/Sudachi) (v0.5.3)
* [sudachi.rs](https://github.com/WorksApplications/sudachi.rs) (v0.6.2)

For Vaporetto and KyTea, we used the compact SVM model downloaded from [KyTea Models](http://www.phontron.com/kytea/model.html) page.
For MeCab, Kuromoji, and Lindera, we used IPADIC bundled in each software.
For Sudachi and sudachi.rs, we used sudachi-dictionary-20210802-core.

We tokenized *[I Am a Cat (by Soseki Natsume)](https://www.aozora.gr.jp/cards/000148/card789.html)*, which is available at Aozora Bunko, and measured elapsed time 100 times for each software.

The following is the specification of the used machine:

- CPU: Intel(R) Core(TM) i7-8086K CPU @ 4.00GHz
- Memory: 64GiB
- OS: CentOS Linux release 7.5.1804 (Core)

# Results

| Tool Name (version) | Speed [M chars/s] | STD           |
| ------------------- | -----------------:| -------------:|
| KyTea               |             1.460 |         0.012 |
| Vaporetto           |        **12.059** |         0.157 |
|                     |                   |               |
| MeCab               |             4.606 |         0.060 |
| Kuromoji            |             1.472 |         0.089 |
| Lindera             |             1.464 |         0.021 |
| Sudachi             |             0.320 |         0.023 |
| sudachi.rs          |             0.994 |         0.011 |