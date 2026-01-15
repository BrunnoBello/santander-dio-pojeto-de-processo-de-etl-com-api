# 🚀 Pipeline de ETL: Geração de Mensagens Personalizadas
### Projeto desenvolvido para o Bootcamp Santander Academy em parceria com a [DIO](https://www.dio.me/).

## 📋 Sobre o Projeto
O objetivo original deste desafio era extrair dados de uma base CSV, utilizar a API do Google Gemini para gerar mensagens personalizadas e carregar os dados formatados. 

> **Destaque Técnico:** Devido a instabilidades e inviabilidade técnica no uso de APIs externas durante o desenvolvimento, optei por uma abordagem de **Engenharia de Dados resiliente**. Implementei a lógica de transformação diretamente em Python, garantindo que o pipeline fosse concluído com sucesso, sem custos e sem dependências externas.

## 🛠️ Tecnologias Utilizadas
* **Python 3.x**: Linguagem principal.
* **Pandas**: Biblioteca para manipulação e análise de dados.
* **Google Colab**: Ambiente de desenvolvimento em nuvem.

## 🔄 O Ciclo ETL



### 1. Extração (Extract)
Leitura de uma base de dados em formato `.csv` (criada manualmente para o projeto), contendo informações de clientes, contas e tipos de cartões.

### 2. Transformação (Transform)
* **Análise de Dados**: Aplicação de boas práticas para análise da estrutura da tabela.
* **Processamento de Mensagens**: Criação de funções personalizadas em Python que automatizam a saudação para cada cliente com base em seus dados específicos, substituindo a necessidade de chamadas de API de terceiros.
* **Saneamento**: Tratamento de espaços e normalização de strings.

### 3. Carregamento (Load)
* Geração de um novo arquivo final pronto para uso em ferramentas de escritório como o **Microsoft Excel**.
* Ajuste de **Delimitadores** (uso de `;`) e **Encoding** (`utf-8-sig`) para garantir que o arquivo não apresentasse "dados poluídos" ou erros de acentuação.

## 🔗 Notebook do Projeto
Você pode conferir todo o código e as análises realizadas diretamente no Google Colab através do link abaixo:
👉 [Acessar Projeto no Google Colab](https://colab.research.google.com/drive/1CRA0CGDaXCVaetLOVoYqjP0DgA80cRUE#scrollTo=xZbrKZvMq3RP)

## 💡 Aprendizados Adquiridos
* **Resiliência em Pipelines**: Capacidade de adaptar o projeto quando ferramentas externas falham.
* **Tratamento de Codificações**: Domínio de Encodings para evitar caracteres corrompidos.
* **Padronização de Delimitadores**: Compreensão de como diferentes sistemas (S.O e Excel) interpretam arquivos CSV.
* **Boas Práticas**: Organização de código para análise e limpeza de dados estruturados.

---
Desenvolvido por [Seu Nome] - Conecte-se comigo no [LinkedIn](SEU_LINK_AQUI)!
