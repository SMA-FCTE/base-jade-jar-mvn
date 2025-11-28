# Base jade jar mvn
Esse repositório é modelo base com apenas o [MAVEN](https://maven.apache.org/) + JADE

Para mais informações consulte: [Documentação do projeto](https://sma-fcte.github.io/base-jade-jar-mvn/)

#### Requisitos 
 Para aplicação é necessário `JAVA >= 11`

 **Opcional** Para documentos é necessário `docker compose` ou [python](https://www.python.org/)

#### Rodando a aplicação
  Todos commandos aplicação se encontram no arquivo `makefile`;

  ```bash
  make build-and-run
  ``` 

#### Rodando a documentação
   ```bash
  docker-compose up
  ``` 