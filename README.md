# Isidoro Donuts Vegano

**Tema:** donuts veganos e confeitaria artesanal.

- **Estudante:** —
- **Turma:** —
- **Unidade curricular:** Programação de Aplicativos
- **Curso:** Técnico em Desenvolvimento de Sistemas — Integrado ao Ensino Médio
- **Ano:** 2026

## Sobre o site

O Isidoro Donuts Vegano é um site sobre uma confeitaria fictícia que faz donuts veganos em pequenas fornadas. As páginas apresentam a história da loja, os sabores do cardápio, uma tabela de produtos, uma oficina de cadastro e os canais de contato. Todo o conteúdo foi escrito para esta atividade, e os dados pessoais e comerciais são fictícios.

## Como abrir o projeto

1. Baixe o repositório ou clone com `git clone https://github.com/Aculiecinieks/site-sobre-donuts.git`.
2. Abra o arquivo `index.html` no navegador. Basta dar dois cliques no arquivo.
3. Navegue pelas páginas pelo menu do topo. O projeto não precisa de servidor, instalação ou CSS.

## Páginas

| Arquivo | Função |
| --- | --- |
| `index.html` | Início: apresenta a loja, os sabores e convida o visitante a conhecer a oficina. |
| `sobre.html` | Sobre: conta a história da loja, explica a escolha dos ingredientes e traz o glossário. |
| `dados.html` | Dados: mostra a tabela com preço, calorias e data de lançamento de cada donut. |
| `cadastro.html` | Cadastro: formulário de inscrição na oficina de donuts veganos. |
| `contato.html` | Contato: reúne endereço, telefone, horário, mapa e formulário de mensagem. |

## Acessibilidade

- Idioma `pt-BR`, codificação UTF-8 e meta viewport em todas as páginas.
- Título único no formato "Nome da página — Isidoro Donuts Vegano" e meta description própria.
- Um `header`, um `nav`, um único `main` e um `footer` em cada página.
- Um único `h1` por página e títulos sem pular níveis.
- Link "Pular para o conteúdo" como primeiro elemento do `body`, apontando para o `main`.
- O `main` tem `tabindex="-1"` para receber o foco quando o link de pular é acionado.
- O link da página atual recebe `aria-current="page"`.
- Imagens informativas com texto alternativo descritivo; a imagem decorativa tem `alt=""`.
- Todas as imagens têm `width` e `height` para evitar mudança de layout durante o carregamento.
- Formulários com `label` associado por `for` e `id`, `fieldset`, `legend`, `name`, `autocomplete` e validação nativa.
- Tabela com `caption`, `thead`, `tbody`, `tfoot`, `scope` nas células de cabeçalho e datas em `<time datetime="...">`.
- Links externos com `target="_blank"` e `rel="noopener noreferrer"`.
- O projeto não usa CSS, então o contorno de foco padrão do navegador fica visível.

### Teste de teclado

Teste realizado em 01/12/2026 no Chrome, usando apenas Tab, Shift+Tab, Enter e as setas do teclado.

- O primeiro Tab de cada página leva ao link "Pular para o conteúdo".
- Ao acionar esse link com Enter, o endereço muda para `#conteudo` e o foco vai para o `main`.
- Os cinco links do menu são alcançados na mesma ordem em todas as páginas.
- Na página Sobre, o sumário, os links externos e o link de voltar ao topo são alcançáveis.
- Na página Cadastro, todos os campos, caixas, lista de seleção e botões são alcançáveis.
- No grupo de turnos, a seta para a direita mudou a opção de "Manhã" para "Tarde".
- O campo de data tem quatro paradas nativas no Chrome: dia, mês, ano e seletor do calendário.
- Na página Contato, os links de e-mail e telefone, o mapa e o formulário são alcançáveis.
- Não há armadilha de foco: depois do último elemento, o Tab volta para o começo da página.

## Validação e Lighthouse

| Página | W3C Nu HTML Checker | Lighthouse Acessibilidade |
| --- | --- | --- |
| `index.html` | 0 erros e 0 avisos | 100 |
| `sobre.html` | 0 erros e 0 avisos | 100 |
| `dados.html` | 0 erros e 0 avisos | 100 |
| `cadastro.html` | 0 erros e 0 avisos | 100 |
| `contato.html` | 0 erros e 0 avisos | 100 |

