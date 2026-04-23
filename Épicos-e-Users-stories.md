# Backlog do Produto - LabPrice

## Épico 1: Gestão de Acesso e Segurança
**Descrição:** Garante que apenas pessoas autorizadas possam acessar o sistema, criar orçamentos e gerenciar o catálogo, protegendo as rotas da API e a integridade dos dados.

### US01: Cadastro de Administrador
**Como** um usuário do sistema,
**Quero** me cadastrar informando um username, email e senha,
**Para que** eu possa ter acesso à plataforma LabPrice.
* **Critérios de Aceite (CA):**
    * O `username` deve ser validado para aceitar apenas alfanuméricos. Retornar erro `400` em caso de caracteres especiais [RN01].
    * O `email` deve passar por validação de formato padrão [RN01].
    * A `senha` deve ter no mínimo 6 caracteres e o backend deve sanitizar e rejeitar espaços em branco ou caracteres invisíveis (*zero-width*) [RN01].

### US02: Login e Geração de Token
**Como** um administrador cadastrado,
**Quero** fazer login utilizando meu email e senha,
**Para que** o sistema me forneça um token de acesso seguro.
* **Critérios de Aceite (CA):**
    * Credenciais válidas devem retornar um token JWT com tempo de expiração definido [RF02, RNF05].
    * Credenciais inválidas devem retornar erro `401 Unauthorized`.

### US03: Consulta Segura de Usuários
**Como** um administrador autenticado,
**Quero** listar os usuários cadastrados no sistema,
**Para que** eu possa auditar quem tem acesso à API.
* **Critérios de Aceite (CA):**
    * A requisição deve obrigatoriamente conter um JWT válido no cabeçalho [RN02].
    * Ausência ou invalidade do token deve abortar a requisição e retornar `401 Unauthorized` [RN02].

---

## Épico 2: Motor de Precificação de Impressão 3D
**Descrição:** O coração do sistema. Contempla toda a lógica matemática para transformar variáveis técnicas (tempo, peso, watts) em custos financeiros reais.

### US04: Cálculo de Orçamento Base
**Como** um administrador,
**Quero** enviar os parâmetros técnicos de uma impressão (peso do filamento, tempo, energia, pós-processamento),
**Para que** o sistema calcule o custo total de produção e o lucro bruto.
* **Critérios de Aceite (CA):**
    * O sistema deve processar as fórmulas matemáticas básicas: material, energia, pós-processamento e lucro desejado [RF04].
    * O endpoint deve devolver o objeto do orçamento sem salvá-lo no banco de dados.

### US05: Aplicação de Taxas Opcionais e de Marketplace
**Como** um administrador,
**Quero** incluir taxas opcionais de depreciação, risco de falha e taxa de plataforma de venda,
**Para que** meu preço final blinde minha margem de lucro contra imprevistos e custos de intermediários.
* **Critérios de Aceite (CA):**
    * Se não forem enviadas, as taxas de depreciação e falha devem ser processadas como `0` [RN04].
    * Se as variáveis opcionais forem ativadas, mas estiverem sem valor numérico, a API deve retornar `400 Bad Request` [RN03].
    * A taxa percentual de plataforma deve incidir sobre o preço de venda, utilizando a fórmula de margem real para garantir o lucro líquido [RN05].

---

## Épico 3: Gestão de Catálogo de Produtos
**Descrição:** Permite a persistência e manipulação dos orçamentos gerados, transformando-os em produtos identificáveis dentro de um banco de dados em memória.

### US06: Conversão de Orçamento em Produto
**Como** um administrador logado,
**Quero** atribuir um nome a um orçamento recém-calculado e salvá-lo,
**Para que** ele se torne um produto oficial no meu catálogo de estoque.
* **Critérios de Aceite (CA):**
    * A rota deve exigir token JWT válido [RN05].
    * O payload deve conter o detalhamento pré-calculado e o campo `nome_produto` [RN05].
    * É proibido criar um produto diretamente sem que ele tenha passado pela estrutura de cálculo [RN03].
    * O produto salvo deve reter o histórico/detalhamento completo dos custos da data da criação [RN05].

### US07: Consulta e Detalhamento de Catálogo
**Como** um administrador logado,
**Quero** listar meus produtos e acessar os detalhes de um item específico,
**Para que** eu possa visualizar rapidamente o preço de venda e a quebra de custos daquela peça.
* **Critérios de Aceite (CA):**
    * A rota de listagem (`GET /products`) deve retornar o resumo dos itens [RF06].
    * A rota de detalhamento (`GET /products/:id`) deve retornar o JSON estruturado com os custos de material, energia, consumíveis, risco, produção, lucro e pós-processamento [RF07].

### US08: Atualização de Parâmetros de Custo
**Como** um administrador logado,
**Quero** atualizar variáveis de um produto existente (ex: alterar o custo do Kg do filamento),
**Para que** o sistema recalcule automaticamente o preço final sem que eu precise criar um novo produto do zero.
* **Critérios de Aceite (CA):**
    * A rota (`PUT /products/:id`) deve exigir token JWT válido [RN06].
    * Qualquer alteração nas variáveis de entrada deve acionar a camada de *Service* para recalcular todo o objeto [RN06].
    * A resposta deve devolver o objeto do produto atualizado financeiramente [RN06].

### US09: Exclusão de Produto
**Como** um administrador logado,
**Quero** excluir um produto pelo seu ID,
**Para que** eu possa remover do catálogo itens que não faço mais.
* **Critérios de Aceite (CA):**
    * A rota (`DELETE /products/:id`) deve exigir token JWT válido [RF06, RN02].
    * O produto deve ser removido do banco de dados em memória local.