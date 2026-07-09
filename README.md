# Guia de estudos sobre engenharia de prompt utilizando o NotebookLM.


# Tecnicas de prompt
# Estudo de Tecnicas de prompt utilizando o treinamento de um notebookLM sobre o tema.

> o estudo foi voltado para aprofudar as tecnicas de prompt visto anteriormente visando melhor aproveitamento posterior dos recusos de LLM.

# Link do notebook:
https://notebooklm.google.com/notebook/355bdbd0-dd9d-4211-8b22-085ae61a853d

# fontes utilizadas:


https://www.ibm.com/br-pt/think/topics/prompt-engineering-techniques
https://learn.microsoft.com/pt-br/azure/foundry/openai/concepts/prompt-engineering
https://www.promptingguide.ai/pt
https://aws.amazon.com/pt/what-is/prompt-engineering
https://www.dio.me/articles/tudo-sobre-engenharia-de-prompt-seus-beneficios-e-tecnicas

Exemplo de prompt:

> liste as principais tecnicas de prompt e dicas praticas de como utiliza-las, faça apenas um resumo breve listado tem pontos de cada uma, e por fim, me liste quais foram as tecnicas utilizadas neste prompt, não deixe de listar nenhuma e resuma de maneira que um iniciante entenda.

- Neste prompt, visei utilizar as respostas do notebook por meio das seguintes tecnicas:

* Zero-shot Prompting: Foi utilizado o zero-shot tendo em vista que o notebook ja possui contexto devido as fontes adcionadas.

* Instrução Direta: foi utilizada por meio de "liste", "faça", etc. Foi utilizada tendo em vista que seriam tarefas simples, tendo como objetivo precisão na formatação da resposta.

* Especificação da Estrutura de Saída: Foi utilizado para que a resposta atenda a minha espectativa, no caso, que fosse feita em formato de lista.

* Definição de Público-Alvo: Foi utilizado para melhor aequação da resposta visto que estou começando a aprender sobre o tema.

* Restrição Negativa/Positiva: Ao definir uma metrica do que fazer ou não fazer, podemos garantir que nossos parametros serão atendidos.

Resposta obtida:


"""

Aqui está um resumo das principais técnicas de engenharia de prompt e dicas práticas para utilizá-las, seguido pela análise do seu próprio comando:
Principais Técnicas de Engenharia de Prompt
Zero-shot Prompting: Consiste em dar uma ordem direta à IA sem fornecer exemplos prévios
.
Dica: Use para tarefas simples e diretas onde o modelo já possui conhecimento suficiente
.
Few-shot Prompting: Fornece alguns exemplos de perguntas e respostas para a IA aprender o padrão desejado
.
Dica: Útil quando você precisa que a resposta tenha um formato, tom ou estilo de escrita muito específico
.
Chain-of-Thought (Cadeia de Pensamento): Instruir a IA a resolver problemas complexos passo a passo, detalhando o raciocínio
.
Dica: Adicione a frase "Vamos pensar passo a passo" para melhorar a precisão em tarefas lógicas ou matemáticas
.
Tree of Thoughts (Árvore de Pensamentos): A IA explora diferentes caminhos de raciocínio antes de chegar a uma conclusão final
.
Dica: Use para brainstorming ou resoluções de problemas que possuem múltiplas soluções possíveis
.
Least-to-Most (Do Menor para o Maior): Divide um problema grande em subproblemas menores e mais simples, resolvendo-os em sequência
.
Dica: Excelente para guiar a IA em projetos longos, como escrever um ensaio completo partindo de tópicos isolados
.
Self-consistency (Autoconsistência): Pede que a IA gere várias versões da mesma resposta e escolha a que aparece com mais frequência
.
Dica: Utilize para aumentar a confiabilidade em respostas que exigem fatos ou cálculos exatos
.
Dicas Práticas de Uso
Seja Específico e Claro: Evite comandos vagos. Em vez de "resuma isto", use "resuma este artigo em 100 palavras destacando os pontos A e B"
.
Defina o Formato de Saída: Diga explicitamente se deseja uma tabela, uma lista com marcadores (bullets) ou um parágrafo único
.
Dê Contexto: Explique quem a IA deve ser (ex: "Aja como um professor") e quem é o público-alvo (ex: "para um iniciante")
.
Iteração: Se a primeira resposta não for boa, refine o prompt adicionando mais detalhes em vez de desistir
.
"""