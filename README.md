# Sistema de Gestão de Alunos 🎓

[![CI](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/actions/workflows/ci.yml/badge.svg)](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/actions/workflows/ci.yml)

**Status do projeto:** 🚧 Em desenvolvimento (primeira versão executável de cadastro e consulta de alunos disponível)

Repositório do trabalho da disciplina de **Gestão e Qualidade de Software**, desenvolvido pelo **Grupo 9**.

## 📝 Sobre o Projeto

Este projeto consiste no desenvolvimento de um Sistema de Gestão de Alunos, com foco não apenas na construção do software em si, mas na aplicação de práticas, normas e métricas de qualidade exigidas pela disciplina. O sistema visa facilitar o controle acadêmico (alunos, cursos, matrículas e notas) e serve como objeto de estudo para a implementação de processos de garantia de qualidade de software (SQA): testes automatizados, integração contínua, análise estática e controle de versão.

### Problema atendido

Quando o cadastro de alunos é feito em papel ou em planilhas soltas, é comum haver erros de digitação, cadastros duplicados, CPFs inválidos e dificuldade para localizar um aluno rapidamente. O sistema centraliza o cadastro e aplica regras de validação já no momento em que o dado é digitado.

### Atores

| Ator | Papel no sistema |
|---|---|
| **Secretaria** | Ator principal desta etapa: cadastra e consulta alunos pela tela (a edição está implementada no serviço; a tela de edição está planejada) |
| **Professor** | Planejado para etapas futuras: lançamento de notas |
| **Aluno** | Planejado para etapas futuras: consulta das próprias notas e da situação (aprovado ou reprovado) |

## 🎯 Escopo da etapa atual

**Dentro do escopo:** cadastro e consulta de alunos pela tela, com validação de CPF. A edição de alunos (RF03) está implementada na camada de serviço e coberta por testes automatizados, mas ainda não tem tela.

**Fora do escopo por enquanto:** tela de edição, cursos, matrículas, notas, histórico acadêmico e identificação por perfil. Eles serão incluídos depois que a base de alunos estiver funcionando e testada.

**Decisão de arquitetura:** o sistema é **somente front-end** (HTML, CSS e JavaScript), sem back-end e sem banco de dados. Os dados ficam no navegador, acessados por uma camada de repositório que pode ser trocada no futuro sem afetar o resto do código.

## ✅ Requisitos

### Requisitos funcionais

| ID | Requisito | Descrição |
|---|---|---|
| RF01 | Cadastrar aluno | A secretaria informa nome, CPF e e-mail e salva o aluno |
| RF02 | Consultar alunos | Listar todos os alunos e buscar por nome ou CPF |
| RF03 | Editar aluno | Alterar nome, CPF ou e-mail de um aluno já cadastrado. **Situação:** implementada na camada de serviço (`edicaoService.js`) e coberta por testes; a tela de edição está planejada |

### Requisitos planejados (etapas futuras)

| ID | Requisito | Descrição |
|---|---|---|
| RF04 | Identificação por perfil | Login que distingue Secretaria, Professor e Aluno |
| RF05 | Lançar notas | O professor registra as notas dos alunos matriculados |
| RF06 | Consultar as próprias notas | O aluno, depois de se identificar, vê suas notas e sua situação |

### Regras de negócio

| ID | Regra | Situação |
|---|---|---|
| **RN01** | **CPF válido e único** | **Implementada (`src/js/domain/cpf.js`); foco desta etapa** |
| RN02 | A nota deve estar entre 0,0 e 10,0 | Implementada (`src/js/domain/nota.js`) |
| RN03 | O aluno é aprovado se a média for **maior ou igual a 7,0** | Implementada (`src/js/domain/situacao.js`); será usada na fase de notas |
| RN04 | A matrícula não pode exceder as vagas do curso | Planejada |
| RN05 | O aluno não pode ter matrícula duplicada no mesmo curso | Planejada |
| RN06 | Aluno ou curso com vínculos só pode ser inativado, nunca excluído | Planejada |
| RN07 | O aluno só pode visualizar os seus próprios dados | Planejada (depende de RF04) |

