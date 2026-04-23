# Documento de Regras de Negócio - LabPrice

## 1. Domínio de Autenticação e Gestão de Usuários

### RN01 - Validação de Cadastro de Usuário
* **Descrição:** O sistema deve garantir a integridade e segurança dos dados fornecidos no momento do cadastro do administrador.
* **Critérios de Aceite:**
    * **Username:** O campo `username` deve aceitar apenas caracteres alfanuméricos. Se houver espaços ou caracteres especiais (ex: `@`, `#`, `!`), a API deve retornar erro `400 Bad Request`.
    * **Email:** O campo `email` deve respeitar o formato padrão (usuario@dominio.com). E-mails inválidos devem ser rejeitados.
    * **Senha:** A senha deve conter no mínimo 6 caracteres.
    * **Caracteres Invisíveis:** O backend deve sanitizar o *input* e rejeitar senhas que contenham caracteres *zero-width* ou espaços vazios nas extremidades (*trim*).

### RN02 - Controle de Acesso e Autorização de Rotas Protegidas
* **Descrição:** Rotas sensíveis do sistema (consultas administrativas e gestão de catálogo) devem ser protegidas e estritamente restritas a usuários autenticados.
* **Critérios de Aceite:**
    * O sistema deve exigir um token JWT válido no cabeçalho da requisição (`Authorization: Bearer <token>`) para acessar as rotas de Gestão de Produtos (`POST`, `PUT`, `DELETE /products`) e de Consulta de Usuários (`GET /users`).
    * Se a requisição para uma rota protegida não possuir token, ou se o token estiver expirado/inválido, a API deve abortar a operação imediatamente e retornar `401 Unauthorized`.
    * Rotas de cálculo temporário (ex: `POST /quote/calculate`) podem ser abertas ou protegidas, a critério da implementação, mas a persistência de dados exige autorização.

## 2. Domínio de Precificação e Cálculos

### RN03 - Ativação de Variáveis de Custo Opcionais
* **Descrição:** Os cálculos de *Taxa de Depreciação de Máquina* e *Taxa de Falha* impactam o preço final, mas não são aplicáveis a todos os cenários.
* **Critérios de Aceite:**
    * Por padrão, os valores de depreciação e falha no payload de orçamento devem ser interpretados como `0` ou `desativados`.
    * Se o usuário fornecer explicitamente os valores (ex: `valor_impressora` e `vida_util_horas` para depreciação, ou `porcentagem_falha`), o motor deve calcular essas taxas e somá-las ao custo base.
    * Se a opção for ativada, mas os valores numéricos obrigatórios para o cálculo não forem enviados, a API deve retornar um erro de validação `400 Bad Request`.

### RN04 - Composição do Preço Final e Taxas de Marketplace
* **Descrição:** A taxa de envio/plataforma (em porcentagem) não incide sobre o custo de produção, mas sim sobre o valor final cobrado do cliente, para proteger a margem de lucro projetada.
* **Critérios de Aceite:**
    * O cálculo de lucro desejado (Markup) deve ser aplicado **apenas** sobre o Custo Total de Produção.
    * A taxa percentual de envio/plataforma deve utilizar a fórmula de *margem real*: `(Custo_Produção + Lucro) / (1 - (%Taxa / 100))`.
    * O sistema deve garantir que o valor final gerado, subtraindo a taxa da plataforma, resulte exatamente na soma do custo de produção com o lucro líquido desejado.

## 3. Domínio de Gestão de Produtos

### RN05 - Ciclo de Vida e Segurança na Criação do Produto
* **Descrição:** O estoque/catálogo deve refletir apenas itens que passaram pela validação do motor de cálculo e que foram cadastrados por um usuário legítimo do sistema.
* **Critérios de Aceite:**
    * **Validação de Sessão:** Um produto só pode ser cadastrado (`POST /products`) se a requisição contiver um token JWT válido de um usuário logado (conforme RN02).
    * **Validação de Origem:** Um produto não pode ser inserido na base de dados apenas com informações genéricas (nome e preço manual).
    * O *payload* de requisição para criar um produto deve conter todo o detalhamento do cálculo processado anteriormente, juntamente com o campo `nome_produto`.
    * Produtos derivados de um cálculo devem armazenar não apenas o preço final, mas o histórico/detalhamento dos custos na data da criação.

### RN06 - Atualização de Parâmetros do Produto
* **Descrição:** Alterações em variáveis de custo (como o aumento do preço do Kg do filamento) devem recalcular automaticamente o produto.
* **Critérios de Aceite:**
    * Ao realizar uma requisição autenticada `PUT /products/:id` alterando qualquer variável de entrada (ex: `custo_kg_filamento`), o sistema deve acionar o motor de precificação e recalcular todo o detalhamento de custo, lucro e preço final.
    * A resposta da atualização deve devolver o objeto do produto com os valores financeiros atualizados.