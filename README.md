<h1 align="center">Rafael Andrade</h1>
<p align="center"><strong>▶ Desenvolvimento de software · Aplicações web · Banco de dados</strong></p>
<p align="center">
  <a href="#projetos-em-destaque">Projetos</a> ·
  <a href="#linguagens-e-tecnologias">Tecnologias</a> ·
  <a href="#formação-complementar">Formação</a>
</p>

Este é meu portfólio de desenvolvimento de software. Aqui você encontra o estudo de caso do FlowAct, dois projetos em Java e o MiniLang, desenvolvido em equipe na graduação.

## Linguagens e tecnologias

<p>
  <a href="https://github.com/rafaelpsandrade/stock-ledger" title="Java 21"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/java/java-original.svg" width="36" height="36" alt="Java 21"></a> &nbsp;
  <a href="https://github.com/rafaelpsandrade/stock-ledger" title="Spring Boot"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/spring/spring-original.svg" width="36" height="36" alt="Spring Boot"></a> &nbsp;
  <a href="https://github.com/rafaelpsandrade/reconciliador" title="Apache Maven"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/maven/maven-original.svg" width="36" height="36" alt="Apache Maven"></a> &nbsp;
  <a href="https://github.com/rafaelpsandrade/stock-ledger" title="PostgreSQL"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/postgresql/postgresql-original.svg" width="36" height="36" alt="PostgreSQL"></a> &nbsp;
  <a href="https://github.com/rafaelpsandrade/minilang-compilador-Projetoll-" title="Python"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/python/python-original.svg" width="36" height="36" alt="Python"></a> &nbsp;
  <a href="https://flowact-portfolio.pages.dev/" title="HTML5"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/html5/html5-original.svg" width="36" height="36" alt="HTML5"></a> &nbsp;
  <a href="https://flowact-portfolio.pages.dev/" title="CSS3"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/css3/css3-original.svg" width="36" height="36" alt="CSS3"></a> &nbsp;
  <a href="https://flowact-portfolio.pages.dev/" title="JavaScript"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/javascript/javascript-original.svg" width="36" height="36" alt="JavaScript"></a> &nbsp;
  <a href="https://flowact-portfolio.pages.dev/" title="Supabase"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/supabase/supabase-original.svg" width="36" height="36" alt="Supabase"></a> &nbsp;
  <a href="https://flowact-portfolio.pages.dev/" title="Cloudflare Pages"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.18.0/icons/cloudflare/cloudflare-original.svg" width="36" height="36" alt="Cloudflare Pages"></a>
</p>

### Ferramentas de desenvolvimento

<p>
  <a href="https://chatgpt.com/" title="ChatGPT"><img src="https://chatgpt.com/cdn/assets/startup-v2/optimized/assets/favicon-48x48.7d42b2e65f.png" width="36" height="36" alt="ChatGPT"></a> &nbsp;
  <a href="https://openai.com/codex/" title="Codex"><img src="https://raw.githubusercontent.com/backnotprop/orchestrator/583acf4b469b91131f96ae2136797749c788b4c7/assets/providers/codex-icon-light.png" width="36" height="36" alt="Codex"></a>
</p>

Uso **ChatGPT e Codex** para automatizar tarefas repetitivas, explorar alternativas de implementação, propor testes e documentar decisões técnicas. Antes de integrar mudanças, reviso o código, executo os testes e confiro as regras de negócio.

## Projetos em destaque

### Projetos Java

