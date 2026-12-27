# Planilha Studio Pro X

Editor de planilhas executado diretamente no navegador. O aplicativo funciona como um arquivo HTML independente e oferece edição em grade, fórmulas, modelos prontos, múltiplas abas, formatação e exportação de dados.

## Como abrir

Não é necessário instalar Python, Flask ou banco de dados.

1. Baixe o arquivo `PlanilhaStudioProX-aprimorada.html`.
2. Abra o arquivo com um navegador moderno.
3. Comece a editar a partir da célula `A1` ou carregue um modelo na biblioteca lateral.

Google Chrome, Microsoft Edge, Firefox e Safari são opções compatíveis.

## Recursos disponíveis

- Editor de planilhas em grade.
- Barra de fórmulas com suporte a referências de células.
- Fórmulas em português e aliases em inglês.
- Biblioteca com modelos prontos para diferentes áreas.
- Biblioteca de funções com busca, categorias e favoritos.
- Múltiplas planilhas no mesmo documento.
- Criação, renomeação, fechamento e duplicação de abas.
- Adição de linhas e colunas.
- Seleção de células e intervalos.
- Copiar, recortar e colar dados tabulares.
- Desfazer e refazer alterações.
- Soma rápida de uma seleção.
- Negrito, itálico e sublinhado.
- Alinhamento à esquerda, centro e direita.
- Cor do texto e cor de fundo.
- Formatos Geral, Número, Moeda, Porcentagem e Inteiro.
- Configuração de casas decimais.
- Busca e substituição de conteúdo.
- Exibição temporária das fórmulas.
- Avisos sobre erros e problemas na planilha.
- Salvamento automático local.
- Histórico de revisões.
- Importação de arquivos `.xlsx`, `.xls`, `.xlsm` e `.csv`.
- Exportação para `.xlsx`, `.csv`, `.json` e impressão em PDF.
- Layout responsivo para telas menores.

## Fórmulas

As fórmulas começam com `=`. Exemplos:

```text
=SOMA(A1:A10)
=MÉDIA(B2:B8)
=B2*C2
=SE(C2>=100;"Aprovado";"Revisar")
```

O separador `;` também é aceito nos argumentos das funções e convertido internamente para o formato usado pelo editor.

Para consultar funções disponíveis, abra a aba **Funções** na biblioteca lateral.

## Atalhos de teclado

| Atalho | Ação |
|---|---|
| `Ctrl/Cmd + S` | Salvar o documento localmente |
| `Ctrl/Cmd + Z` | Desfazer |
| `Ctrl/Cmd + Y` | Refazer |
| `Ctrl/Cmd + C` | Copiar a seleção |
| `Ctrl/Cmd + X` | Recortar a seleção |
| `Ctrl/Cmd + V` | Colar dados |
| `Ctrl/Cmd + F` | Abrir busca e substituição |
| `Ctrl/Cmd + A` | Selecionar a planilha inteira |
| `Ctrl/Cmd + B` | Alternar negrito |
| `Ctrl/Cmd + I` | Alternar itálico |
| `Ctrl/Cmd + U` | Alternar sublinhado |
| `F2` | Editar a célula ativa |
| `Enter` | Ir para a célula abaixo |
| `Tab` | Ir para a próxima coluna |
| `Delete` | Limpar a seleção |
| `Esc` | Cancelar a seleção múltipla |
| Setas direcionais | Navegar pelas células |
| `Shift` + setas | Ampliar a seleção |

No macOS, use `Cmd` no lugar de `Ctrl` quando o navegador permitir.

## Importação e exportação

### Importar

Use o botão **Abrir** para carregar arquivos Excel ou CSV. Cada aba do Excel é convertida em uma aba do editor.

### Exportar

- **Excel:** salva todas as abas que possuem dados em um arquivo `.xlsx`.
- **CSV:** exporta a aba ativa usando ponto e vírgula como separador.
- **JSON:** cria um backup completo do documento, incluindo abas, estilos e fórmulas.
- **PDF:** abre a janela de impressão do navegador para salvar a planilha em PDF.

## Armazenamento dos dados

O aplicativo usa o `localStorage` do navegador. Os documentos salvos ficam vinculados ao navegador e ao computador em que foram criados.

Para evitar perda de dados:

- Use **JSON** para criar backups.
- Não limpe os dados do site sem antes exportar os documentos.
- Use **Planilhas** para abrir documentos salvos localmente.
- Use **Revisões** para criar pontos de restauração durante o trabalho.

O aplicativo não envia os dados das planilhas para um servidor próprio. A biblioteca SheetJS é carregada pela CDN indicada no arquivo HTML quando houver conexão com a internet.

## Interface do aplicativo

A tela é dividida em três áreas:

- **Biblioteca:** modelos, funções, favoritos e itens recentes.
- **Editor:** título, barra de fórmulas, abas e grade de células.
- **Propriedades:** estatísticas, avisos, formatação, informações da célula e ações da planilha.

Em telas menores, os painéis podem ser alternados pelos botões na parte inferior da tela.

## Compatibilidade

O aplicativo usa recursos modernos do navegador, como:

- `localStorage`.
- Clipboard API para copiar e colar.
- `dialog` HTML para janelas modais.
- `FileReader` para importar arquivos.
- JavaScript ES6+.

Use uma versão atualizada do Chrome, Edge, Firefox ou Safari para obter a melhor experiência.

## Estrutura do arquivo

```text
PlanilhaStudioProX-aprimorada.html
README.md
```

O aplicativo foi empacotado em um único arquivo HTML. CSS e JavaScript estão incorporados no próprio documento.

## Licença

Defina a licença antes de publicar o aplicativo em um repositório público. Para projetos livres e permissivos, a licença MIT é uma opção comum.