**Detalhe da RN01:**

- O CPF pode ser digitado com máscara (`123.456.789-09`) ou só com números.
- Deve ter exatamente 11 dígitos e os dígitos verificadores corretos.
- Sequências de números iguais (como `111.111.111-11`) são rejeitadas.
- Não pode existir outro aluno com o mesmo CPF.

**Detalhe da RN03:**

- Média maior ou igual a 7,0 resulta em `aprovado`; abaixo disso, em `reprovado`.
- A média precisa estar entre 0 e 10 (reaproveita a RN02); fora dessa faixa, ou se não for número, a função lança `RangeError`.
- O valor mínimo fica na constante `MEDIA_MINIMA`, em um único lugar do código.

### Requisitos de qualidade

| ID | Requisito | Critério de aceite |
|---|---|---|
| RNF01 | Cobertura de testes | Mínimo de **75%** do código-fonte; o CI falha abaixo disso |
| RNF02 | Análise estática | **ESLint** sem erros, executado no CI |
| RNF03 | Quality gate | O `main` só recebe Pull Requests com ESLint sem erros, testes passando e cobertura de pelo menos 75% (ver seção Quality gate) |
| RNF04 | Segurança | Dados digitados pelo usuário nunca são inseridos na página com `innerHTML`; todas as entradas são validadas |
| RNF05 | Usabilidade | Mensagens de erro claras, que dizem o que precisa ser corrigido |
| RNF06 | Compatibilidade | Funciona nas versões atuais de Chrome, Firefox e Edge |
| RNF07 | Privacidade (LGPD) | Coleta apenas os dados necessários: nome, CPF e e-mail |

### Limitações conhecidas

- **Só front-end:** os dados ficam no navegador de quem usa. Eles não são compartilhados entre computadores, e limpar os dados do navegador apaga os alunos cadastrados.
- **Identificação por perfil:** o RF04 seria **simulado** e não ofereceria segurança real, porque qualquer pessoa com conhecimento básico consegue ler os dados pelas ferramentas do navegador. Por isso a regra RN07 só terá efeito real se o sistema ganhar um back-end.
- **Edição sem tela:** a RF03 existe no serviço e nos testes, mas a secretaria ainda não consegue editar pela interface.
- **Validação de CPF:** o sistema confere o formato e os dígitos verificadores, mas não consulta a Receita Federal.
- **Compatibilidade:** o teste de sistema roda em um navegador; Firefox e Edge ainda não foram verificados.
- Essas limitações serão tratadas também no relatório final.

## 🔄 Fluxo principal

1. A secretaria abre a tela de cadastro e preenche nome, CPF e e-mail.
2. O sistema valida os dados (RN01 e formato do e-mail).
3. Se estiver tudo certo, o aluno é salvo e aparece na lista, com mensagem de sucesso.
4. Se houver erro, o sistema mostra o motivo e **não salva**.
5. Na lista, a secretaria busca um aluno por nome ou CPF.

### Critérios de aceitação

| ID | Critério |
|---|---|
| CA01 | **Dado** um CPF válido e ainda não cadastrado, **quando** a secretaria confirma o cadastro, **então** o aluno aparece na lista e o sistema exibe mensagem de sucesso |
| CA02 | **Dado** um CPF inválido, **quando** a secretaria tenta cadastrar, **então** o sistema exibe o erro e não salva o aluno |
| CA03 | **Dado** um CPF já cadastrado, **quando** a secretaria tenta cadastrar outro aluno com ele, **então** o sistema rejeita o cadastro duplicado |
| CA04 | **Dado** um nome ou CPF digitado na busca, **quando** a secretaria busca, **então** só os alunos correspondentes aparecem |
| CA05 | **Dado** uma busca sem resultados, **quando** a secretaria busca, **então** o sistema exibe "Nenhum aluno encontrado" |
| CA06 | **Dado** um aluno cadastrado, **quando** a secretaria altera os dados e confirma, **então** a lista mostra os dados atualizados; se o novo CPF já pertencer a outro aluno, a alteração é rejeitada. *(Verificado por testes automatizados do serviço de edição; a tela de edição está planejada.)* |

