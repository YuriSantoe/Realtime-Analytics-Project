Projeto de BI em Tempo Real desenvolvido como trabalho acadêmico. O objetivo é demonstrar uma arquitetura de dados Serverless e de baixa latência, utilizando o Firebase como fonte de dados de streaming e o Power BI para visualização e tomada de decisão imediata.

O projeto inclui a integração de um algoritmo de Machine Learning para enriquecer os dados e fornecer análises preditivas/prescritivas no dashboard.

💡 Arquitetura e Fluxo de Dados
A arquitetura utiliza uma abordagem orientada a eventos para garantir que a análise e o dashboard sejam atualizados em milissegundos.

Ingestão: Dados são injetados no Firebase Realtime Database / Firestore.

Processamento: Um Cloud Function é executado automaticamente, aplicando o Algoritmo de Machine Learning para calcular umidade do solo e emitir alertas.

Armazenamento/Entrega: O resultado da análise é salvo de volta no Firebase.

<img width="1200" height="654" alt="image" src="https://github.com/user-attachments/assets/4108fc1a-f549-47d2-8e5d-7da9c607996f" />


Visualização: O Power BI se conecta diretamente ao Firebase, utilizando sua capacidade de streaming para renderizar métricas, KPIs e insights do algoritmo em tempo real.
