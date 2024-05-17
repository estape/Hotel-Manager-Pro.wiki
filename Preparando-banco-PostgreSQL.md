## Parametrizando configuração
Este projeto, atualmente, está trabalhando com banco de dados **local**. Com isso, para possibilitar que o programa interaja com seu banco de dados local, faz-se necessário configurar o banco local com os parâmetros encontrados na classe `DBConfig.java`, o qual encontra-se na pasta config

**Endereço do DBConfig:** src\main\java\com\econegigobhoood\HotelManagerPro\config\DBConfig.java

### Parametros de conexão
```
URL = "jdbc:postgresql://localhost:5432/db_hotel_mgmt_sys";
USER = "postgres";
PASSWORD = "admin";
```

### Subindo um banco de dados no pgAdmin
**Verifique a porta**
- Em `SERVERS > PostgreSQL 16`, clique botão direito e vá em `PROPERTIES` e em seguida `CONNECTION`
- Verifique se o Host name/address está `localhost` e a Port está `5432`
- Verifique se o Username está `postgres`
- A senha, particularmente não sei onde confere mas tem de ser `admin`
- Caso algum valor esteja divergente, recomenda-se alterá-los **CASO VOCÊ NÃO ESTEJA UTILIZANDO ESTE SERVIDOR PARA OUTRA COISA**

**Suba o banco de dados**
- Em `SERVERS > PostgreSQL 16`, clique botão direito e `CREATE > DATABASE`
- Coloque database como `db_hotel_mgmt_sys`

Seguindo este passos, você subirá um banco de dados conforme os parametros do programa

### Não consigo/posso alterar os dados do meu pgAdmin
- Se isso for o caso, altere os valores da URL, USER e PASSWORD em DBConfig, mas, **IMPORTANTISSIMO**, faça isso APENAS PARA TESTE.
- Abaixo, colocamos entre <> os campos para serem alterados para teste e o que eles correspondem:
```
URL = "jdbc:postgresql://<HOST_NAME_ADDRESS>:<PORT>/<NOME_DATABASE>";
USER = "<NOME_USUARIO>";
PASSWORD = "<SENHA_USUARIO>";
```
- **MUITO CUIDADO: Não suba alteração no GitHub nestes valores sem consultar o grupo,** pois tirará a conexão de alguém que esteja usando essa configuração.