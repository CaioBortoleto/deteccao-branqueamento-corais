# Detecção de Branqueamento de Corais com Redes Neurais Convolucionais

Trabalho de Conclusão de Curso em **Ciência da Computação** pela **Faculdade de Americana (FAM)**, 2026.

**Autores:** Caio Henrique de Oliveira Bortoleto e Gabryel Upton Garcia Silva
**Orientador:** Prof. Esp. Lucas Serafim Parizotto

📄 Artigo completo: [`docs/TCC_Bortoleto_Upton_2026.pdf`](docs/TCC_Bortoleto_Upton_2026.pdf)

![Aplicação web classificando uma imagem de coral branqueado com 94,9% de confiança](docs/imagens/app-tela-completa.jpg)

---

## Sobre o projeto

O branqueamento de corais, intensificado pelo aquecimento dos oceanos, ameaça a biodiversidade marinha. O monitoramento ainda depende muito de especialistas analisando fotografias submarinas uma a uma, o que é lento e caro.

Este projeto desenvolve e avalia um **classificador de imagens baseado em aprendizado de máquina (deep learning)**. Ele recebe uma fotografia de recife e indica se os corais estão **saudáveis** ou **branqueados**. O objetivo é servir como triagem preliminar, que não substitui a avaliação de um especialista.

O trabalho também trata de uma questão central em ciência de dados: **quanto o resultado de um modelo realmente se generaliza**. Uma avaliação preliminar havia chegado a 100% de acurácia. A revisão do protocolo mostrou que esse número era otimista por causa de **vazamento de dados**: imagens duplicadas ficavam ao mesmo tempo no treino e na validação.

## Principais resultados

| Modelo | Validação cruzada (5 partes) | Teste independente (18 imagens) | AUC no teste |
|---|---|---|---|
| **CNN própria** | **84,3% ± 6,0** | **94,4%** (17 de 18) | **1,000** |
| MobileNetV2 (transfer learning) | 80,0% ± 10,6 | 83,3% (15 de 18) | 0,877 |

- A verificação por **hash perceptual (dHash)** encontrou **15 imagens duplicadas** e fotografias da mesma cena. A base passou de 103 para **88 imagens únicas**.
- Com as duplicatas, a validação cruzada chegava a **91,4%**, com uma das partes em 100%. Isso confirma que a avaliação original era otimista.
- No teste independente, a CNN própria identificou **todas as imagens de corais branqueados** (recall de 100% nessa classe).
- Com 18 imagens no teste, o intervalo de confiança é amplo (72,7% a 99,9%). Por isso, a média da validação cruzada é a estimativa mais estável do desempenho.

## A aplicação em funcionamento

A interface em Streamlit recebe uma fotografia, faz a classificação preliminar e mostra a confiança do modelo e as probabilidades de cada classe. As imagens abaixo são do **conjunto de teste independente**, que o modelo não viu durante o treinamento.

| Coral saudável | Coral branqueado |
|---|---|
| ![Classificação de um coral saudável com 100% de confiança](docs/imagens/classificacao-saudavel.jpg) | ![Classificação de um coral branqueado com 94,9% de confiança](docs/imagens/classificacao-branqueado.jpg) |

### Mapa de calor (Grad-CAM)

O Grad-CAM mostra quais regiões da imagem mais influenciaram a decisão. As áreas em vermelho e amarelo pesaram mais. No coral saudável, boa parte da atenção recaiu sobre os ramos do coral. No branqueado, a atenção ficou distribuída pela área clara do quadrado de monitoramento.

| Coral saudável | Coral branqueado |
|---|---|
| ![Grad-CAM do coral saudável](docs/imagens/gradcam-saudavel.jpg) | ![Grad-CAM do coral branqueado](docs/imagens/gradcam-branqueado.jpg) |

> O mapa também ajuda a identificar limitações. Em algumas imagens, o modelo dá peso às cordas e às molduras do quadrado de monitoramento, um sinal de **aprendizado por atalho** discutido no artigo.

<sub>Fotografias: MCR LTER – Moorea Coral Reef Long Term Ecological Research (CC BY 4.0), via Coral Reef Dataset (Kaggle).</sub>

## Metodologia

