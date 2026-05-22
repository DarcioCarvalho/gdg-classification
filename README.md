# Classificação de Perfil de Sabor de Whisky

Projeto de **classificação multiclasse** desenvolvido no Databricks. Utiliza características físico-químicas e sensoriais de whiskies para prever o perfil de sabor de cada amostra, passando por todas as etapas do ciclo de vida de ML: geração de dados, treinamento, validação e serving.

---

## Visão geral dos notebooks

| Notebook | Descrição |
|----------|-----------|
| `01_Whisky_DataGeneration` | Gera o dataset sintético (2 000 treino + 200 validação) e persiste no Unity Catalog |
| `02_Whisky_MultiModel_Classification` | Treina 3 modelos, compara por F1 Score e registra o melhor no Unity Catalog |
| `03_Whisky_Validation_and_Serving` | Valida o modelo champion em dados independentes e cria o endpoint se F1 > 90% |
| `04_Whisky_Endpoint_Consumer` | Consome o endpoint com dados de teste e exibe as predições |

### Classes preditas

| Classe | Rótulo | Inspiração regional |
|--------|--------|---------------------|
| `0` | Smoky & Peaty | Estilo Islay |
| `1` | Fruity & Floral | Estilo Lowlands |
| `2` | Rich & Spicy | Estilo Speyside |

### Modelos comparados

| Complexidade | Algoritmo |
|---|---|
| Simples | Regressão Logística Multinomial |
| Intermediário | Random Forest |
| Avançado | XGBoost |

---

## Pré-requisitos

- Workspace Databricks com **Unity Catalog** habilitado
- Cluster com **DBR 14.x ou superior** (inclui MLflow, XGBoost e Databricks SDK pré-instalados)
- Permissões de `CREATE TABLE` no schema destino e de `CREATE MODEL` no catálogo

---

## Como importar para o Databricks via Git Folder

### 1. Suba o projeto para um repositório Git

Se ainda não há um repositório remoto, crie um no GitHub (ou GitLab / Azure DevOps) e faça o push da pasta:

```bash
cd "caminho/para/Classificação_GDG"

git init
git add .
git commit -m "feat: adiciona projeto de classificação de whisky"

# Substitua pela URL do seu repositório
git remote add origin https://github.com/<usuario>/<repositorio>.git
git push -u origin main
```

### 2. Conecte o repositório ao Databricks

1. No workspace Databricks, acesse **Workspace → seu usuário → Clique com botão direito → Add → Git folder** (ou navegue até **Repos** no menu lateral)
2. Clique em **Add Repo**
3. Cole a URL do repositório (ex: `https://github.com/<usuario>/<repositorio>.git`)
4. Clique em **Create Repo**

> Para repositórios privados, configure um **Personal Access Token** em **Settings → Git integration** antes deste passo.

### 3. Execute os notebooks em ordem

Dentro do Git Folder criado, abra e execute os notebooks na sequência:

```
01 → 02 → 03 → 04
```

Cada notebook tem uma célula de **parâmetros no topo** — ajuste `catalog_name` e `schema_name` conforme o seu ambiente antes de executar.

---

## Configuração dos parâmetros

Todos os notebooks expõem as mesmas variáveis no início:

```python
catalog_name     = "fernando_catalog"       # Substitua pelo seu catálogo
schema_name      = "whisky_classification"  # Será criado automaticamente na primeira escrita
```

O notebook 03 também expõe:

```python
endpoint_name = "whisky-flavor-endpoint"   # Nome do endpoint criado no Serving
f1_threshold  = 0.90                       # Limiar mínimo de F1 para publicar o endpoint
```

---

## Fluxo de dados e dependências

```
[01] Geração
  │
  ├─► UC: whisky_training    (2 000 linhas)
  └─► UC: whisky_validation  (200 linhas)
            │
[02] Treinamento              │
  │   ├─ LogisticRegression   │
  │   ├─ RandomForest         │
  │   └─ XGBoost              │
  │         ↓ (melhor F1)     │
  └─► UC: whisky_flavor_classifier@champion
                    │         │
              [03] Validação ─┘
                    │
                    ├─ F1 > 90% → Endpoint: whisky-flavor-endpoint
                    └─ F1 ≤ 90% → Revisar notebook 02
                              │
                        [04] Consumo
                              └─ Chamada REST ao endpoint
```

---

## Tecnologias utilizadas

- **Apache Spark / Delta Lake** — armazenamento e leitura de tabelas no Unity Catalog
- **scikit-learn** — Logistic Regression, Random Forest, Pipeline
- **XGBoost** — classificador avançado com gradient boosting
- **MLflow** — rastreamento de experimentos, registro e versionamento de modelos
- **Databricks SDK** — provisionamento e consulta do endpoint de serving
- **Unity Catalog** — governança centralizada de dados e modelos
