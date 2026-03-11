# Criando um Blog com Container Apps

Projeto do bootcamp Microsoft Application Platform (DIO), com foco em conteinerizacao e deploy de uma aplicacao web estatica no Azure.

## Sobre o projeto

Este projeto implementa um blog simples em HTML + JavaScript, com:
- Criacao de posts
- Listagem de posts
- Pagina de detalhe
- Comentarios por post

Os dados sao salvos no `localStorage` do navegador.

## Tecnologias utilizadas

- HTML5
- JavaScript
- Bootstrap 5
- Docker (nginx:alpine)
- Microsoft Azure CLI
- Azure Container Registry (ACR)
- Azure Container Apps

## Estrutura do projeto

```bash
Blog/
  dockerfile
  scripts.ps1
  html/
    index.html
    create-post.html
    post-detail.html
```

## Como executar localmente com Docker

```bash
docker build -t blog-david-app:latest .
docker run -d -p 80:80 blog-david-app:latest
```

Se a porta `80` estiver ocupada, use:

```bash
docker run -d -p 8080:80 blog-david-app:latest
```

Acesse em:
- `http://localhost` (porta 80)
- `http://localhost:8080` (se usar fallback)

## Processo de deploy no Azure

Resumo do fluxo utilizado:

1. Login no Azure e selecao da assinatura

```bash
az login
az account set --subscription <SUBSCRIPTION_ID>
```

2. Criar Resource Group

```bash
az group create --name <RESOURCE_GROUP> --location <REGION>
```

3. Criar Azure Container Registry

```bash
az acr create --resource-group <RESOURCE_GROUP> --name <ACR_NAME_UNICO> --sku Basic
```

4. Login no ACR

```bash
az acr login --name <ACR_NAME_UNICO>
```

5. Tag e push da imagem

```bash
docker tag blog-david-app:latest <ACR_NAME_UNICO>.azurecr.io/blog-david-app:latest
docker push <ACR_NAME_UNICO>.azurecr.io/blog-david-app:latest
```

6. Criar ambiente e app no Container Apps

```bash
az containerapp env create --name <CONTAINERAPP_ENV> --resource-group <RESOURCE_GROUP> --location <REGION>

az containerapp create --name <APP_NAME> \
  --resource-group <RESOURCE_GROUP> \
  --image <ACR_NAME_UNICO>.azurecr.io/blog-david-app:latest \
  --environment <CONTAINERAPP_ENV> \
  --target-port 80 \
  --ingress external \
  --registry-server <ACR_NAME_UNICO>.azurecr.io \
  --registry-identity system
```

Observacao:
- Evite expor `registry-password`, IDs sensiveis e outros segredos no README ou no repositorio.
- Prefira identidade gerenciada (`--registry-identity system`) ou variaveis de ambiente/segredos do Azure.

## Insights e aprendizados

- Docker facilita padronizar a execucao local e em nuvem.
- Azure Container Registry simplifica o versionamento e distribuicao da imagem.
- Azure Container Apps permite publicar sem gerenciar maquina virtual.
- Credenciais sensiveis nao devem ficar expostas em script/repositorio.

## Prints do projeto

Tela inicial do blog com a listagem dos posts criados.
![Home do blog](imagens/image-1.png)

Página de detalhe do post com o formulário para adicionar comentários.
![Detalhe do post com formulario](imagens/image-2.png)

Exemplo de comentário salvo e exibido corretamente na página do post.
![Comentario exibido](imagens/image-3.png)

Visão dos recursos provisionados no Azure para a publicação da aplicação.
![Recursos criados no Azure](imagens/image-4.png)
