# Documento de Requisitos de Negócios (BRD) - LabPrice

## 1. Visão Geral do Projeto
O **LabPrice** é um sistema interno de precificação e gestão de catálogo focado em impressão 3D. O objetivo central é automatizar o cálculo de custos de produção (considerando material, energia, desgaste de máquina e pós-processamento) e garantir a aplicação correta de margens de lucro e taxas de marketplace, transformando orçamentos validados em produtos catalogados.

## 2. Tecnologias e Arquitetura
Para garantir a escalabilidade, manutenibilidade e facilidade de testes, o projeto adotará as seguintes diretrizes técnicas:
* **Linguagem:** JavaScript (Node.js).
* **Framework:** Express.js.
* **Padrão Arquitetural:** Separação de responsabilidades em camadas utilizando **Models** (Dados/Regras em Memória), **Services** (Regras de Negócio e Cálculos) e **Controllers** (Gestão das Requisições e Respostas HTTP).
* **Documentação de API:** Implementação do **Swagger** para mapeamento interativo e visual de todos os endpoints, parâmetros e retornos.

## 3. Atores do Sistema
* **Administrador (Usuário):** Único ator previsto para esta versão. Tem acesso total ao sistema para realizar cálculos, gerenciar o catálogo de produtos e administrar (consultar) outros usuários permitidos.

## 4. Requisitos Funcionais (RF)

* **RF01 - Cadastro de Usuários:** O sistema deve permitir o cadastro de novos usuários informando username, email e senha.
* **RF02 - Autenticação:** O sistema deve permitir o login de usuários via email e senha.
* **RF03 - Consulta de Usuários:** O sistema deve listar os usuários cadastrados, exigindo nível de permissão adequado.
* **RF04 - Motor de Precificação:** O sistema deve calcular o custo total de um projeto de impressão 3D com base nos parâmetros de entrada (material, energia, taxas, pós-processamento, etc.).
* **RF05 - Conversão de Orçamento em Produto:** O sistema deve permitir salvar um orçamento recém-calculado na base de dados, atribuindo-lhe um nome de identificação.
* **RF06 - Gestão de Produtos (CRUD):** O sistema deve permitir listar, visualizar detalhes, atualizar parâmetros e excluir produtos do catálogo.
* **RF07 - Detalhamento de Custos:** Ao visualizar um produto, o sistema deve exibir a quebra detalhada dos custos (material, energia, consumíveis, risco, produção e lucro), além do preço final de venda.

## 5. Requisitos Não Funcionais (RNF)

* **RNF01 - Stack e Framework:** O backend deve ser desenvolvido exclusivamente em JavaScript utilizando a framework Express.
* **RNF02 - Estrutura de Código:** A aplicação deve obrigatoriamente seguir a arquitetura dividida em `Controllers`, `Services` e `Models`.
* **RNF03 - Documentação Viva:** A API deve ser integralmente documentada via Swagger, acessível em uma rota específica (ex: `/api-docs`), detalhando schemas de requisição e resposta.
* **RNF04 - Persistência de Dados:** O banco de dados deve ser implementado em memória local (estruturas de dados da própria linguagem/framework).
* **RNF05 - Segurança de Sessão:** O sistema de login deve utilizar tokens JWT (JSON Web Token) para gerenciar a autenticação e autorização das requisições.
* **RNF06 - Formato de Comunicação:** A API deve receber e retornar dados exclusivamente no formato JSON.

## 6. Regras de Negócio (RN)

* **RN01 - Restrições de Credenciais:** * O `username` não pode conter caracteres especiais.
  * O `email` deve passar por validação de formato.
  * A `senha` deve ter no mínimo 6 caracteres e o sistema deve rejeitar caracteres invisíveis.
* **RN02 - Permissão de Acesso:** A rota de consulta de usuários só pode ser acessada por usuários autenticados e com permissão específica.
* **RN03 - Gatilho de Criação de Produto:** Um novo produto **não pode** ser criado diretamente no estoque; ele só pode ser gerado a partir do cálculo de um orçamento prévio.
* **RN04 - Variáveis Opcionais:** As taxas de *Depreciação da Máquina* e *Taxa de Falha* são desativadas por padrão, devendo ser explicitamente ativadas pelo usuário no momento do cálculo.
* **RN05 - Cálculo de Preço Final:** Se houver uma taxa de envio em porcentagem (taxa de plataforma/marketplace), ela deve ser calculada sobre o preço de venda final, e não sobre o custo de produção, garantindo a margem de lucro líquido intacta.

## 7. Fórmulas de Cálculo Base
Para fins de rastreabilidade técnica, as seguintes lógicas matemáticas devem ser aplicadas no motor de precificação (RF04), localizadas na camada de *Service*:

1. **Custo de Material:** `(Gramas / 1000) * Custo_Kg`
2. **Custo de Energia:** `(Potência_W / 1000) * Tempo_Horas * Tarifa_Kwh`
3. **Depreciação (Opcional):** `(Valor_Máquina / Vida_Útil_Horas) * Tempo_Horas`
4. **Preço Base:** `Soma(Material, Energia, Depreciação)`
5. **Taxa de Risco (Opcional):** `Preço_Base * (%Falha / 100)`
6. **Pós-processamento:** `Tempo_Trabalho_Horas * Taxa_Hora`
7. **Custo de Produção (Total):** `Preço_Base + Taxa_Risco + Pós-processamento + Custos_Adicionais + Embalagem`
8. **Lucro:** `Custo_Produção * (%Markup / 100)`
9. **Preço Final de Venda:** `(Custo_Produção + Lucro) / (1 - (%Taxa_Envio / 100))`