Critérios planejados para a fase de notas:

- **Dado** um aluno identificado, **quando** ele consulta suas notas, **então** vê apenas as suas notas e a situação em cada curso.
- **Dado** um aluno identificado, **quando** tenta acessar as notas de outro aluno, **então** o sistema nega o acesso.

## 🛠️ Tecnologias

| Situação | Tecnologia | Uso |
|---|---|---|
| Em uso | HTML5, CSS3 e JavaScript (ES Modules) | Sistema web, sem back-end; dados guardados no navegador |
| Em uso | Node.js (versão LTS atual) | Apenas para rodar as ferramentas de desenvolvimento |
| Em uso | Vitest e `@vitest/coverage-v8` | Testes automatizados e medição de cobertura |
| Em uso | jsdom | Simular o navegador nos testes da tela |
| Em uso | Playwright (`@playwright/test`) | Teste de sistema: fluxo de cadastrar e buscar em um navegador real |
| Em uso | ESLint | Análise estática |
| Em uso | Git e GitHub | Controle de versão |
| Em uso | GitHub Actions | Integração contínua (lint, testes e cobertura a cada envio) |
| Planejado | Figma | Protótipo das telas |
| Se o professor exigir | SonarCloud | *Quality gate* no formato do SonarCloud |

## 🚦 Quality gate

O *quality gate* do grupo é o próprio pipeline de CI, que roda em cada Pull Request:

1. **ESLint** sem erros (análise estática).
2. **Testes** unitários e de integração passando.
3. **Cobertura** de pelo menos 75% (o comando falha abaixo disso).

A proteção do `main` está ativa: a junção de um Pull Request fica bloqueada até haver pelo menos 1 aprovação de revisão, e o resultado do CI aparece em cada PR. O teste de sistema (Playwright) é executado manualmente e ainda não faz parte do pipeline.

