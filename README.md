# PrimeiroProjetoJava

Meu primeiro projeto com **Java 21 e Spring Boot**: uma API de estudo para cadastrar alunos e consultar seus dados.

Os registros ficam em memória. Os índices começam em zero e os dados são perdidos ao reiniciar a aplicação. Os endpoints retornam texto.

## Como executar

Com o JDK 21 instalado, rode na raiz do projeto:

~~~bash
./mvnw spring-boot:run
~~~

No Windows, use o arquivo `mvnw.cmd` com o argumento `spring-boot:run`. A aplicação usa a porta padrão: `http://localhost:8080`.

## Endpoints

| Método | Rota | O que faz |
| --- | --- | --- |
| POST | `/aluno` | Cadastra um aluno a partir de JSON. |
| GET | `/aluno/{i}` | Consulta o nome pelo índice na lista. |
| GET | `/curso/{i}` | Consulta o curso pelo índice na lista. |

Exemplo para `POST /aluno`, com `Content-Type: application/json`:

~~~json
{
  "nome": "Ana",
  "idade": 20,
  "curso": "Engenharia de Software"
}
~~~

Após o primeiro cadastro, consulte `GET /aluno/0` ou `GET /curso/0`.
