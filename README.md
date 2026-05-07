# AdoPet API 🐾

Projeto desenvolvido em Spring Boot focado na gestão de adoções de animais, com ênfase em **Clean Code** e **Tratamento Global de Exceções**.

## 🚀 O Diferencial: Tratamento de Erros

O foco principal desta implementação foi garantir que a API seja resiliente e forneça respostas claras ao cliente. Em vez de retornar erros genéricos, a aplicação utiliza uma arquitetura centralizada para capturar falhas de negócio e de validação.

### Tecnologias Utilizadas no Tratamento:
* **@RestControllerAdvice**: Utilizado para interceptar exceções em todos os controladores da aplicação.
* **@ExceptionHandler**: Métodos específicos para capturar exceções personalizadas (como `AdocaoException`) e exceções genéricas.
* **ResponseEntity**: Utilizado para manipular manualmente o Status Code e o corpo das respostas HTTP.
* **DTO de Erro**: Implementação da classe `ResponseError` para padronizar o que o cliente recebe (mensagem, status e timestamp).

---

## 🛠️ Como funciona na prática

### 1. Exceção Personalizada
Criamos a `AdocaoException` para isolar erros de regras de negócio:
```java
public class AdocaoException extends RuntimeException {
    public AdocaoException(String mensagem) {
        super(mensagem);
    }
}
```

## 2. Manipulador Global (Handler)

O `GlobalExceptionHandler` garante que qualquer erro lançado nos Services ou Controllers seja formatado antes de chegar ao usuário:

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(AdocaoException.class)
    public ResponseEntity<ResponseError> adocaoException(AdocaoException ex) {
        ResponseError response = new ResponseError(
                ex.getMessage(),
                HttpStatus.BAD_REQUEST,
                LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(response);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ResponseError> tratarException(Exception ex) {
        ResponseError response = new ResponseError(
                ex.getMessage(),
                HttpStatus.BAD_REQUEST,
                LocalDateTime.now()
        );
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(response);
    }
}
```
---

# 🛡️ Exemplo de Resposta de Erro

Caso ocorra um erro de regra de negócio ou uma exceção inesperada, a API responderá com este padrão JSON:

```json
{
  "message": "Pet já possui uma solicitação de adoção em andamento",
  "status": "BAD_REQUEST",
  "timestamp": "2024-05-07T16:26:00"
}
```

