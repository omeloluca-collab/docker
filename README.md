# Projeto Spring Boot com Docker

Este projeto atende ao exercício:
- criar uma API REST simples com Spring Boot
- expor um endpoint GET que retorna um dado estático
- criar um Dockerfile
- gerar a imagem Docker e executar o container

## Endpoint

GET `http://localhost:8080/api/hello`

Resposta esperada:

```json
{
  "mensagem": "Olá! API Spring Boot funcionando com Docker.",
  "status": "ok"
}
```

## Como rodar localmente com Maven

```bash
mvn spring-boot:run
```

## Como testar no navegador ou Postman

Acesse:

```bash
http://localhost:8080/api/hello
```

## Como gerar o JAR

```bash
mvn clean package
```

## Como criar a imagem Docker

```bash
docker build -t dockerapi .
```

## Como executar o container

```bash
docker run -d -p 8080:8080 --name dockerapi-container dockerapi
```

## Como ver os logs

```bash
docker logs dockerapi-container
```

## Como parar o container

```bash
docker stop dockerapi-container
```

## Como remover o container

```bash
docker rm dockerapi-container
```

## Como subir para o GitHub

```bash
git init
git add .
git commit -m "Projeto Spring Boot com Docker"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
git push -u origin main
```

## Estrutura do projeto

- `pom.xml`
- `Dockerfile`
- `src/main/java/com/exemplo/dockerapi/DockerapiApplication.java`
- `src/main/java/com/exemplo/dockerapi/controller/HelloController.java`
- `src/main/resources/application.properties`
