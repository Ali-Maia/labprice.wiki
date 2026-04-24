# Documento de Visão do Produto - LabPrice

## 1. Declaração de Posição (Elevator Pitch)
Para administradores e makers de impressão 3D que precisam garantir a rentabilidade exata de cada peça produzida. O **LabPrice** é uma API de precificação inteligente e gestão de catálogo que automatiza o cálculo de custos diretos e indiretos de fabricação. 
Diferente do uso de planilhas manuais e descentralizadas, o nosso produto unifica as regras de negócio em um motor de cálculo seguro, garantindo a proteção da margem de lucro real contra taxas de plataformas e perdas invisíveis (como depreciação e falhas).

## 2. O Problema
No mercado de impressão 3D (Maker), a precificação é frequentemente feita baseada apenas no custo do filamento ("peso da peça") ou por estimativas de mercado ("achismo"). Isso gera problemas graves:
* **Custos Ocultos Ignorados:** Tempo de máquina, energia elétrica, desgaste do equipamento (depreciação) e custo de falhas raramente são contabilizados.
* **Margens Ilusórias:** Taxas de marketplaces (Mercado Livre, Shopee, Elo7) cobradas sobre o valor total muitas vezes "engolem" o lucro líquido do maker.
* **Falta de Padronização:** Preços dados "de cabeça" ou em planilhas não versionadas geram inconsistência no catálogo.

## 3. Público-Alvo (Atores)
* **Primário:** Administrador do Macuxi Lab (uso interno).
* **Secundário (Visão de Futuro):** Outros empreendedores do nicho Maker e de impressão 3D que buscam profissionalizar a gestão financeira de seus laboratórios.

## 4. Proposta de Valor e Diferenciais
O LabPrice não é apenas uma calculadora, é um sistema de governança de catálogo.
* **Motor de Cálculo Preciso:** Fórmulas matemáticas estritas que convertem gramas, watts e tempo em custo real (R$).
* **Blindagem de Lucro:** Lógica de negócio que garante que as taxas de envio/plataforma sejam embutidas no preço final *sem* corroer o lucro desejado (Markup).
* **Rastreabilidade:** Transformação de um Orçamento em um Produto salvo, mantendo o histórico de como aquele preço foi montado.
* **Arquitetura Escalável:** Construído em Node.js/Express com documentação viva via Swagger, preparado para fácil integração futura com interfaces web ou mobile.

## 5. Métricas de Sucesso (KPIs)
Para validar se o produto atingiu seu objetivo, acompanharemos:
* **Tempo de Cotação:** Redução do tempo gasto para calcular o preço de um novo projeto complexo para menos de 1 minuto.
* **Acurácia Financeira:** 100% de precisão matemática na proteção da margem de lucro projetada vs. o preço final de venda.
* **Adoção de Catálogo:** Transição completa de catálogos em anotações/planilhas para a base centralizada do LabPrice.

## 6. Visão de Futuro (Roadmap Macro)
Para guiar a evolução do produto em iterações:
* **Fase 1 (MVP Atual):** API RESTful desenvolvida em Node.js/Express, banco de dados em memória, motor de cálculo completo e documentação Swagger. Foco em estabilidade e cobertura de testes.
* **Fase 2 (Persistência e Interface):** Integração com um banco de dados real (ex: PostgreSQL ou MongoDB) e criação de um Front-end intuitivo para o administrador interagir visualmente com a ferramenta.
* **Fase 3 (SaaS Maker - Expansão):** Evolução da arquitetura para *Multi-tenant*, permitindo que o LabPrice se torne um produto comercializado para que outros makers criem suas próprias contas e gerenciem seus laboratórios.