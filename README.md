# Validação de CPF - Azure Function (.NET 8)

Implementando uma **Azure Function** para validar CPFs via HTTP POST, usando **.NET 8** e o modelo *consumption plan* do Azure.

---

## Funcionalidade

* Recebe um CPF via JSON (`POST`) no corpo da requisição.
* Valida o dígito verificador do CPF.
* Retorna respostas HTTP:

  * `400 Bad Request` se o CPF não for enviado.
  * `200` com mensagem `CPF inválido` se o CPF for inválido.
  * `200` com mensagem `CPF válido` se o CPF for válido.
* Publicação no Azure com autenticação via *function key*.

---

## Pré-requisitos

* [.NET SDK 8](https://dotnet.microsoft.com/en-us/download)
* [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
* [Azure Functions Core Tools](https://learn.microsoft.com/en-us/azure/azure-functions/functions-run-local)
* [VS Code](https://code.visualstudio.com/) com extensão *Azure Functions* (opcional)

---

## Configuração do projeto

1. Criar diretório do projeto:

   ```bash
   git clone https://github.com/Havenox/dio-az204-validacaocpf.git
   cd dio-az204-validacaocpf
   ```
2. Inicializar Azure Function .NET:

   ```bash
   func init --worker-runtime dotnet
   ```
3. Criar HTTP Trigger:

   ```bash
   func new --template "HttpTrigger" --name ValidaCPF
   ```

---

## Executando localmente

1. Iniciar a Function localmente:

   ```bash
   func start
   ```
2. Testar com Postman ou curl:

   ```json
   POST http://localhost:7071/api/ValidaCPF
   Content-Type: application/json

   {
     "CPF": "12345678909"
   }
   ```

---

## Publicação no Azure

1. Criar ou usar uma **Function App** no portal Azure.
2. Ajustar runtime (`dotnet-isolated`) se necessário.
3. Publicar via CLI ou VS Code:

   ```bash
   func azure functionapp publish <NOME_DA_FUNCTIONAPP>
   ```
4. Testar endpoint público com a *function key*:

   ```
   https://<NOME_DA_FUNCTIONAPP>.azurewebsites.net/api/ValidaCPF?code=<FUNCTION_KEY>
   ```

---

## Melhorias futuras

* Unit tests para `ValidaCPF`.
* Rate limiting ou autenticação mais robusta.
* Documentação OpenAPI / Swagger.
* Tratamento de CPFs com caracteres inválidos.

---

## Autor

Eduardo Nascimento – Projeto desenvolvido junto com o Professor Henrique Eduardo Souza no Bootcamp "Microsoft Certification Challenge #4 - AZ-204" da DIO.
