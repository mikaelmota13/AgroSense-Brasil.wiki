# Diagrama de Classe

### [Diagrams.io](https://drive.google.com/file/d/1aEFGZnk2C86lUkAvmquKAz8SrUwsOozH/view?usp=sharing)

![AgriSense-Brasil drawio](https://github.com/user-attachments/assets/f25964f3-3d60-4b71-9644-2dd72cbb29dd)



### Relação: Usuario ↔ Administrador
* Tipo: Herança
* Descrição:
* A classe Administrador é uma especialização da classe Usuario.
* Administrador herda os atributos e métodos de Usuario, mas possui responsabilidades adicionais, como a gestão de usuários.
### Relação: Sensor ↔ SistemaIrrigacao
* Tipo: Associação
* Descrição:
* A classe SistemaIrrigacao utiliza dados da classe Sensor para decidir quando iniciar ou parar a irrigação (no modo automático).
* Cada instância de SistemaIrrigacao pode estar associada a múltiplos sensores (ex.: umidade do solo, temperatura).
### Relação: SistemaIrrigacao ↔ RecursosHidricos
* Tipo: Associação
* Descrição:
* A classe SistemaIrrigacao depende da classe RecursosHidricos para verificar a disponibilidade de água antes de iniciar a irrigação.
* RecursosHidricos controla o estado da bomba submersa, que pode ser acionada por eventos no SistemaIrrigacao.
### Relação: Relatorio ↔ ( Sensor, SistemaIrrigacao, RecursosHidricos )
* Tipo: Dependência
* Descrição:
* A classe Relatorio coleta dados de Sensor, SistemaIrrigacao e RecursosHidricos para gerar relatórios detalhados.
* Cada relatório pode incluir informações históricas de sensores, padrões de irrigação e consumo de recursos hídricos.
### Relação: Notificacao ↔ ( Sensor, RecursosHidricos )
* Tipo: Associação
* Descrição:
* A classe Notificacao é usada para criar alertas com base em condições monitoradas por Sensor (ex.: umidade baixa) ou RecursosHidricos (ex.: nível crítico de reservatório).
* Cada notificação é gerada em resposta a eventos ocorridos nas classes mencionadas.
### Relação: Usuario ↔ ( SistemaIrrigacao, RecursosHidricos, Sensor )
* Tipo: Associação
* Descrição:
* A classe Usuario interage diretamente com essas classes por meio da interface gráfica para monitorar dados, configurar parâmetros e executar comandos manuais.
* Exemplos:
  * Iniciar irrigação manual no SistemaIrrigacao.
  * Visualizar dados em tempo real de Sensor.
  * Consultar níveis de água em RecursosHidricos.
### Relação: Sensor ↔ RecursosHidricos
* Tipo: Associação
* Descrição:
* Sensores específicos (ex.: sensores de nível de reservatório) monitoram os dados que alimentam a classe RecursosHidricos.
* Esses dados são usados para acionar alertas ou ajustar a operação da bomba.