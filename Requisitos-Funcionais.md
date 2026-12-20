# Requisitos Funcionais — Adega Bom Sabor

Catálogo dos 55 requisitos funcionais do sistema de gestão da adega.
> **Legenda de perfis:** `Todos` (Administrador e Operador) | `Admin` (somente Administrador) | `Autorizado` (perfil com permissão específica).

---

## 1. Usuários e Acesso

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF01 | Login | Permitir que o usuário informe e-mail e senha para acessar sua conta. | Todos | Alta | - |
| RF02 | Logout | Permitir que o usuário encerre sua sessão por meio da opção “Sair”. | Todos | Alta | - |
| RF03 | Cadastro de Usuário | Permitir cadastrar novos usuários informando nome, e-mail, senha e perfil de acesso. | Admin | Alta | - |
| RF04 | Perfis de Usuário | Permitir associar aos usuários um dos perfis: Administrador ou Operador. | Admin | Alta | - |
| RF05 | Controle de Permissões | Restringir cadastro de usuários, alteração de preços, edição de produtos e ajustes manuais de estoque a Administradores. | Admin | Alta | - |

## 2. Produtos

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF06 | Cadastro de Produto | Cadastrar produto informando nome, categoria, preço de venda, custo de aquisição, quantidade em estoque e quantidade mínima. | Admin | Alta | - |
| RF07 | Consulta de Produtos | Exibir lista de produtos cadastrados contendo nome, categoria, preço de venda, custo de aquisição, estoque atual e estoque mínimo. | Todos | Alta | - |
| RF08 | Pesquisa de Produtos | Permitir informar o nome de um produto e exibir os itens correspondentes ao termo pesquisado. | Todos | Alta | - |
| RF09 | Edição de Produto | Permitir alterar os dados de um produto cadastrado. | Admin | Média | - |
| RF10 | Inativação de Produto | Permitir inativar um produto impedindo seu uso em novas vendas, mantendo seu registro histórico. | Admin | Média | - |

## 3. Vendas

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF11 | Início de Venda | Permitir iniciar uma nova venda por meio da opção “Nova Venda”. | Todos | Alta | - |
| RF12 | Adição de Produtos à Venda | Permitir selecionar produtos cadastrados e informar a quantidade de cada item na venda. | Todos | Alta | - |
| RF13 | Verificação de Estoque na Venda | Verificar disponibilidade antes de incluir o item e impedir inclusão quando a quantidade solicitada for maior que a disponível. | Todos | Alta | - |
| RF14 | Cálculo do Subtotal | Calcular o subtotal de cada produto multiplicando preço de venda pela quantidade informada. | Todos | Alta | - |
| RF15 | Cálculo do Total da Venda | Calcular o valor total somando os subtotais dos produtos e subtraindo o desconto informado. | Todos | Alta | - |
| RF16 | Forma de Pagamento | Permitir selecionar dinheiro, PIX ou cartão. | Todos | Alta | - |
| RF17 | Finalização da Venda | Registrar a venda somente após confirmação explícita do usuário. | Todos | Alta | - |
| RF18 | Cancelamento da Venda | Permitir selecionar uma venda registrada e confirmar seu cancelamento. | Autorizado | Média | - |
| RF19 | Reversão do Estoque no Cancelamento | Devolver ao estoque as quantidades dos produtos de uma venda cancelada. | Autorizado | Alta | - |
| RF20 | Histórico de Vendas | Exibir lista das vendas registradas com data, produtos, quantidades, valor total e forma de pagamento. | Todos | Média | - |

## 4. Estoque

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF21 | Entrada de Estoque | Permitir registrar entrada de produtos informando produto e quantidade. | Todos | Alta | - |
| RF22 | Atualização do Estoque por Entrada | Aumentar automaticamente a quantidade em estoque após registrar uma entrada. | Todos | Alta | - |
| RF23 | Saída de Estoque por Venda | Reduzir automaticamente a quantidade em estoque após finalização de uma venda. | Todos | Alta | - |
| RF24 | Registro de Perda | Permitir registrar perda informando produto, quantidade e motivo. | Todos | Média | - |
| RF25 | Atualização do Estoque por Perda | Reduzir automaticamente a quantidade em estoque após registrar uma perda. | Todos | Média | - |
| RF26 | Ajuste Manual de Estoque | Permitir alterar manualmente a quantidade de um produto em estoque informando o motivo. | Admin | Média | - |
| RF27 | Verificação de Estoque Mínimo | Comparar a quantidade atual de cada produto com sua quantidade mínima cadastrada. | Todos | Alta | - |
| RF28 | Alerta de Estoque Baixo | Exibir alerta na tela quando a quantidade atual for menor que a quantidade mínima cadastrada. | Todos | Alta | - |
| RF29 | Consulta de Movimentações de Estoque | Exibir lista de movimentações com produto, tipo, quantidade, data e usuário responsável. | Todos | Média | - |

