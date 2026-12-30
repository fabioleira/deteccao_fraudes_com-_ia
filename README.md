# Detecção de fraude em cartão de crédito

Projeto de estudo em que treino modelos para encontrar fraudes em transações reais de cartão de crédito.

## O problema

Na base, 99,8% das transações são normais e só 0,17% são fraude. Um modelo que diz "não é fraude" para tudo acerta quase sempre, mas não encontra nenhuma fraude. Por isso não usei a acurácia. Olhei para:

- **Recall:** das fraudes que existiam, quantas o modelo achou.
- **Precisão:** das que ele marcou como fraude, quantas eram mesmo.
- **F1:** equilíbrio entre as duas.

## Preparação dos dados

- Tirei as linhas repetidas.
- Usei o log do valor da transação (`np.log1p`).
- Separei treino e teste com `stratify`, para manter a proporção de fraudes.
- Padronizei os dados com o `StandardScaler`, dentro do `Pipeline`.

## Comparação dos modelos

Resultados da classe de fraude no teste, com limiar 0,5:

| Modelo | Recall | Precisão | F1 |
| --- | --- | --- | --- |
| Regressão Logística | 0.87 | 0.06 | 0.10 |
| Random Forest | 0.71 | 0.97 | 0.82 |
| XGBoost | 0.69 | 0.75 | 0.72 |

## Limiar de decisão

Ajustei o Random Forest com o `GridSearchCV` e baixei o limiar de 0,5 para 0,3, para o modelo achar mais fraudes:

| Limiar | Recall | Precisão | F1 |
| --- | --- | --- | --- |
| 0,5 | 0.71 | 0.88 | 0.78 |
| 0,3 | 0.77 | 0.86 | 0.81 |

Com 0,3, o modelo achou 73 das 95 fraudes do teste e deu 12 alarmes falsos.

## O que o SHAP mostrou

As variáveis que mais pesaram foram V1 e V28. Como elas foram transformadas por PCA, não dá para saber o que significam na vida real.

## O que mudei em relação à Expert

- Tirei as linhas repetidas antes de separar treino e teste.
- Coloquei o Random Forest no `Pipeline`, com ajuste de limiar.
- Comparei undersampling e oversampling na regressão logística. O recall foi 0.87 com undersampling e 0.87 com oversampling, e a precisão foi 0.07 e 0.06.

## Como rodar

Abra o `deteccao_fraude_cartao.ipynb` no Google Colab e clique em *Executar tudo*. A base é carregada direto do link, então não precisa baixar nada.
