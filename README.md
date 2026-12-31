# Detecção de Fraudes em Cartões de Crédito

Projeto desenvolvido como desafio da [Digital Innovation One (DIO)](https://www.dio.me/) em parceria com o Santander.

## Objetivo

Aplicar técnicas de ciência de dados para identificar transações fraudulentas em operações com cartão de crédito.

## Dados

O conjunto de dados utilizado é o `creditcard.csv`. Por conter dados volumosos, o arquivo não deve ser versionado. Obtenha-o da fonte indicada pelo desafio e mantenha-o na pasta do projeto.

## Notebook

O notebook com a análise e os experimentos será disponibilizado em:

- `deteccao_de_anomalias_em_trasacoes_py.ipynb`

## Metodologia

1. Carregamento e exploração dos dados.
2. Preparação das variáveis e análise do desbalanceamento entre classes.
3. Aplicação e avaliação de métodos de detecção de anomalias.
4. Comparação dos resultados e discussão dos principais achados.

## Resultados

> Preencher após a conclusão dos experimentos no notebook.

- **Métodos avaliados:** a preencher.
- **Métricas finais:** a preencher.
- **Principais conclusões:** a preencher.

## Como executar

1. Coloque `creditcard.csv` na pasta do projeto.
2. Abra o notebook em Jupyter ou Google Colab.
3. Execute as células na ordem apresentada.

## Publicação no GitHub

Se o diretório ainda não estiver inicializado ou conectado ao repositório, substitua `<URL_DO_REPO>` pela URL do repositório e execute:

```bash
git init
git branch -M main
git remote add origin <URL_DO_REPO>
```

Para preparar e publicar os arquivos do projeto sem incluir o CSV:

```bash
git check-ignore -v creditcard.csv
git add .gitignore README.md deteccao_de_anomalias_em_trasacoes_py.ipynb
git status --short
git diff --cached --name-only
git commit -m "Adiciona estrutura inicial do projeto"
git push -u origin main
```

Confira a lista preparada para o commit e confirme que `creditcard.csv` não aparece antes de continuar.

## Tecnologias

- Python
- Jupyter Notebook / Google Colab
