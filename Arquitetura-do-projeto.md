# Backend (Python): Flask
### Principais Funções:
* Sensores: Coleta e processamento de dados (via endpoints).
* Controle de Irrigação: Lógica para ativação/desativação de sistemas de irrigação.
* Notificações e Alertas: Envio de notificações para os usuários com base em eventos.
* Relatórios: Geração de relatórios e exportação em formatos como CSV e PDF.
* Autenticação: Implementação de JWT (JSON Web Token) para autenticação e autorização.
# Frontend (JavaScript): React.js.
# Integrações e Persistência
* Banco de Dados: PostgreSQL
* Dados armazenados:
  * Informações dos usuários.
  * Dados históricos dos sensores.
  * Logs de irrigação e consumo de água.
### Banco de Dados para Monitoramento em Tempo Real: Redis
### Persistência de Arquivos: AWS S3
### Comunicação - Backend e Sensores
* Protocolo: MQTT (via paho-mqtt para Python)
### Hospedagem :
* Docker para containers.
* AWS EC2 ou Azure App Service para escalabilidade.
### Banco de Dados:
* RDS (AWS) ou Cloud SQL (Google).

### Arquitetura do projeto:
![Pi 2](https://github.com/user-attachments/assets/a8b94cd6-f46c-4779-936c-83727d0ca8fb)


### Diagrama do Banco de Dados:
![Diagrama - BD (2)](https://github.com/user-attachments/assets/afd30abe-33e6-4f41-95f1-f0e82c4bd255)