## 5. Fornecedores e Compras

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF30 | Cadastro de Fornecedor | Permitir cadastrar fornecedor informando nome e contato. | Todos | Média | - |
| RF31 | Consulta de Fornecedores | Exibir lista dos fornecedores cadastrados contendo nome e contato. | Todos | Média | - |
| RF32 | Edição de Fornecedor | Permitir alterar os dados de um fornecedor cadastrado. | Todos | Baixa | - |
| RF33 | Registro de Compra | Permitir registrar compra informando fornecedor, data, produto, quantidade e custo de aquisição. | Todos | Alta | - |
| RF34 | Atualização do Estoque por Compra | Aumentar automaticamente o estoque dos produtos incluídos em uma compra registrada. | Todos | Alta | - |
| RF35 | Consulta de Compras | Exibir lista das compras registradas com fornecedor, data, produtos, quantidades e valores. | Todos | Média | - |

## 6. Financeiro

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF36 | Registro de Entrada Financeira | Registrar automaticamente o valor de cada venda finalizada como entrada financeira. | Todos | Alta | - |
| RF37 | Registro de Despesa | Permitir registrar despesa informando descrição, valor e data. | Todos | Alta | - |
| RF38 | Consulta Financeira | Exibir entradas e despesas registradas entre uma data inicial e final. | Todos | Alta | - |
| RF39 | Cálculo do Faturamento | Calcular o faturamento somando os valores das vendas finalizadas no período informado. | Todos | Alta | - |
| RF40 | Cálculo do Lucro Bruto | Calcular o lucro bruto subtraindo o custo dos produtos vendidos do faturamento do período. | Todos | Alta | - |

## 7. Dashboard

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF41 | Exibição do Dashboard | Exibir na tela inicial faturamento, quantidade de vendas, total de despesas, lucro bruto e itens abaixo do estoque mínimo. | Todos | Alta | - |
| RF42 | Filtro do Dashboard por Período | Permitir informar data inicial e final para atualizar os indicadores do dashboard. | Todos | Média | - |

## 8. Relatórios

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF43 | Relatório de Vendas | Exibir lista das vendas realizadas dentro do período informado. | Todos | Média | - |
| RF44 | Relatório de Estoque | Exibir lista dos produtos cadastrados com suas respectivas quantidades em estoque. | Todos | Média | - |
| RF45 | Relatório de Despesas | Exibir lista das despesas registradas dentro do período informado. | Todos | Média | - |

## 9. Pesquisa por Voz

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF46 | Ativação da Pesquisa por Voz | Iniciar captura de áudio quando o usuário pressionar o botão de pesquisa por voz. | Todos | Baixa | - |
| RF47 | Conversão de Voz em Texto | Converter o áudio capturado em texto usando reconhecimento de voz do navegador/dispositivo. | Todos | Baixa | - |
| RF48 | Pesquisa por Voz | Utilizar o texto convertido como termo de pesquisa para localizar produtos pelo nome. | Todos | Baixa | - |
| RF49 | Exibição dos Resultados da Pesquisa por Voz | Exibir produtos cujo nome contenha o termo identificado na pesquisa por voz. | Todos | Baixa | - |

## 10. Interface e Usabilidade

| ID | Título | Descrição | Perfil | Prioridade | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF50 | Responsividade | Adaptar a interface para smartphones, tablets e computadores. | Todos | Alta | - |
| RF51 | Navegação Principal | Disponibilizar menu com acesso a produtos, vendas, estoque, compras, fornecedores, financeiro, dashboard e relatórios. | Todos | Alta | - |
| RF52 | Acesso à Nova Venda | Disponibilizar opção de acesso à tela de nova venda na tela inicial. | Todos | Alta | - |
| RF53 | Feedback de Operações | Exibir mensagem de sucesso após a conclusão de uma operação. | Todos | Média | - |
| RF54 | Mensagens de Erro | Exibir mensagem informando o motivo quando uma operação não puder ser concluída. | Todos | Média | - |
| RF55 | Confirmação de Operações Sensíveis | Solicitar confirmação antes de cancelar venda, inativar produto ou realizar ajuste manual de estoque. | Todos | Alta | - |
