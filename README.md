# Alberto Neto | Portfólio de Projetos

Portfólio web pessoal de **Alberto Neto**, associado à **CenterSoft**, que apresenta projetos públicos de desenvolvimento web em uma interface responsiva. A página reúne repositórios do GitHub automaticamente e oferece acesso ao código-fonte e, quando disponível, à demonstração de cada projeto.

> **Status:** projeto front-end estático. A listagem depende da disponibilidade da API pública do GitHub.

## Sumário

- [Visão geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Tecnologias](#tecnologias)
- [Estrutura do projeto](#estrutura-do-projeto)
- [Como executar](#como-executar)
- [Integração com o GitHub](#integração-com-o-github)
- [Personalização](#personalização)
- [Responsividade e acessibilidade](#responsividade-e-acessibilidade)
- [Limitações e cuidados](#limitações-e-cuidados)
- [Publicação](#publicação)
- [Contribuições](#contribuições)
- [Licença e aviso legal](#licença-e-aviso-legal)
- [Contato](#contato)

## Visão geral

O site funciona como uma vitrine centralizada de aplicações e experimentos nas áreas de gestão, finanças, produtividade, documentos, design e entretenimento. A seção de projetos é preenchida dinamicamente a partir dos repositórios públicos da conta GitHub configurada.

A interface inclui as seções **Início**, **Projetos**, **Sobre**, **Contato** e **Observação**, com navegação por âncoras e identidade visual escura com destaques em dourado e azul.

## Funcionalidades

- **Catálogo automático:** consulta repositórios públicos do GitHub e gera cartões de projetos.
- **Filtragem:** exclui forks, repositórios arquivados e o repositório de perfil `centersoft-web.github.io`.
- **Ordenação:** apresenta os projetos alfabeticamente pelo nome, considerando a localidade `pt-BR`.
- **Contador dinâmico:** atualiza a quantidade de projetos exibidos nas seções de apresentação e sobre.
- **Links úteis:** exibe o botão **Ver repositório** e, quando o campo `homepage` contém uma URL HTTP(S), também **Abrir projeto**.
- **Tratamento de erros:** mostra uma mensagem alternativa e um link para o perfil no GitHub caso a consulta falhe.
- **Proteção básica na renderização:** escapa caracteres HTML em campos recebidos da API antes de inseri-los nos cartões.
- **Layout responsivo:** reorganiza os cartões para telas menores.
- **Ano automático:** atualiza o ano do rodapé pelo relógio do navegador.

## Tecnologias

| Tecnologia | Aplicação |
| --- | --- |
| HTML5 | Estrutura semântica e conteúdo da página |
| CSS3 | Estilos, variáveis, grid, flexbox, transições e media queries |
| JavaScript (vanilla) | Requisição à API, processamento e renderização dos projetos |
| Fetch API | Consulta HTTP assíncrona |
| GitHub REST API | Fonte de metadados dos repositórios públicos |

**Não há dependências de frameworks, gerenciador de pacotes ou etapa de compilação no código analisado.**

## Estrutura do projeto

Estrutura mínima esperada para executar o arquivo fornecido:

```text
portfolio/
├── index.html       # Página, estilos e scripts em um único arquivo
├── icon.ico         # Favicon referenciado no HTML
└── README.md        # Documentação
```

**Nota:** o arquivo recebido chama-se `index 27.html`. Para publicação convencional, renomeie-o para `index.html`. O arquivo `icon.ico` é referenciado pelo código, mas não foi fornecido junto com o HTML; adicione-o caso deseje exibir o favicon. A imagem do logotipo no menu está incorporada ao próprio HTML como Base64.

## Como executar

### Opção 1: abrir localmente

1. Salve o HTML como `index.html`.
2. Coloque o arquivo em uma pasta de projeto.
3. Abra `index.html` em um navegador moderno com acesso à internet.

### Opção 2: servidor local (recomendado)

Com Python 3 instalado, execute na pasta do projeto:

```bash
python -m http.server 8000
```

Depois acesse `http://localhost:8000` no navegador.

> A listagem de projetos exige conexão com a internet para consultar a API do GitHub. O servidor local não substitui essa conexão.

## Integração com o GitHub

A conta consultada é definida no JavaScript:

```javascript
const USUARIO_GITHUB = "centersoft-web";
```

O código realiza uma requisição GET ao endpoint:

```text
https://api.github.com/users/centersoft-web/repos?per_page=100&sort=updated&type=owner
```

O fluxo é:

1. Solicitar os repositórios públicos da conta configurada.
2. Verificar o status HTTP e interpretar a resposta JSON.
3. Excluir forks, projetos arquivados e o repositório especial de perfil.
4. Ordenar os itens por nome.
5. Gerar os cartões com nome formatado, descrição, linguagem e links.
6. Atualizar os contadores de projetos.
7. Exibir uma mensagem de fallback se houver falha.

### Campos utilizados

| Campo da API | Uso |
| --- | --- |
| `name` | Título amigável do cartão |
| `description` | Descrição ou texto padrão |
| `language` | Identificação da linguagem ou texto padrão |
| `html_url` | Link para o repositório |
| `homepage` | Link opcional para a aplicação publicada |
| `fork` | Exclusão de forks |
| `archived` | Exclusão de projetos arquivados |

### Observações importantes

- A consulta solicita **até 100 repositórios por resposta**. O código atual não implementa paginação; portanto, o contador representa apenas os repositórios retornados e filtrados, não necessariamente todos os repositórios existentes.
- O parâmetro `sort=updated` influencia a resposta da API, mas a apresentação final é reordenada alfabeticamente no navegador.
- A implementação não usa token de autenticação. A disponibilidade da listagem está sujeita a limites e eventuais falhas da API pública.
- Um campo `homepage` ausente ou que não comece com `http://` ou `https://` não gera botão de demonstração.

## Personalização

### Alterar a conta do GitHub

Substitua o valor de `USUARIO_GITHUB` no script. Revise também os links estáticos do cabeçalho, contato e fallback, que apontam para a conta original.

### Alterar cores

Edite as variáveis CSS declaradas em `:root`:

```css
:root {
  --bg: #07111f;
  --card: #0f1d30;
  --card2: #132741;
  --text: #f3f7ff;
  --muted: #a5b6cc;
  --gold: #e8b94d;
  --line: rgba(255, 255, 255, .1);
}
```

A função `corDoProjeto(indice)` controla as cores de destaque individuais dos cartões.

### Alterar textos e contatos

Edite diretamente as seções HTML `#inicio`, `#sobre`, `#contato` e `#observacao`, além da descrição da página em `<meta name="description">` e do título em `<title>`.

### Alterar o comportamento do catálogo

A função `carregarProjetos()` concentra a consulta, os filtros, a ordenação e a montagem dos cartões. Modifique-a com cuidado para manter a validação dos links e o escape dos dados externos.

## Responsividade e acessibilidade

O layout usa uma grade de 12 colunas:

- **Acima de 900 px:** cartões ocupam quatro colunas, normalmente três por linha.
- **Até 900 px:** cartões ocupam seis colunas, normalmente dois por linha.
- **Até 650 px:** cartões ocupam as 12 colunas, ficando um por linha; o menu de navegação é ocultado.

O HTML define `lang="pt-BR"`, inclui texto alternativo na imagem do logotipo, usa seções identificadas e fornece rótulos textuais para links. **Isso não equivale a uma auditoria completa de acessibilidade.** Recomenda-se testar navegação por teclado, contraste, leitores de tela e acesso às seções em dispositivos móveis. Como o menu é ocultado em telas pequenas, vale considerar um menu móvel acessível em uma evolução futura.

## Limitações e cuidados

- **Dependência externa:** a grade pode ficar indisponível se a API do GitHub falhar, estiver inacessível ou limitar requisições.
- **Sem cache ou paginação:** a implementação atual não armazena respostas e consulta somente a primeira página de até 100 itens.
- **Sem testes automatizados:** não há suíte de testes no arquivo analisado.
- **Links externos:** os cartões dependem dos endereços informados nos metadados dos repositórios.
- **Dados de terceiros:** mantenha a sanitização de textos e a validação de URLs ao ampliar a integração.
- **Conteúdo informativo:** ferramentas relacionadas a legislação, tributos, taxas ou cálculos podem exigir conferência em fontes oficiais atualizadas antes de uso em decisões reais.

## Publicação

Por ser uma página estática, o projeto pode ser hospedado em serviços compatíveis com HTML, CSS e JavaScript, como GitHub Pages ou outras hospedagens estáticas.

Checklist recomendado:

1. Renomear o arquivo principal para `index.html`.
2. Conferir os links de GitHub e os endereços de contato.
3. Adicionar `icon.ico` ou remover sua referência, se não for utilizado.
4. Testar a consulta à API e os estados de erro.
5. Verificar o comportamento em desktop e dispositivos móveis.
6. Publicar os arquivos na hospedagem escolhida.

## Contribuições

Sugestões de melhorias e correções podem ser encaminhadas pelo perfil do GitHub ou pelos contatos abaixo. Antes de enviar alterações, procure preservar o caráter leve do projeto, a responsividade e o tratamento seguro de dados externos.

## Licença e aviso legal

O site se apresenta como um **projeto pessoal, gratuito, independente e sem fins lucrativos**, com materiais voltados a fins educacionais, experimentais e recreativos. Os materiais são disponibilizados no estado em que se encontram, sem garantia de funcionamento contínuo ou adequação a finalidades específicas.

**Licença de código:** o HTML analisado não especifica uma licença de software. Não presuma permissão irrestrita para redistribuição ou uso comercial. Se desejar permitir reutilização formal, inclua um arquivo `LICENSE` com a licença escolhida.

As informações e os cálculos de projetos vinculados devem ser verificados nas fontes oficiais antes de embasar decisões, especialmente quando envolverem regras, alíquotas, tributos ou taxas sujeitos a alterações.

## Contato

- **Autor:** Alberto Neto
- **Projeto:** CenterSoft
- **GitHub:** [centersoft-web](https://github.com/centersoft-web)
- **Suporte:** [suporte@centersoft.com.br](mailto:suporte@centersoft.com.br)
- **Contato:** [contato@centersoft.com.br](mailto:contato@centersoft.com.br)

---

Desenvolvido para reunir ideias e transformá-las em soluções digitais acessíveis pelo navegador.
