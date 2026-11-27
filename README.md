# Trabalho-DRAP
Trabalho DRAP (Sistema de Vendas - Periféricos de TI) 

# 🖥️ ByteStore — Periféricos e Setup

Loja acadêmica de tecnologia especializada em periféricos e acessórios para computadores e setups gamers, desenvolvida em Python com Streamlit e SQLite.

O projeto tem como objetivo simular o funcionamento de uma loja de tecnologia, oferecendo recursos de gerenciamento de clientes, produtos, estoque e vendas por meio de uma interface interativa.

## 👥 Integrantes

- Arthur Alves
- Ana Karen
- Adriel Antonio
- Rickelme Lima

## 🚀 Funcionalidades

- **Autenticação:** sistema de login com diferentes níveis de acesso.
- **Controle de usuários:** perfis de Administrador, Gerente, Supervisor e Vendedor.
- **Painel administrativo:** visualização de informações e indicadores da loja.
- **Gerenciamento de clientes:** cadastro, edição e exclusão de clientes.
- **Gerenciamento de produtos:** cadastro, edição e exclusão de produtos.
- **Controle de estoque:** acompanhamento das quantidades disponíveis.
- **Loja de periféricos:** vitrine com busca por nome e filtros por categoria.
- **Carrinho de compras:** seleção de produtos e gerenciamento dos itens.
- **Finalização de vendas:** checkout com identificação do cliente.
- **Histórico de vendas:** consulta e cancelamento de pedidos.
- **Controle de permissões:** funcionalidades disponíveis conforme o perfil do usuário.
- **Personalização visual:** interface com opções de tema claro e escuro.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem principal do projeto |
| Streamlit | Desenvolvimento da interface web |
| SQLite | Banco de dados local |
| Pandas | Manipulação e organização de dados |
| Streamlit AgGrid | Exibição e interação com tabelas |
| Extra Streamlit Components | Componentes adicionais e gerenciamento de cookies |

## 📋 Requisitos

- Windows 10 ou superior.
- Python 3.10 ou superior.
- Conexão com a internet na primeira instalação das dependências.

## ⚙️ Instalação e execução

### Opção 1 — Inicialização automática no Windows

Para abrir o sistema com duplo clique:

1. Baixe ou clone este repositório.
2. Extraia os arquivos, caso tenha baixado o ZIP.
3. Abra a pasta do projeto.
4. Execute o arquivo `ABRIR_BYTESTORE.bat`.
5. Aguarde a instalação das dependências e a abertura do navegador.

Para mais detalhes sobre a preparação e apresentação do sistema, consulte o arquivo [INSTRUCOES_APRESENTACAO.md](INSTRUCOES_APRESENTACAO.md).

### Opção 2 — Inicialização pelo terminal

1. Abra um terminal na pasta do projeto.
2. Instale as dependências:

   ```powershell
   python -m pip install --user -r requirements.txt
   ```

3. Inicie o aplicativo:

   ```powershell
   python -m streamlit run app.py
   ```

O navegador disponibilizará a ByteStore em um endereço local:

`http://localhost:8501`

Na primeira execução, o sistema cria automaticamente o banco de dados `sistema_vendas.db` e prepara as contas demonstrativas. O catálogo começa vazio para que sejam cadastrados produtos.

## 🔐 Contas para apresentação

O sistema possui quatro perfis de acesso para demonstração:

| Perfil | Usuário | Senha |
|---|---|---|
| Administrador | `admin` | `AdminRAD24!` |
| Gerente | `gerente_demo` | `GerenteRAD24!` |
| Supervisor | `supervisor_demo` | `SuperRAD24!` |
| Vendedor | `vendedor_demo` | `VendaRAD24!` |

As sessões permanecem ativas por até 24 horas.

O perfil Administrador possui acesso às áreas de Funcionários e Banco de Dados. Gerentes e Supervisores também possuem permissão para cancelar vendas.

**Importante:** as credenciais são destinadas exclusivamente à demonstração acadêmica e não devem ser utilizadas em ambientes de produção.

## 🛒 O nicho da loja

A ByteStore é especializada na comercialização de periféricos e acessórios para computadores e setups gamers.

Entre os produtos comercializados estão:

- Teclados;
- Mouses;
- Headsets;
- Monitores;
- Outros acessórios para computadores.

A vitrine permite pesquisar produtos pelo nome e filtrar por categoria. O processo de compra inclui carrinho, seleção de cliente, finalização do pedido e atualização automática do estoque.

## 🎯 Roteiro rápido de apresentação

1. Entre como Administrador e apresente o painel inicial.
2. Acesse **Loja de Periféricos** e demonstre a busca e os filtros por categoria.
3. Cadastre um cliente na seção **Clientes**.
4. Acesse **Produtos & Estoque** e cadastre alguns produtos para demonstração.
5. Adicione um produto ao carrinho, selecione o cliente e finalize a compra.
6. Apresente a atualização do estoque e o registro do pedido no histórico.
7. Se houver tempo, entre com outros perfis para demonstrar as diferenças de permissões.

## 📁 Estrutura do projeto

```text
ByteStore/
│
├── app.py
├── requirements.txt
├── README.md
├── INSTRUCOES_APRESENTACAO.md
└── ABRIR_BYTESTORE.bat
```

## 🗄️ Banco de dados

O projeto utiliza SQLite para armazenar localmente as informações do sistema.

O arquivo `sistema_vendas.db` é criado automaticamente na primeira execução e armazena dados como clientes, produtos, funcionários e vendas.

Para compartilhar o código-fonte, recomenda-se não incluir o banco de dados preenchido, evitando a exposição de informações cadastradas durante apresentações e testes.

## 📌 Observações

A ByteStore é um projeto acadêmico desenvolvido com finalidade educacional, simulando operações de uma loja de periféricos e acessórios para computadores.

O sistema não realiza pagamentos reais.
