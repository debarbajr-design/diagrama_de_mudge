# diagrama_de_mudge
Diagrama de Mudge — IFSul Sapucaia | Projeto de Produtos
Diagrama de Mudge — IFSul (Campus Sapucaia do Sul)

Aplicativo web interativo em arquivo único (index.html) desenvolvido para as aulas de Fundamentos de Projetos do curso de Engenharia Mecânica (4º semestre) no IFSul — Campus Sapucaia do Sul.

A ferramenta permite realizar comparações aos pares entre Requisitos/Atributos, calcular automaticamente a soma de pontos e o peso relativo (%), e exportar os resultados em PDF ou Word (.doc) diretamente pelo navegador, sem necessidade de instalação.

📋 Funcionalidades Atuais

Cabeçalho institucional: Identificação da disciplina e do campus (IFSul — Campus Sapucaia do Sul | Disciplina: Fundamentos de Projetos).

Configuração do Projeto: Campos para Nome do Projeto, Integrante(s) e Quantidade de Requisitos/Atributos (de 2 a 15).

Importação de Requisitos: Suporte direto no navegador para arquivos .docx, .pdf, .odt, .rtf, .txt e .html, com limpeza automática de marcadores e numeração.

Exemplo Pronto (Cafeteira Elétrica): Carrega 5 requisitos (Durabilidade, Segurança, Inclusivo, Colorido, Didático) com pontuações totalizando 40 pontos.

Matriz Interativa em Tons Pastéis: Cada célula possui dois campos clicáveis:

1º campo (Letra): alterna entre vazio, letra da linha e letra da coluna.

2º campo (Pontuação): alterna entre vazio, 1, 3 e 5.

Janela Flutuante (Legenda): Pop-up arrastável com a tabela Letra | Requisito / Atributo para consulta rápida durante o preenchimento.

Modo Educativo / Modo Direto: Alternância para exibir ou ocultar dicas e descrições de apoio.

Manual Passo a Passo: Modal explicativo baseado no tutorial do LabXD / UFPel.

Limpar Tudo: Redefine instantaneamente projeto, integrantes, requisitos, matriz e classificação sem bloqueios de confirm() nativo.

Exportação:

PDF (1 página A4 retrato): Apenas o cabeçalho, dados do projeto e a tabela de classificação atingida.

Word (.doc, 2 páginas): Matriz de comparação aos pares na 1ª página e tabela de classificação na 2ª página.

🕒 Histórico de Desenvolvimento (Resumo da Conversa)

Planejamento e Base Conceitual

Definição do objetivo: criar um aplicativo web em arquivo único (index.html) para hospedagem no GitHub Pages e uso em aula pelos alunos do 4º semestre de Engenharia Mecânica do IFSul (Sapucaia do Sul).

Adoção da metodologia e escala (1, 3, 5) baseadas no artigo Diagrama de Mudge: Passo a Passo (LabXD / UFPel).

Primeira Versão do Aplicativo

Criação da interface com Tailwind CSS em paleta pastel (#DBEAFE, #FFEDD5, #DCFCE7, #F3E8FF).

Implementação da matriz triangular interativa, cálculo em tempo real de pontos e pesos (%), janela flutuante arrastável, alternância Modo Educativo / Modo Direto, modal de Manual Passo a Passo e exportações em PDF e Word.

Adição de Exemplo Prático

Inclusão do botão Carregar Exemplo: Cafeteira Elétrica, preenchendo automaticamente os 5 requisitos e a matriz totalizando 40 pontos (C: 16 pts / 40%, E: 10 pts / 25%, B: 9 pts / 22,5%, A: 5 pts / 12,5%, D: 0 pts / 0%).

Refinamento de Textos e Legendas

Remoção das menções explícitas aos nomes das cores ("Azul" e "Pêssego") nos textos explicativos, legendas e manual, substituindo por termos funcionais neutros (1º campo (Letra) e 2º campo (Pontuação)), mantendo as cores pastéis nas células.

Evolução da Exportação em PDF

Testes com diferentes abordagens de exportação (@media print, html2pdf.js, jsPDF) e retorno à paleta pastel original.

Ajuste final para visualização limpa em nova aba com cartão A4 centralizado, barra de ações (Salvar como PDF / Imprimir e Fechar) e fallback automático de download caso pop-ups sejam bloqueados.

Alteração do escopo do PDF para exportar apenas a lista de Requisitos/Atributos com a classificação atingida (1 página A4 retrato), mantendo o relatório completo de 2 páginas no Word (.doc).

Importação de Requisitos via Arquivo

Adição do botão Importar Requisitos com leitura local no navegador utilizando Mammoth.js (.docx), PDF.js (.pdf), JSZip (.odt) e parsers nativos (.rtf, .txt, .html).

Ação de Limpeza e Correção de Sintaxe

Substituição do diálogo nativo window.confirm() na limpeza da matriz para evitar bloqueios em iframes/previews.

Renomeação da ação de Limpar Matriz para Limpar Tudo, zerando todos os campos do formulário, requisitos e pontuações.

Correção de erro de sintaxe na função cycleCellScore() (restauração de renderRanking(); e fechamento de chaves), restabelecendo o carregamento completo do script e a importação de arquivos.
