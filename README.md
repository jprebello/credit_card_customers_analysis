# Análise Clientes Cartão de Crédito

## Base de dados
- **Descrição:** Credit Card Customers
- **Fonte:** Kaggle
- **Ferramentas:** Claude AI

## Objetivo do Projeto
Entender por que os clientes de cartão de crédito de um banco cancelam ou deixam de usar o cartão.

## Variáveis
1. CLIENTNUM

    Tipo: Numérico inteiro (int64)

    Descrição: Identificador único do cliente.

2. Attrition_Flag

    Tipo: Categórico/texto (object)

    Descrição: Classificação do cliente como ativo ou evadido.

3. Customer_Age

    Tipo: Numérico inteiro (int64)

    Descrição: Idade do cliente (anos).

4. Gender

    Tipo: Categórico/texto (object)

    Descrição: Gênero (M/F).

5. Dependent_count

    Tipo: Numérico inteiro (int64)

    Descrição: Número de dependentes.

6. Education_Level

    Tipo: Categórico/texto (object)

    Descrição: Nível de escolaridade.

7. Marital_Status

    Tipo: Categórico/texto (object)

    Descrição: Estado civil.

8. Income_Category

    Tipo: Categórico/texto (object)

    Descrição: Faixa de renda anual.

9. Card_Category

    Tipo: Categórico/texto (object)

    Descrição: Tipo do cartão: Blue, Silver, Gold, Platinum.

10. Months_on_book

    Tipo: Numérico inteiro (int64)

    Descrição: Tempo de relacionamento com o banco (meses).

11. Total_Relationship_Count

    Tipo: Numérico inteiro (int64)

    Descrição: Número total de produtos que o cliente tem com o banco.

12. Months_Inactive_12_mon

    Tipo: Numérico inteiro (int64)

    Descrição: Meses inativo nos últimos 12 meses.

13. Contacts_Count_12_mon

    Tipo: Numérico inteiro (int64)

    Descrição: Nº de contatos do cliente com o banco nos últimos 12 meses.

14. Credit_Limit

    Tipo: Numérico decimal (float64)

    Descrição: Limite de crédito do cartão.

15. Total_Revolving_Bal

    Tipo: Numérico inteiro (int64)

    Descrição: Saldo rotativo (dívida que carrega de um mês para o outro).

16. Total_Amt_Chng_Q4_Q1

    Tipo: Numérico decimal (float64)

    Descrição: Variação no valor transacionado entre Q4 e Q1.

17. Total_Trans_Amt

    Tipo: Numérico inteiro (int64)

    Descrição: Valor total transacionado nos últimos 12 meses.

18. Total_Trans_Ct

    Tipo: Numérico inteiro (int64)

    Descrição: Número total de transações nos últimos 12 meses.

19. Total_Ct_Chng_Q4_Q1

    Tipo: Numérico decimal (float64)

    Descrição: Variação na quantidade de transações entre Q4 e Q1.

20. Avg_Utilization_Ratio

    Tipo: Numérico decimal (float64)

    Descrição: Taxa média de utilização do cartão (saldo/limite).

## Limpeza
- Removidas as colunas Avg_Open_To_Buy (derivada) e as duas Naive_Bayes_Classifier (inúteis para análise).

- CLIENTNUM convertido de numérico inteiro (int64) para texto (string).

## Análise exploratória e principais insights

### Estatísticas descritivas
- Aproximadamente 84% dos clientes da base são ativos e 16% evadidos.

- Cerca de 25% dos clientes têm utilização ≤0,02, ou seja, praticamente não usam o crédito rotativo (pagam tudo ou usam muito pouco o cartão).

- A média de contatos dos clientes com o banco é 2,5 contatos/ano, variando de 0 a 6.

### Correlações importantes
- Correlação de -0,37 entre número de transações e churn, indicando que menos transações podem levar a mais churn.

- Queda na frequência de uso entre o 1° e 4° trimestre também apresentou correlação de -0,29 com aumento no churn.

- Saldo rotativo baixo tem uma correlação de -0,26 com aumento do churn.

- Mais contatos com o banco tem correlação de +0,2 com aumento do churn.

- Baixa utilização tem correlação de -0,1 com aumento do churn.

- Idade, escolaridade, renda e gênero têm correlação quase nula com churn (0,01 – 0,02).

As variáveis com maior poder de diferenciar quem evade são: Número total de transações, Variação no valor transacionado entre Q4 e Q1, Saldo rotativo, Número de contatos do cliente com o banco e Número total de produtos que o cliente tem com o banco.

Todas essas são variáveis de comportamento/engajamento e não demográficas.

Evadidos transacionam 34,6% menos vezes, gastam 33,5% menos, e têm 46,5% menos saldo rotativo que clientes ativos.

### Padrões encontrados
- Taxa de churn sobe com o nº de contatos no ano: 1,8% (0 contatos) → 7,2% (1) → 12,5% (2) → 20,1% (3) → 22,6% (4) → 33,5% (5) → 100% (6).

- Quanto mais produtos o cliente tem com o banco, menor o churn: de 25–28% (1–2 produtos) para 10–12% (5–6 produtos).

### Relações inesperadas
- Cartão Platinum tem a maior taxa de churn (25%) entre todas as categorias.

- Todos os clientes que atingiram 6 contatos com o banco evadiram (54 clientes).

### Insight de maior destaque

- Clientes com poucos produtos (≤2), muitos contatos com o banco (≥3) e poucas transações (<50) têm 95% de taxa de churn (273 clientes).

- Clientes com muitos produtos (≥5) e poucos contatos com o banco (≤2) têm um churn de apenas 7% (1877 clientes).

### Hipóteses dos comportamentos

- O alto número de contatos pode refletir problemas não resolvidos que antecedem o cancelamento, mas a base não registra o motivo do contato, então isso é inferência, não evidência direta.

- Ter poucos produtos reduz o "custo de troca" do cliente (menos serviços atrelados ao banco), facilitando a saída.

- A queda de atividade Q4 vs Q1 pode indicar uma fase de decisão silenciosa antes do cancelamento formal.

### Possíveis soluções
- Implementar um alerta de risco replicando a regra que isolou 94,9% de churn (≤2 produtos + ≥3 contatos + <50 transações) para ação proativa de retenção.

- Priorizar ofertas para contas com 1–2 produtos, já que portfólio maior é o sinal mais consistente de retenção.

- Investigar o motivo dos contatos de clientes que já atingiram 4+ contatos no ano, antes que cheguem à faixa de 5–6 contatos (onde o churn salta de 22% para 33–100%).

- Adicionar ao processo de coleta de dados um campo de "motivo do contato" — isso transformaria as correlações atuais em relações causais testáveis.

- Dar atenção qualitativa ao segmento Platinum apesar do volume baixo, dado o valor por cliente e a taxa de churn elevada observada.

### Dashboard

![Dashboard com as principais informações](figures/dashboard.png)
