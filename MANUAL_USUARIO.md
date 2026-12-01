# Manual rápido do usuário — SCM

Guia resumido para acessar e usar as principais áreas do Sistema de Controle para MEIs.

## 1. Acesso

1. Na raiz do projeto, inicie a aplicação com `docker compose up --build`.
2. Abra `http://localhost:4200/cadastro` e crie seu usuário.
3. Entre em `http://localhost:4200/login`.
4. Se ainda não houver clientes, abra **Clientes** e cadastre um primeiro cliente/MEI. A massa de demonstração pode ser carregada pelo seed do projeto.

![Tela de login](front/scm/docs/manual/01-login.png)

## 2. Visão geral

Na tela **Visão geral**, selecione o cliente/MEI. Consulte valores recebidos e pendentes, a próxima guia DAS e os gráficos de faturamento e obrigações. Os atalhos levam aos cadastros e lançamentos.

![Tela inicial](front/scm/docs/manual/02-inicio.png)

![Visão geral: faturamento acumulado e obrigações DAS](front/scm/docs/manual/02-inicio1.png)

![Visão geral: guias DAS, próxima obrigação e limite anual](front/scm/docs/manual/02-inicio2.png)

## 3. Clientes

Em **Clientes**, clique em **Novo cliente** e preencha o nome e os dados disponíveis. Use busca e filtros para localizar por nome, e-mail, CPF, situação, cidade ou UF. Nas ações da linha, edite, consulte o histórico ou ative/desative o cadastro. **Exportar CSV** baixa os resultados escolhidos.

![Lista de clientes](front/scm/docs/manual/03-clientes.png)

![Histórico detalhado do cliente selecionado](front/scm/docs/manual/03-clientes1.png)

## 4. Serviços

Em **Serviços**, consulte o catálogo e filtre por nome/descrição, situação ou faixa de preço. Use **Exportar CSV** para baixar os resultados. A tela atual é de consulta e exportação.

![Lista de serviços](front/scm/docs/manual/04-servicos.png)

## 5. Fornecedores

Em **Fornecedores**, use **Novo fornecedor** para cadastrar. Busque ou filtre por situação, cidade e UF; as ações da linha permitem editar ou ativar/desativar. A lista também pode ser exportada para CSV.

![Lista de fornecedores](front/scm/docs/manual/05-fornecedores.png)

## 6. Lançamentos

Em **Lançamentos**, selecione primeiro o cliente/MEI. Clique em **Novo lançamento** e informe descrição, valor, competência, situação do recebimento e emissão de nota fiscal. Use os filtros para localizar registros e as ações para editar ou excluir.

![Lista de lançamentos](front/scm/docs/manual/06-lancamentos.png)

## 7. Obrigações fiscais — DAS

Em **Obrigações fiscais**, selecione o cliente/MEI para consultar o calendário e as guias. **Adicionar obrigação** registra competência, vencimento, valor e situação. Ao salvar como paga, a API registra a data do pagamento. É possível mudar o mês, filtrar por competência, editar ou excluir guias.

![Calendário de obrigações](front/scm/docs/manual/07-obrigacoes.png)

![Lista de guias DAS cadastradas](front/scm/docs/manual/08-obrigacoes.png)

## 8. Conta e usuários

No menu do perfil, abra **Minha conta** para atualizar seus dados ou escolha **Sair** para encerrar a sessão. A recuperação de senha fica em **Esqueci minha senha** na tela de login. O cadastro de acesso começa pelo link **Criar uma conta**.

A gestão de usuários fica disponível em `http://localhost:4200/usuarios` (essa rota ainda não aparece no menu lateral), para listar, cadastrar, editar e desativar contas.