Os relatórios do Lighthouse foram gerados com a versão 13.6.0, categoria Acessibilidade, na configuração móvel padrão. O validador W3C não apresentou avisos, então não há aviso a justificar.

## Fontes consultadas

- W3C Nu HTML Checker: https://validator.w3.org/nu/
- MDN Web Docs, elementos HTML: https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element
- MDN Web Docs, validação de formulários: https://developer.mozilla.org/pt-BR/docs/Learn/Forms/Form_validation
- W3C, WCAG 2.2, tamanho mínimo de alvo: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- Sociedade Vegetariana Brasileira: https://www.svb.org.br/
- Slow Food Brasil: https://www.slowfoodbrasil.com/

## Imagens

As quatro imagens já faziam parte do repositório original do projeto. Elas foram convertidas para JPEG e comprimidas para ficarem abaixo de 300 KB; não foram baixadas de bancos de imagens.

| Arquivo | Dimensões | Tamanho | Conteúdo | Fonte e licença |
| --- | --- | --- | --- | --- |
| `img/equipe-do-isidoro.jpg` | 1020 × 603 | 129,1 KB | Três pessoas segurando pratos com donuts verdes. | Acervo do projeto; uso livre neste trabalho escolar. |
| `img/jardim-da-loja.jpg` | 1024 × 673 | 168,9 KB | Pessoa sentada em um jardim com uma bandeja de donuts. | Acervo do projeto; uso livre neste trabalho escolar. |
| `img/donuts-de-matcha.jpg` | 1018 × 603 | 103,3 KB | Close de dois donuts verdes com glacê. | Acervo do projeto; uso livre neste trabalho escolar. |
| `img/cardapio-de-donuts.jpg` | 900 × 901 | 106,7 KB | Pessoa segurando o cardápio impresso da loja. | Acervo do projeto; uso livre neste trabalho escolar. |

## Decisões de semântica

- O `header` guarda o nome do site e o `nav` com o menu principal, que é repetido igualmente nas cinco páginas.
- O `main` aparece uma única vez por página e contém apenas o conteúdo daquela página.
- O `footer` fica fora do `main` e fecha o documento com o ano.
- Na página Início, usei três `section` porque cada bloco tem um assunto próprio: apresentação, sabores e visita à loja.
- Na página Sobre, usei dois `article` para a história e para os ingredientes, pois cada texto faz sentido sozinho. A curiosidade ficou em um `aside`, por ser um conteúdo complementar. O glossário e as fontes ficaram em `section` porque são partes da página com título próprio.
- Na página Dados, usei uma `section` para a tabela e a interpretação dos números.
- Na página Cadastro, usei uma `section` com o formulário e vários `fieldset` para separar dados pessoais, data, preferências, restrições e termos.
- Na página Contato, usei `section` para endereço, horário e formulário. O endereço fica em `address`, o horário em uma lista de definição (`dl`) e o mapa em um link externo.
- Não usei `div` nem `span` no projeto. Também não usei `<br>`, tabela para posicionar conteúdo, CSS, atributo `style` ou elemento obsoleto.

## Dificuldades e soluções

1. As imagens originais tinham mais de 1 MB cada. Converti para JPEG, mantive as dimensões e reduzi todas para menos de 300 KB.
2. O Lighthouse reprovava o tamanho da área clicável dos links do menu, que tinham 17 px de altura. Como o projeto não pode usar CSS, coloquei o texto de cada link dentro de um parágrafo; assim a área clicável ficou maior e a página passou para 100 em Acessibilidade.
3. O link "Pular para o conteúdo" mudava o endereço, mas não levava o foco para o conteúdo. Adicionei `tabindex="-1"` ao `main` para o foco ir até ele.
4. Os arquivos antigos tinham nomes fora do padrão, páginas vazias e imagens na raiz. Reorganizei as cinco páginas, movi as imagens para `img` e padronizei os nomes com letras minúsculas e hífen.
5. Os totais e as médias da tabela foram calculados e conferidos com os valores do corpo: R$ 104,00 de total, R$ 17,33 de média de preço, 1.875 kcal de total e 312,5 kcal de média.
6. O campo de data mostra várias paradas de Tab no Chrome. É o comportamento nativo do navegador para dia, mês, ano e calendário, e foi registrado no teste de teclado.