1. **Base de imagens:** 103 fotografias públicas do [Coral Reef Dataset (Kaggle)](https://www.kaggle.com/datasets/jxwleong/coral-reef-dataset), com origem no MCR LTER (Moorea, Polinésia Francesa) e no CoralNet (Okinawa, Japão), rotuladas pelos autores.
2. **Integridade e vazamento:** verificação dos arquivos com Pillow e busca de duplicatas e de fotos da mesma cena com hash perceptual.
3. **Pré-processamento:** redimensionamento para 224×224, normalização para [0, 1] e aumento de dados (rotação, deslocamento, cisalhamento, zoom e espelhamento) apenas no treino.
4. **Modelos:**
   - **CNN própria:** 3 blocos convolucionais (32, 64 e 128 filtros), Dropout de 40%, camada densa de 128 neurônios e saída sigmoide, com 11,2 milhões de parâmetros;
   - **MobileNetV2:** pré-treinada na ImageNet, com a base congelada (transferência de aprendizado).
5. **Avaliação:** validação cruzada estratificada e agrupada por cena em 5 partes, EarlyStopping com validação interna separada e conjunto de teste independente usado uma única vez. Métricas: acurácia, precisão, recall, F1-score e AUC.
6. **Aplicação web:** interface em **Streamlit**, que mostra a classificação, a confiança do modelo e um mapa de calor **Grad-CAM** com as regiões que mais influenciaram a decisão.

## Tecnologias

Python 3.11 · TensorFlow / Keras · scikit-learn · NumPy · pandas · Pillow · Matplotlib · Streamlit

## Estrutura do repositório

```
deteccao-branqueamento-corais/
├── app.py                             # aplicação web (Streamlit + Grad-CAM)
├── models/                            # coral_cnn_v2.keras (baixar da Release)
├── results/
│   └── experimento_v2/                # métricas do protocolo revisado e matriz de confusão
├── docs/
│   ├── TCC_Bortoleto_Upton_2026.pdf   # artigo completo
│   └── imagens/                       # capturas da aplicação usadas neste README
├── notebooks/
│   └── treinamento_cnn.ipynb          # treinamento da CNN (etapa preliminar)
├── dataset/
│   └── README.md                      # como montar a base (imagens não incluídas)
├── requirements.txt
└── .gitignore
```

> O notebook deste repositório corresponde à **etapa preliminar** do trabalho, com divisão simples de 80% e 20%. Os números da tabela acima vêm do **protocolo revisado** descrito no artigo.

## Como executar

```bash
git clone https://github.com/CaioBortoleto/deteccao-branqueamento-corais.git
cd deteccao-branqueamento-corais
python -m venv .venv
.venv\Scripts\activate        # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
```

### Aplicação web

1. Baixe o modelo treinado `coral_cnn_v2.zip` na página de [Releases](https://github.com/CaioBortoleto/deteccao-branqueamento-corais/releases/latest). Ele tem 134 MB e passa do limite de arquivos do GitHub, por isso não fica no repositório.
2. Extraia o arquivo `coral_cnn_v2.keras` do .zip para uma pasta `models/` na raiz do projeto:
   ```
   models/coral_cnn_v2.keras
   ```
3. Inicie a aplicação:
   ```bash
   streamlit run app.py
   ```
   O navegador abre em `http://localhost:8501`. Use **Enviar arquivo** para classificar qualquer foto de coral e marque **Mostrar mapa de calor (Grad-CAM)** para ver as regiões que pesaram na decisão.

As métricas da barra lateral vêm de `results/experimento_v2/`. A opção **Usar exemplo do dataset** lista as imagens das pastas locais `imagens_teste/` e `src/`, que não são distribuídas aqui por causa das licenças das fontes.

### Treinamento

Monte a pasta `dataset/` conforme as instruções em [`dataset/README.md`](dataset/README.md) e abra o notebook `notebooks/treinamento_cnn.ipynb`.

## Dados e licenças

As imagens **não são redistribuídas** neste repositório. A política de uso do MCR LTER (CC BY 4.0) pede a citação da fonte e não permite redistribuir os dados sem autorização. As imagens do CoralNet podem ser usadas em trabalhos acadêmicos, com citação. Todas as fontes estão citadas no artigo.

## Limitações e trabalhos futuros

- Base pequena (88 imagens únicas), de poucas fontes e com protocolo fotográfico semelhante.
- Rotulagem binária feita pelos autores, sem validação por especialista em biologia marinha.
- Risco de **aprendizado por atalho**: o modelo pode usar o brilho da imagem ou a origem da foto como pista.
- Próximos passos: ampliar a base com recifes brasileiros (gênero *Mussismilia*), usar rotulagem em níveis (cartela do CoralWatch), testar o ajuste fino (fine-tuning) de redes pré-treinadas e cruzar as classificações com dados de estresse térmico da NOAA Coral Reef Watch.

## Como citar

> BORTOLETO, C. H. O.; SILVA, G. U. G. **Utilização de Inteligência Artificial na detecção de Branqueamento de Corais**. Trabalho de Conclusão de Curso (Bacharelado em Ciência da Computação) – Faculdade de Americana, Americana, 2026.
