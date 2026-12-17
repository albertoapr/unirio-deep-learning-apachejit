# Predição Just-In-Time de Defeitos de Software com Aprendizagem Profunda

Projeto final da disciplina de **Aprendizagem Profunda** da Universidade Federal do Estado do Rio de Janeiro (UNIRIO), utilizando o dataset **ApacheJIT**.

| Informação | Descrição |
| --- | --- |
| Disciplina | TIN0255 / 09P9M80 / 09P9D82 – Aprendizagem Profunda |
| Professor | Pedro Moura |
| Período | 2026.2 |
| Dataset | ApacheJIT |
| Tecnologias | Python, Keras e CodeCarbon |

## 1. Motivação

A identificação antecipada de alterações de código com potencial de introduzir defeitos pode ajudar equipes de desenvolvimento a priorizar revisões de código, testes e atividades de garantia de qualidade.

Este trabalho investiga a aplicação de redes neurais à predição de defeitos de software em nível de commit, abordagem conhecida como **Just-In-Time Defect Prediction (JIT-DP)**. Para isso, será utilizado o dataset ApacheJIT, com informações sobre alterações de código em projetos de software.

## 2. Objetivo e definição da tarefa

O objetivo é realizar experimentos de aprendizagem profunda em Python, utilizando a API do Keras, para avaliar a capacidade de diferentes arquiteturas neurais de identificar commits potencialmente relacionados à introdução de defeitos.

A tarefa é de **classificação binária**: estimar, a partir das informações disponíveis sobre um commit, se ele pertence à classe de alterações que introduzem defeitos ou à classe de alterações que não introduzem defeitos, conforme os rótulos do dataset.

Além do desempenho preditivo, o trabalho investigará a eficiência computacional e o impacto ambiental dos modelos, considerando os princípios de **Inteligência Artificial Verde (Green AI)**.

## 3. Etapas do trabalho

1. **Análise exploratória do dataset:** caracterizar os dados, a distribuição das classes, as variáveis disponíveis, valores ausentes e possíveis correlações.
2. **Pré-processamento e representação de entrada:** preparar os dados para as redes neurais, justificando as representações adotadas e evitando vazamento de informações entre treino e avaliação.
3. **Modelagem:** implementar e comparar arquiteturas de redes neurais adequadas à tarefa, documentando camadas, funções de ativação, regularização e demais configurações.
4. **Experimentação:** variar hiperparâmetros e documentar as estratégias de treinamento e validação.
5. **Avaliação preditiva:** comparar os modelos utilizando métricas apropriadas à classificação binária, como precisão, recall, F1-score, acurácia e ROC-AUC, considerando eventual desbalanceamento de classes.
6. **Avaliação ambiental:** registrar o consumo energético e as emissões de carbono de cada experimento com o CodeCarbon.
7. **Análise dos resultados:** discutir o efeito das arquiteturas e dos hiperparâmetros no desempenho e no impacto ambiental, identificando limitações e potenciais trade-offs.

As arquiteturas, representações de entrada, métricas definitivas e estratégias de validação serão selecionadas e justificadas ao longo do trabalho.

## 4. Experimentos e Green AI

Cada experimento deverá registrar:

- Arquitetura utilizada e valores dos hiperparâmetros.
- Estratégia de treinamento e avaliação e divisão dos dados.
- Métricas de desempenho no conjunto de validação.
- Consumo energético e emissões de carbono (CO₂ equivalente), conforme capturados pelo [CodeCarbon](https://codecarbon.io/).
- Quando disponíveis, potência (W), energia consumida (kWh) e tempo de execução, com as respectivas unidades explicitadas.

Os resultados serão apresentados em uma tabela comparativa no relatório, permitindo analisar conjuntamente o desempenho preditivo e a eficiência energética dos modelos.

## 5. Entregáveis

- Código-fonte e registros dos experimentos de aprendizagem profunda.
- Relatório acadêmico seguindo o modelo fornecido pelo professor.
- Apresentação oral de 15 a 20 minutos.
- Entrega do trabalho no Moodle e apresentações previstas para 15 e 17 de dezembro de 2026, conforme o enunciado.

### Estrutura do relatório

1. Motivação.
2. Definição da tarefa.
3. Análise exploratória do dataset.
4. Representações de entrada adotadas.
5. Redes neurais utilizadas.
6. Experimentos.
7. Análise dos experimentos.
8. Conclusão.
9. Referências bibliográficas.

### Critérios de avaliação

- Aplicação dos conceitos de aprendizagem profunda ensinados na disciplina.
- Experimentos realizados.
- Análise dos experimentos.
- Qualidade do relatório produzido.

## 6. Estado do projeto

Este repositório documentará o desenvolvimento do trabalho, os procedimentos experimentais e os resultados obtidos. As etapas descritas representam o planejamento do projeto, não resultados já alcançados.
