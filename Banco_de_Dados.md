No guia-me utilizamos uma base de dados relacional [PostgreSQL](https://www.postgresql.org/), atualmente hospedada no serviço de bancos *serverless* [Neon](https://neon.tech/) e modelada a partir do seguinte diagrama:

![diagram-export-17-12-2023-09_49_51](https://github.com/DSM-FATEC/fatec_dsm_pi_sexto_semestre/assets/51335343/a5669bb3-3ec5-493f-9589-01b8473498f9)

Além do PostgreSQL também utilizamos uma base de dados [NoSQL](https://aws.amazon.com/pt/nosql/) orientada a documentos para a perpetuação dos eventos enviados pelos artefatos, para isso escolhemos o [Google Cloud Firestore](https://cloud.google.com/firestore?hl=pt-BR), sua escolha foi feita pelo mesmo ser altamente escalável, ter um *free tier* considerável e por ter uma integração profunda e em tempo real com o SDK [Firebase](https://firebase.google.com/?hl=pt-br), atualmente utilizamos o seguinte schema para esses dados:

![Captura de Tela 2023-12-17 às 10 16 08](https://github.com/DSM-FATEC/fatec_dsm_pi_sexto_semestre/assets/51335343/42f7c96a-e97f-4e97-8dde-75d4e6e19f2f)
