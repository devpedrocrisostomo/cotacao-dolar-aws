# Cotação do dólar na AWS

Projeto em construção para coletar todos os dias a cotação do dólar (PTAX) publicada pelo Banco Central, guardar o histórico e consultá-lo com SQL.

## Etapas

- [ ] Script Python que busca a cotação e salva em CSV
- [ ] Testes
- [ ] Arquivos salvos no Amazon S3
- [ ] Execução diária com AWS Lambda e EventBridge Scheduler
- [ ] Consultas SQL no Amazon Athena

## Fonte dos dados

[API PTAX do Banco Central do Brasil](https://dadosabertos.bcb.gov.br/dataset/dolar-americano-usd-todos-os-boletins-diarios), com dados abertos.
