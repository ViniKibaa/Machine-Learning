# Projeto de Clusterização com Machine Learning

## 📌 Sobre o Projeto

Este projeto utiliza técnicas de **Machine Learning Não Supervisionado** para segmentar usuários em grupos de interesse através do algoritmo **K-Means**.

O objetivo é auxiliar estratégias de marketing, identificando padrões de comportamento e preferências dos usuários para permitir campanhas mais personalizadas e eficientes.

A aplicação foi desenvolvida utilizando **Python** e **Streamlit**, permitindo que usuários façam upload de arquivos CSV e obtenham previsões de grupos automaticamente.

---

## 🚀 Tecnologias Utilizadas

- Python
- Streamlit
- Pandas
- Scikit-Learn
- Joblib

---

## 📊 Funcionamento

O sistema recebe um arquivo CSV contendo informações dos usuários.

Durante o processamento:

1. Os dados categóricos são codificados utilizando um encoder previamente treinado.
2. Os dados são normalizados com um scaler salvo durante o treinamento.
3. O modelo K-Means realiza a previsão do cluster correspondente para cada registro.
4. Os resultados são exibidos na interface e podem ser baixados em formato CSV.

---

## 🏷️ Grupos Identificados

### Grupo 0
Público jovem com forte interesse em:
- Moda
- Música
- Aparência

### Grupo 1
Público com interesse em:
- Futebol americano
- Basquete
- Banda
- Rock
- Atividades esportivas e culturais

### Grupo 2
Público equilibrado com interesse em:
- Música
- Dança
- Moda

---

## 📂 Estrutura do Projeto

```text
clustering-ML/
│
├── App.py
├── encoder.pkl
├── scaler.pkl
├── kmeans.pkl
├── novas_entradas.csv
├── requirements.txt
└── README.md
```

## ⚙️ Instalação

Clone o repositório:

git clone <url-do-repositorio>

Acesse a pasta do projeto:

cd clustering-ML

## Instale as dependências:

pip install -r requirements.txt

## ▶️ Executando a Aplicação

Para iniciar o sistema:

streamlit run App.py

## 📥 Utilização
Abra a aplicação no navegador.
Faça upload de um arquivo CSV.
Aguarde o processamento.
Visualize os grupos previstos.
Baixe o arquivo com os resultados completos.

## 🎯 Objetivo Acadêmico

Este projeto foi desenvolvido com fins educacionais para demonstrar a aplicação prática de técnicas de:

Pré-processamento de dados
Clusterização
Machine Learning Não Supervisionado
Deploy de modelos com Streamlit

## 👥 Nome dos Participantes

José Vinicius / 01713087
Pedro Henrique / 01698941
Rodrigo Alessandro / 01709189
Paulo Henrique / 01723402
Rafael Kauã / 01709417
Bruno cauã / 01709543

Nome do Grupo: ______________________________________