| Evidência | Link |
|---|---|
| Pull Request bloqueado pelo quality gate | [#7](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/7) (falha inicial no ESLint antes da correção em `package.json`) |
| Pull Request aprovado pelo quality gate | [#19](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/19) |

## ⚙️ Como configurar e executar

### Pré-requisitos

- [Node.js](https://nodejs.org) versão LTS atual (o projeto usa a v24)
- [Git](https://git-scm.com)

### Configuração

```bash
git clone https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software.git
cd A3-Gestao-e-Qualidade-de-Software
npm install
```

### Executar o sistema

```bash
npm start
```

Abra no navegador o endereço que o comando mostrar no terminal (por exemplo, `http://localhost:3000`). Para encerrar o servidor, use `Ctrl + C`. Com o sistema aberto, a secretaria cadastra alunos, consulta a lista e busca por nome ou CPF. Os dados ficam guardados no navegador.

### Rodar os testes

```bash
npm test
```

### Rodar a análise estática

```bash
npm run lint
```

### Rodar os testes com medição de cobertura

```bash
npm run coverage
```

O comando mostra uma tabela no terminal e gera um relatório navegável em `coverage/index.html`. Ele falha se a cobertura ficar abaixo de 75%.

### Rodar o teste de sistema (Playwright)

```bash
npx playwright install
npm run test:e2e
```

O primeiro comando baixa os navegadores e só é necessário na primeira vez. Se o teste não encontrar o sistema no ar, mantenha o `npm start` rodando em outro terminal.

## 📊 Cobertura de testes

Medição feita pelo robô de CI (`npm run coverage`): **12 arquivos de teste e 76 testes passando**.

| Pasta | Arquivo | Instruções | Branches | Funções | Linhas |
|---|---|---|---|---|---|
| **Total** | **All files** | **100%** | **96,25%** | **100%** | **100%** |
| domain | busca.js | 100% | 100% | 100% | 100% |
| domain | cpf.js | 100% | 100% | 100% | 100% |
| domain | email.js | 100% | 100% | 100% | 100% |
| domain | nome.js | 100% | 100% | 100% | 100% |
| domain | nota.js | 100% | 100% | 100% | 100% |
| domain | situacao.js | 100% | 100% | 100% | 100% |
| repositories | alunoRepository.js | 100% | 100% | 100% | 100% |
| services | cadastroService.js | 100% | 100% | 100% | 100% |
| services | edicaoService.js | 100% | 85,71% | 100% | 100% |
| ui | formulario.js | 100% | 100% | 100% | 100% |
| ui | lista.js | 100% | 100% | 100% | 100% |

**Escopo medido:** todos os arquivos JavaScript de `src/js` (`domain`, `repositories`, `services` e `ui`), conforme o `include` do `vitest.config.js`. Não entram o `index.html` e o `estilo.css`. Mínimo exigido: **75%**, e o CI falha abaixo disso.

**Teste de sistema:** 5 testes do Playwright (`tests/e2e/fluxo-alunos.spec.js`) passando, cobrindo CA01 a CA05. Eles são executados com `npm run test:e2e` e não entram na tabela acima, que mede só o Vitest.

**Execução no CI:** [execução verde no main](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/actions/runs/45733083144) | **Data:** 28/11/2026

## 📁 Estrutura do repositório

```
A3-Gestao-e-Qualidade-de-Software/
├── .github/workflows/ci.yml   # pipeline: lint, testes e cobertura a cada envio
├── src/
│   ├── index.html             # página principal
│   ├── css/
│   │   └── estilo.css
│   └── js/
│       ├── domain/            # regras de negócio puras
│       │   ├── busca.js       # filtrarAlunos (RF02)
│       │   ├── cpf.js         # validação de CPF (RN01)
│       │   ├── email.js       # validação de e-mail
│       │   ├── nome.js        # validação de nome
│       │   ├── nota.js        # nota de 0 a 10 (RN02)
│       │   └── situacao.js    # aprovado ou reprovado (RN03)
│       ├── services/          # casos de uso
│       │   ├── cadastroService.js   # cadastrar aluno (RF01)
│       │   └── edicaoService.js     # editar aluno (RF03)
│       ├── repositories/
│       │   └── alunoRepository.js   # guardar e buscar alunos
│       └── ui/
│           ├── formulario.js  # formulário de cadastro
│           └── lista.js       # listagem de alunos na tela
├── tests/
│   ├── unit/                  # cpf, nome, email, busca, nota, situacao, lista,
│   │                          # formulario, cadastroService e edicaoService
│   ├── integration/
│   │   ├── alunoRepository.test.js
│   │   └── fluxo.test.js      # fluxo de cadastro e consulta
│   └── e2e/
│       └── fluxo-alunos.spec.js   # teste de sistema (Playwright)
├── eslint.config.js           # regras de análise estática
├── playwright.config.js       # configuração do teste de sistema
├── vitest.config.js           # configuração dos testes e limite de 75%
├── package.json
├── LICENSE
└── README.md
```

## 👥 Equipe: Grupo 9

| Nome | RA / Matrícula | GitHub | Perfil |
|---|---|---|---|
| Guilherme Bauer | 10724268566 | [@GuiBauer06](https://github.com/GuiBauer06) | Licença do projeto (LICENSE), validação e normalização de CPF (RN01), serviço de edição de alunos com validações (RF03) e testes unitários com Vitest|
| Gustavo Godinho | 10724268995 | [@gustavo-godinhounisul](https://github.com/gustavo-godinhounisul) | Administração do repositório, busca de alunos (RF02), configuração do ESLint e proteção da branch `main` (quality gate) e testes de sistema com Playwright (E2E) |
| Juan Natan dos Passos | 10724268997 | [@JuanNatan](https://github.com/JuanNatan) | Desenvolvedor: validação de nome e e-mail (RF01), serviço de cadastro de aluno com CPF único (RF01 e RN01) e testes unitários correspondentes; commits alternados de teste e código |
| Vitor Fabiano da Silva | 10724262853 | [@silvavitooor](https://github.com/silvavitooor) | Estrutura do projeto, pipeline de CI e cobertura, camada de persistência (repositório de alunos), testes de integração do fluxo, regra de situação do aluno (RN03) e documentação (README e plano de testes) |
| Vitor Steinbach | 10724268585 | [@steinbachvitor](https://github.com/steinbachvitor) | Camada de interface, testes unitários de interface com jsdom e configuração do servidor local (npm start) |

## 🔎 Rastreabilidade: requisito para testes

| Requisito ou critério | Testes |
|---|---|
| RN01: CPF válido e único | [cpf.test.js](tests/unit/cpf.test.js); CA02 e CA03 em [fluxo.test.js](tests/integration/fluxo.test.js) |
| RN02: nota de 0 a 10 | [nota.test.js](tests/unit/nota.test.js) |
| RN03: situação do aluno (média mínima 7,0) | [situacao.test.js](tests/unit/situacao.test.js) |
| RF01: cadastro (CA01 a CA03) | [cadastroService.test.js](tests/unit/cadastroService.test.js); [fluxo.test.js](tests/integration/fluxo.test.js); [nome.test.js](tests/unit/nome.test.js); [email.test.js](tests/unit/email.test.js); [formulario.test.js](tests/unit/formulario.test.js) |
| RF02: consulta e busca (CA04 e CA05) | [busca.test.js](tests/unit/busca.test.js); [fluxo.test.js](tests/integration/fluxo.test.js); [lista.test.js](tests/unit/lista.test.js) |
| RF03: edição, no serviço (CA06) | [edicaoService.test.js](tests/unit/edicaoService.test.js); a tela de edição está planejada |
| Persistência dos dados | [alunoRepository.test.js](tests/integration/alunoRepository.test.js); teste de recarga em [fluxo.test.js](tests/integration/fluxo.test.js) |
| Fluxo de ponta a ponta (CA01 a CA05) | [fluxo-alunos.spec.js](tests/e2e/fluxo-alunos.spec.js) (Playwright) |

## 🧩 Responsáveis por funcionalidade

Cada linha liga um integrante à sua funcionalidade, ao Pull Request com o código e aos testes correspondentes. A autoria de cada contribuição também está registrada no histórico de commits e de Pull Requests do repositório.

| Integrante | Funcionalidade | Código (PR / commits) | Testes | Situação |
|---|---|---|---|---|
| Vitor Fabiano da Silva | Estrutura do projeto, RN02 (nota) e pipeline de CI | [commit inicial](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/commit/4ec8284); [#2](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/2) | [nota.test.js](tests/unit/nota.test.js) | ✅ Feito |
| Vitor Fabiano da Silva | Repositório de alunos (persistência) | [#9](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/9) | [alunoRepository.test.js](tests/integration/alunoRepository.test.js) | ✅ Feito |
| Vitor Fabiano da Silva | Testes do fluxo de cadastro e consulta | [#15](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/15) | [fluxo.test.js](tests/integration/fluxo.test.js) | ✅ Feito |
| Vitor Fabiano da Silva | Situação do aluno (RN03) | [#16](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/16) | [situacao.test.js](tests/unit/situacao.test.js) | ✅ Feito |
| Vitor Fabiano da Silva | Documentação: README, requisitos, critérios de aceitação e rastreabilidade | [#3](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/3); [#17](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/17) | Não se aplica | ✅ Feito |
| Vitor Fabiano da Silva | Cobertura inicial publicada | Seção Cobertura de testes deste README | Execução no CI (link na seção) | ✅ Feito |
| Gustavo Godinho | Busca de alunos (RF02) | [#8](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/8) | [busca.test.js](tests/unit/busca.test.js) | ✅ Feito |
| Gustavo Godinho | ESLint e proteção do main (quality gate) | [#7](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/7) | Execução no CI | ✅ Feito |
| Gustavo Godinho | Teste de sistema (fluxo cadastrar e buscar) | [#19](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/19) | [fluxo-alunos.spec.js](tests/e2e/fluxo-alunos.spec.js) | ✅ Feito |
| Guilherme Bauer | Licença (`LICENSE`) | [#11](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/11) | Não se aplica | ✅ Feito |
| Guilherme Bauer | Validação de CPF (RN01) | [#12](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/12) | [cpf.test.js](tests/unit/cpf.test.js) | ✅ Feito |
| Guilherme Bauer | Edição de aluno (RF03), camada de serviço | [#18](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/18) | [edicaoService.test.js](tests/unit/edicaoService.test.js) | ✅ Feito (sem tela) |
| Juan Natan dos Passos | Validação de nome e e-mail | [#4](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/4) | [nome.test.js](tests/unit/nome.test.js); [email.test.js](tests/unit/email.test.js) | ✅ Feito |
| Juan Natan dos Passos | Cadastro de aluno (RF01) | [#14](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/14) | [cadastroService.test.js](tests/unit/cadastroService.test.js) | ✅ Feito |
| Vitor Steinbach | Tela de listagem de alunos | [#5](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/5) | [lista.test.js](tests/unit/lista.test.js) | ✅ Feito |
| Vitor Steinbach | Formulário de cadastro e comando `npm start` | [#13](https://github.com/gustavo-godinhounisul/A3-Gestao-e-Qualidade-de-Software/pull/13) | [formulario.test.js](tests/unit/formulario.test.js) | ✅ Feito |

## 🗓️ Próximas entregas

| Entrega | Data | Situação |
|---|---|---|
| Código das Ondas 1 e 2 no `main` (CPF, nome, e-mail, busca, repositório, cadastro, edição no serviço, listagem, formulário, `npm start` e teste de sistema) | Concluído | ✅ |
| Tela de edição de alunos (RF03) | A definir pelo grupo | ⬜ Planejada |
| Teste de sistema no pipeline de CI | A definir pelo grupo | ⬜ Planejado |
| Postagem do trabalho individual no Ulife | 29/11/2026 | ⬜ |
| Apresentação para a turma | 30/11/2026 | ⬜ |
| Mostra ExpoTechArq (pontos extras) | 02 e 03/12/2026 | A confirmar com o professor |

## 🤝 Como contribuir

1. Antes de começar: `git pull`.
2. Crie um branch para a tarefa, por exemplo `feat/RN01-validacao-cpf`.
3. Escreva o **teste primeiro** e depois o código.
4. Faça commits pequenos, com mensagens no formato `feat:`, `fix:`, `test:`, `docs:`, `ci:` ou `chore:`.
5. Envie o branch e abra um **Pull Request**, referenciando a issue do professor (`Refs #1`).
6. Outro integrante revisa e aprova, na ordem abaixo.
7. O CI precisa estar verde (lint, testes passando e cobertura de pelo menos 75%) antes de juntar ao `main`.
8. Issues abertas pelos professores têm prioridade e são resolvidas até a entrega.

**Revisão em roda:**

| Autor do PR | Revisor |
|---|---|
| Guilherme Bauer | Gustavo Godinho |
| Gustavo Godinho | Juan Natan dos Passos |
| Juan Natan dos Passos | Vitor Fabiano da Silva |
| Vitor Fabiano da Silva | Vitor Steinbach |
| Vitor Steinbach | Guilherme Bauer |

## 📄 Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
