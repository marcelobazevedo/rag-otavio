# Projeto RAG Otavio

## Inicialização do Container Docker

Este projeto utiliza um banco de dados PostgreSQL com extensão pgvector, inicializado via Docker Compose.

### Passos para iniciar o container:

1. Certifique-se de ter o Docker e o Docker Compose instalados.
2. Execute o comando abaixo na raiz do projeto:

```
docker compose up -d
```

Isso irá iniciar o serviço `postgres` definido no arquivo `docker-compose.yaml`.

  - Usuário: seu_usuario
  - Senha: sua_senha
  - Banco: seu_banco

## Modelos de LLM e Embedding Utilizados

### LLM (Large Language Model)
- **Ollama**: Para uso local, o projeto pode ser integrado com modelos LLM via Ollama, como `llama2`, `mistral`, `phi`, etc.

### Embedding
- **nomic-embed-text**: Modelo local via Ollama, gera embeddings de 768 dimensões.
- **gemini-embedding-001**: Modelo da Google Gemini, gera embeddings de 1536 dimensões (usado apenas se configurado para API externa).

> Para uso local, recomenda-se o modelo `nomic-embed-text` via Ollama.

### Instalação e Download dos Modelos Ollama

1. Baixe e instale o Ollama em sua máquina: https://ollama.com/download
2. Baixe apenas os modelos utilizados neste projeto:
  ```
  ollama pull nomic-embed-text
  ollama pull llama3.1:8b
  ```
3. Certifique-se de que o Ollama está rodando localmente para utilizar os modelos nos notebooks.

## Dependências

Instale as dependências Python necessárias:

```
pip install langchain-community langchain-ollama pgvector psycopg2-binary datasets
```

## Observações
- O projeto está configurado para rodar localmente, sem dependências do Google Colab.
- Para usar embeddings com Ollama, certifique-se de que o Ollama está instalado e o modelo `nomic-embed-text` está disponível.

---