# Avaliador de Transcrição Automática (HTR) para Documentos Históricos

Este repositório contém um script em Python desenvolvido para avaliar a precisão de modelos de Reconhecimento Automático de Texto Manuscrito (HTR), como os gerados pelo Transkribus, em corpora de documentos históricos.

O script calcula automaticamente a **Taxa de Erro de Palavra (WER)** e a **Taxa de Erro de Caractere (CER)** comparando as transcrições automáticas com as transcrições manuais de referência (padrão-ouro). Ele foi construído pensando nas especificidades da pesquisa em Filologia e Humanidades Digitais, contando com um módulo personalizável para expansão de abreviações e padronização ortográfica antes do alinhamento dos textos.

## 🚀 Funcionalidades

* **Cálculo preciso de WER e CER** utilizando a biblioteca padrão-ouro `jiwer` (versão 3.0+).
* **Módulo de expansão filológica:** Permite configurar regras personalizadas de expansão de abreviações comuns em manuscritos e uso de Expressões Regulares (Regex).
* **Processamento em lote:** Analisa múltiplos arquivos `.txt` simultaneamente.
* **Limpeza automatizada:** Remoção de pontuação, acentos e conversão para minúsculas para focar na estrutura do texto.
* **Geração de relatórios:** Exporta os dados para CSV, um resumo global em TXT e um gráfico de dispersão em PNG.

## 📋 Pré-requisitos

Certifique-se de ter o Python instalado. O script utiliza as bibliotecas `jiwer` (para os cálculos de distância de Levenshtein) e `matplotlib` (para a visualização gráfica).

Instale as dependências via terminal garantindo as versões mais recentes:

```bash
pip install "jiwer>=3.0.0" matplotlib
```

## 📂 Estrutura de Pastas

Para rodar o script, seu projeto deve ter a seguinte estrutura:

```text
seu_repositorio/
│
├── avaliador_htr.py         # O script principal
├── htr/                     # Pasta com os arquivos .txt gerados pelo Transkribus
└── referencia/              # Pasta com os arquivos .txt revisados (Padrão-Ouro)
```

*Atenção: Os arquivos dentro da pasta `htr` e `referencia` devem ter exatamente o mesmo nome para que o script consiga pareá-los.*

## ⚙️ Como Personalizar para o seu Corpus

Abra o arquivo `avaliador_htr.py` e edite a **ÁREA DE PERSONALIZAÇÃO**. Você não precisa entender de programação avançada para adaptar o script ao seu corpus.

1. **Substituições Simples:** Adicione termos no dicionário `SUBSTITUICOES_SIMPLES` (ex: `"xpo": "christo"`).
2. **Substituições via Regex:** Adicione padrões na lista `SUBSTITUICOES_REGEX` para lidar com variações de diacríticos e espaçamentos.
3. **Limite de Tolerância:** Altere a variável `LIMITE_TOLERANCIA_WER` (padrão: 20.0) para definir a partir de qual porcentagem de erro o documento recebe um selo de alerta para revisão manual.

## ▶️ Como Executar

Após configurar suas pastas e personalizar suas abreviações, basta rodar o script no terminal:

```bash
python avaliador_htr.py
```

## 📊 Saídas Geradas

O script criará automaticamente três arquivos na pasta raiz:

1. `relatorio_corpus_lote.csv`: Planilha detalhada com os erros por documento e indicação de revisão.
2. `resumo_global.txt`: Resumo rápido com as métricas médias de todo o corpus.
3. `grafico_erros_htr.png`: Gráfico de dispersão visualizando a taxa de erro (WER e CER) de cada documento, facilitando a identificação de textos problemáticos.
