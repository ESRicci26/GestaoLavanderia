# GestaoLavanderia

Sistema web para gestão de lavanderia: cadastro de clientes, serviços e insumos, atendimento com
pagamento simulado, fila de lavagem com etapas, recibo imprimível e **rastreio do pedido por QR Code**.

- Manual do usuário (regras de negócio e passo a passo das telas): [`manual.md`](manual.md)

## Tecnologias

| Item | Versão / uso |
|------|--------------|
| Java | 21 |
| Maven | 3.9 ou superior |
| Spring Boot | 3.4 (Web, Thymeleaf, JDBC, Security, Validation) |
| Acesso a dados | `JdbcTemplate` (sem JPA) |
| Banco de dados | PostgreSQL 13 ou superior |
| Frontend | Thymeleaf + Layout Dialect, Bootstrap 5 (responsivo), Font Awesome, Chart.js, QRious |
| Lombok | **não utilizado** |

## Arquitetura

O projeto segue a Arquitetura Limpa / Hexagonal. As dependências apontam sempre para o centro:

```
apresentacao  ->  aplicacao  ->  dominio
infraestrutura -> aplicacao (implementa as portas de saída)
```

```
br.com.javaricci
├── dominio                 Entidades, exceções e códigos das tabelas de domínio
├── aplicacao
│   ├── porta.entrada       Casos de uso (interfaces chamadas pelos controladores)
│   ├── porta.saida         Contratos de persistência, segurança e auditoria
│   ├── servico             Regras de negócio (implementam as portas de entrada)
│   ├── pagamento           Estratégias de pagamento simulado
│   ├── evento              Eventos de auditoria
│   └── dto                 Modelos de leitura e transporte
├── infraestrutura
│   ├── persistencia        Repositórios JDBC (JdbcTemplate)
│   ├── seguranca           Spring Security (BCrypt, papéis, login/logout)
│   ├── evento              Adaptador de auditoria
│   └── configuracao        Propriedades da lavanderia
└── apresentacao
    ├── controlador         Controladores MVC
    ├── formulario          Formulários com validação
    └── tratamento          Tratamento global de erros e atributos comuns
```

### Padrões de projeto aplicados

| Padrão | Onde |
|--------|------|
| Repository / Ports & Adapters | `porta.saida` + `infraestrutura.persistencia` |
| Strategy | `EstrategiaPagamento` (PIX, débito, crédito, dinheiro, carteira digital) |
| Template Method | `EstrategiaPagamentoBase` e `RepositorioJdbcBase` |
| Factory | `FabricaEstrategiaPagamento` |
| Observer | `EventoAtividade` + `OuvinteAtividade` (auditoria) |
| Builder | `ConstrutorRecibo` |
| State (orientado a dados) | `FluxoLavanderia` + tabela `status_lavanderia` |
| Facade | `ServicoPainel` |
| Adapter | `UsuarioAutenticado`, `CodificadorSenhaBcrypt`, `ProvedorUsuarioAutenticadoSpring` |
| DTO / Command | `dto`, `formulario` |

Os princípios SOLID são respeitados: uma responsabilidade por classe, abertura para extensão
(novas formas de pagamento sem alterar código existente) e dependência de abstrações (portas).

## Banco de dados

Os scripts estão na pasta [`banco`](banco):

| Arquivo | Função |
|---------|--------|
| `01_criar_banco.sql` | Cria o banco `gestaolavanderia` (executar conectado ao banco `postgres`) |
| `02_criar_tabelas.sql` | Cria tabelas, restrições e índices |
| `03_dados_iniciais.sql` | Tabelas de domínio e usuário administrador |
| `04_dados_exemplo.sql` | (Opcional) serviços, insumos e clientes de exemplo |
| `executar_tudo.sh` | Executa todos os scripts na ordem |

**Se utilizar o DUMP que está na pasta banco "gestaolavanderia.sql" não precisa executar os script acima, exceto a criação do database.**

As antigas classes `enum` foram substituídas por tabelas: `nivel_acesso`, `unidade_medida`,
`status_transacao`, `status_lavanderia`, `forma_pagamento`, `status_pagamento` e `tipo_atividade`.

## Como executar

1. Suba o PostgreSQL e crie o banco, por uma das opções:
   - Script: `cd banco && ./executar_tudo.sh postgres localhost 5432 --exemplo`
   - Manual: `psql -U postgres -f banco/01_criar_banco.sql`, depois os scripts `02`, `03` e `04` com `-d gestaolavanderia`
   - Docker: `docker compose up -d` (cria o banco e executa os scripts automaticamente)
2. Se necessário, ajuste a conexão por variáveis de ambiente (valores padrão entre parênteses):
   `BANCO_URL` (`jdbc:postgresql://localhost:5432/gestaolavanderia`), `BANCO_USUARIO` (`postgres`),
   `BANCO_SENHA` (`postgres`) e `CHAVE_LEMBRAR_ME`.
3. Execute a aplicação:

```bash
mvn spring-boot:run
```

4. Acesse <http://localhost:8080> e entre com o usuário `admin` e a senha `$#@ricci`.
   **Troque a senha no primeiro acesso** em *Minha conta*.

Para gerar o pacote executável: `mvn clean package` e depois `java -jar target/GestaoLavanderia.jar`.

## Testes

```bash
mvn test
```

Os testes unitários cobrem as estratégias de pagamento, a fábrica e o cálculo do total do atendimento.

## Personalização

Nome, endereço e telefone exibidos no recibo ficam em `src/main/resources/application.properties`
(prefixo `aplicacao.lavanderia`).
