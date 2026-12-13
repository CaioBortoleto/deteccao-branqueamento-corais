# Base de imagens

As imagens **não estão incluídas** neste repositório. As condições de uso das fontes originais permitem o uso acadêmico com citação, mas não a redistribuição da base.

## Fonte

- [Coral Reef Dataset – Kaggle (jxwleong, 2023)](https://www.kaggle.com/datasets/jxwleong/coral-reef-dataset), curadoria de:
  - **MCR LTER – Moorea Labeled Corals** (Moorea, Polinésia Francesa, 2008–2010), licença CC BY 4.0;
  - **CoralNet – Reef_research_Okinawa** (fonte nº 2091, Okinawa, Japão, 2002–2003).

O conjunto original não traz rótulos de branqueamento. A separação entre "saudável" e "branqueado" foi feita pelos autores, por inspeção visual. Os critérios estão na Seção 2.3.2 do artigo.

## Estrutura esperada

```
dataset/
├── bleaching/   # corais com sinais de branqueamento
└── healthy/     # corais saudáveis
```

O Keras atribui os índices das classes em ordem alfabética: `bleaching = 0` e `healthy = 1`.