| Projeto | O que demonstra |
| --- | --- |
| [Stock Ledger](https://github.com/rafaelpsandrade/stock-ledger) | API REST com Java 21, Spring Boot, Spring JDBC e Flyway. Registra movimentações de estoque com idempotência e impede que retiradas simultâneas consumam o mesmo saldo. |
| [Reconciliador](https://github.com/rafaelpsandrade/reconciliador) | Aplicação de linha de comando com Picocli e Apache Commons CSV. Concilia pagamentos com `BigDecimal`, identifica divergências e gera um relatório CSV. |

Os dois projetos incluem testes e exemplos de execução em seus próprios repositórios.

### MiniLang · Compilador e interpretador didático

Projeto em equipe da disciplina de Linguagens Formais e Compiladores, implementado em **Python**. A MiniLang executa programas com variáveis, expressões, condicionais e laços. O código-fonte passa pela análise léxica e sintática, pela construção da árvore sintática (AST) e pela interpretação.

[Repositório](https://github.com/rafaelpsandrade/minilang-compilador-Projetoll-) · [Gramática](https://github.com/rafaelpsandrade/minilang-compilador-Projetoll-/blob/main/docs/gramatica.md)

<details>
<summary>Como rodar o exemplo e os testes</summary>

Na raiz do repositório do MiniLang, com Python 3.10 ou superior:

```bash
python -m src.main exemplos/programa_valido.ml
python -m unittest discover -s tests -v
```

O [programa de exemplo](https://github.com/rafaelpsandrade/minilang-compilador-Projetoll-/blob/main/exemplos/programa_valido.ml) combina os laços `while` e `for` e imprime `12`.

</details>

### FlowAct · Gestão de demandas de marketing

Desenvolvi um piloto web para centralizar as solicitações de marketing de um cliente e acompanhar o trabalho da entrada do pedido à entrega. O sistema reúne produção, aprovações, campanhas, despesas e indicadores em uma única interface.

#### O que implementei

- **Portal de solicitações e produção** · Criei formulários com briefings por tipo de pedido, um quadro Kanban e listas com busca e filtros. A triagem define prioridade, prazo e responsável. As tarefas podem correr em paralelo na mesma fase, e o material só segue para aprovação quando as etapas obrigatórias são concluídas.
- **Aprovações e controle financeiro** · Implementei pedidos de complemento, devolução para ajustes e confirmação de entrega. No financeiro, trabalhei com orçamento mensal, reserva de verba por campanha, controle de gastos, aprovação de aumentos e conferência para liberar o saldo. O módulo de assinaturas registra solicitações, renovações e pagamentos em um orçamento próprio.
- **Acesso e acompanhamento** · Implementei cadastro por unidade, setor e cargo, convites por e-mail e aprovação de perfil. O sistema diferencia as permissões de administração, gerência, equipe e solicitante e registra as operações em históricos, notificações e auditoria. Os relatórios incluem filtros e exportação CSV.

#### Tecnologias, banco e publicação

| Área | Aplicação no piloto |
| --- | --- |
| **Frontend · HTML, CSS e JavaScript** | Interface responsiva com navegação por perfil, painel de indicadores, formulários e integração com o SDK do Supabase. |
| **Dados · PostgreSQL no Supabase** | Modelei 20 tabelas para estrutura organizacional, demandas e tarefas, campanhas, assinaturas e eventos. Usei chaves estrangeiras, índices, restrições e políticas de acesso por linha (RLS). As funções SQL chamadas por RPC validam transições, permissões e limites de orçamento no banco. |
| **Autenticação · Supabase Auth** | Configurei confirmação de e-mail por SMTP e autenticação em dois fatores (TOTP) para administração e gerência. A liberação do acesso também depende de convite e aprovação do cadastro. A revogação interrompe novas operações, e o arquivamento preserva o histórico. |
| **Deploy e domínio · Cloudflare Pages** | Publiquei o frontend por upload do pacote ZIP no ambiente de produção, em um subdomínio gerenciado `pages.dev` com HTTPS. Configurei cabeçalhos de segurança no arquivo `_headers`, incluindo uma política de segurança de conteúdo (CSP). |
| **Verificação · SQL e navegador** | Os testes do piloto cobriram isolamento entre solicitantes, permissões, etapas de produção e limites financeiros. A entrega também registrou o primeiro cadastro e o acesso administrativo com MFA, além da verificação do deploy da atualização de cadastro. |

#### Demonstração de portfólio

Recriei o layout e os fluxos do piloto em uma demo independente. O frontend em HTML, CSS e JavaScript roda no **Cloudflare Pages**. O **Supabase Auth** abre uma sessão de visitante, e as operações gravam um cenário fictício no **PostgreSQL**, com isolamento por visitante via RLS.

Em **Roteiro da demo**, você pode trocar de perfil, acompanhar uma solicitação até a entrega e testar regras de produção, orçamento e acesso. Os papéis internos são fictícios.

##### Telas da demonstração

**Painel de operação** — Indicadores de produção, aprovações pendentes e próximas entregas.

[![Painel do FlowAct com demandas por etapa e próximas entregas](assets/flowact/painel.webp)](assets/flowact/painel.webp)

| Aprovação de demanda | Controle de orçamento |
| --- | --- |
| [![Demanda fictícia com fases concluídas e ações de aprovação ou devolução](assets/flowact/aprovacao.webp)](assets/flowact/aprovacao.webp) | [![Orçamento mensal fictício com valores reservados e saldo disponível](assets/flowact/orcamento.webp)](assets/flowact/orcamento.webp) |
| A gerência acompanha as etapas concluídas e pode aprovar o material ou devolver para ajustes. | O módulo mostra os valores reservados por campanha e o saldo disponível do mês. |

[Experimentar a demonstração online](https://flowact-portfolio.pages.dev/)

<!--
Para adicionar um projeto, copie este bloco para fora do comentário e preencha:

### Nome do projeto · Tipo de trabalho

Descreva o problema, o que você implementou e o resultado. Informe as tecnologias usadas.

[Código](URL_DO_REPOSITORIO) · [Demonstração](URL_DA_DEMONSTRACAO)
-->

## Formação complementar

- **Java COMPLETO: Do Zero ao Profissional + Projetos!** — Cod3r Cursos Online, na Udemy. 77 horas, concluído em julho de 2025.

<!-- Quando quiser divulgar um contato profissional, adicione ao final uma seção "## Contato" com o LinkedIn ou e-mail escolhido. -->
