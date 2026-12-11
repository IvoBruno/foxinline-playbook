# FoxInline Playbook — Base de Conhecimento

Base de conhecimento pessoal com procedimentos, regras operacionais, configurações e soluções de problemas do dia a dia no sistema **FoxInline / Notário**.

## Catálogo de Tópicos

| Tópico | Documento | Conteúdo / Palavras-chave |
| :--- | :--- | :--- |
| Chat e Atendimento | [atendimento-e-chat.md](docs/atendimento-e-chat.md) | Atalho `/`, mensagens padronizadas, notas internas de selo |
| Administração e Configurações | [administracao-e-configuracoes.md](docs/administracao-e-configuracoes.md) | Admin, usuários, permissões, senha padrão (`notario`), CPF duplicado, cabeçalho, obrigatoriedade |
| Selos e Selagem | [selos.md](docs/selos.md) | Cancelamento de selagem, selo de protesto, retificação (CE), selo não enviado, selo postergado, terminal |
| Atos e Emolumentos | [atos-e-emolumentos.md](docs/atos-e-emolumentos.md) | Edição/habilitação, desprática, nota fiscal, Writer, tabela TJPI, competência, averbação, certidões |
| Protesto, CENPROT e CRA | [protesto-cenprot-cra.md](docs/protesto-cenprot-cra.md) | RESOLVE/CENPROT, status incorreto (`APTO`/`TXE`), livro via banco, retorno/andamento, cancelamento de devolução |
| Livros e Acervos | [livros-e-acervos.md](docs/livros-e-acervos.md) | Livro não aparece, página pulada, consulta de protocolos, divergência de CNS / acervos |
| Imóveis e Matrículas | [imoveis-e-matriculas.md](docs/imoveis-e-matriculas.md) | Fechamento de edição aberta, resgate, atualização de numeração de matrícula (`Edital`) |
| Registro Civil (RCPN) | [registro-civil.md](docs/registro-civil.md) | Naturalidade do genitor, existência de filhos, envio ao SIRC, homologação CRC |
| Integrações e Erros Gerais | [integracoes-e-erros.md](docs/integracoes-e-erros.md) | Prestação de contas (IP vs link), erro `HTTP 500`, INTERPI/CERURB, certificado digital (`DPS`) |

## Convenções de Documentação

Para manter os documentos consistentes e fáceis de consultar no GitHub:

- **Caminhos de interface**: em **negrito** separados por `→` (ex.: **Ações → Cancelar devolução**).
- **Comandos, atalhos, códigos e valores literais**: em `código` (ex.: `/cancelar`, `notario`, `CTRL + R`, `HTTP 500`).
- **Procedimentos ordenados**: listas numeradas (`1.`, `2.`, `3.`).
- **Avisos e regras críticas**: blocos de alerta do GitHub (`> [!WARNING]`, `> [!IMPORTANT]`, `> [!TIP]`, `> [!NOTE]`).

## Como Expandir a Base

### Adicionar uma nota a um tópico existente
1. Abra o arquivo correspondente em `docs/`.
2. Adicione uma nova seção `## Título do Assunto` descrevendo o procedimento ou regra.
3. Atualize a coluna **Conteúdo / Palavras-chave** na tabela acima, se o assunto for novo.

### Criar um novo tópico
1. Copie [docs/_template.md](docs/_template.md) para `docs/<nome-do-topico>.md` (use minúsculas e hifens, sem acentos).
2. Preencha o título, resumo e seções do novo documento.
3. Adicione uma linha correspondente na tabela **Catálogo de Tópicos** deste `README.md`.
