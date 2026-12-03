# É o fim da criptografia? NÃO…

  
mas, por quê estamos falando disso agora?

**Veja também no canal:**

{{#embed https://youtube.com/watch?v=StmAU0MxL-4}}

- Muito foda ser um canal que tenta explicar esse tipo de assunto de tecnologia para um público leigo, porque aí eu tenho que entender e tentar explicar esse tipo de coisa:

[https://scottaaronson.blog/?p=10379](https://scottaaronson.blog/?p=10379 (preview))

> “Tenho quase certeza, com base em várias fontes confiáveis, de que os laboratórios de IA têm em mãos, neste momento, uma ou mais revelações bombásticas nessa área”, acrescentou ele, antes de fazer uma ressalva: “Preocupa-me que a descrição exata do que foi feito possa ter sido distorcida, como numa brincadeira de ‘telefone sem fio’.”

- O Scott é um especialista respeitado da área de criptografia (eu já trouxe ele em alguns roteiros sobre o assunto no passo) e já vem escrevendo sobre a relação entre provas matemáticas e a quebra da proteção que a criptografia nos dá.
  - Então essa postagem causou uma baguncinha na área

- **Aparentemente** o que estava sendo referido era isso aqui, um avanço que potencialmente quebra a criptografia pós quântica… sim nós vamos explicar isso:

[https://economictimes.indiatimes.com/tech/artificial-intelligence/anthropic-says-it-found-theoretical-way-to-crack-encryption-that-protects-internet/articleshow/136311687.cms](https://economictimes.indiatimes.com/tech/artificial-intelligence/anthropic-says-it-found-theoretical-way-to-crack-encryption-that-protects-internet/articleshow/136311687.cms (preview))

- Porém a última **BREAKING NEWS** é esse anúncio de uma coalisão de big tech e governo dos EUA mandando todo mundo usar criptografia mais moderna, num tom extremamente assustador:

> A joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle:
>
> We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet.

[https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities?preview=true (preview))

- E o CEO da Cloudflare (que manja muito de quebrar a internet) mandou essa aqui:

![image.png](./criptografia/1.png)

- Será que é real? É exagero? É marketing? É manipulação do mercado?
  - Esse nível de postagem vaga deixa profissionais de TI malucos… o que a gente precisa fazer?
  - Estamos lidando com uma nova atualização de rotina e uma dor de cabeça por alguns meses OU com o colapso social? 

- Então vamos tentar explicar como chegamos até aqui, qual a relação entre as novas descobertas matemáticas e a criptografia que usamos no dia a dia…

- Nos últimos meses os laboratórios de IA descobriram uma maneira muito conveniente que os seus modelos conseguem criar provas de matemática teórica, principalmente fazendo uso de uma linguagem chamada Lean (criada por um BR btw)

[https://pt.wikipedia.org/wiki/Lean_(linguagem_de_programa%C3%A7%C3%A3o)](https://pt.wikipedia.org/wiki/Lean_(linguagem_de_programa%C3%A7%C3%A3o) (preview))

- Essa linguagem permite que se expressem provas matemáticas de uma maneira que é “compilável” como um programa de computador. Se for possível expressar em Lean ele vai rodar e dizer: “verdade” ou “falso”.
  - Além de ser uma maneira extremamente elegante de documentar provas matemáticas isso permite que nós usemos LLMs, geradores de texto não determinístico, para manipular texto e estruturar provas
  - Se o Lean rodar, a prova tá pronta\*

\*: na realidade isso aqui é uma parte extremamente contenciosa da coisa, vou deixar um vídeo aqui explicando esse problema

{{#embed https://youtube.com/watch?v=yUoezeDBhD0}}

- Eu não vou também entrar na discussão mais específica sobre o propósito da matemática teórica e a moda caralha que essas provas estão sendo liberadas para os matemáticos entenderem e pro público lidar.

[https://www.wired.com/story/ai-solved-maths-most-famous-problem/](https://www.wired.com/story/ai-solved-maths-most-famous-problem/ (preview))

> Levent Alpöge publicou, na linguagem de programação Lean, uma demonstração da hipótese de Riemann — um problema com 167 anos de existência — que ele elaborou com a ajuda de Claude. Embora se presuma amplamente que a conjectura, que descreve a distribuição dos números primos, seja verdadeira, muitos matemáticos tentaram, sem sucesso, comprová-la de forma definitiva; o problema tornou-se, por assim dizer, o "Santo Graal" da teoria dos números.

- Não dá pra deixar de fazer o paralelo com a famosa cena do ‘Guia do Mochileiro das Galáxias’: a prova tá aí e tá certa, mas como a gente chegou nela eu sei lá.

![image (3).png](./criptografia/2.png)

- Outra prova importantíssima que saiu esses dias foi VP ≠ VNP:

[https://blog.computationalcomplexity.org/2026/11/vp-vnp.html](https://blog.computationalcomplexity.org/2026/11/vp-vnp.html (preview))

- Pelo que eu entendi é um resultado “análogo” na álgebra da mais famosa pergunta da Ciência da Computação que é o P vs NP. Eu não vou me propor a dizer que entendo ou conseguiria explicar isso, mas temos um espectro de especialistas com opiniões sobre a **possibilidade** de vermos uma prova do P vs NP na nossa vida.
- Por que esse é o problema mais importante? Basicamente ele faz a pergunta:
  - Se um problema é **verificável** em tempo polinomial ele também é **solucionável** em tempo polinomial?
  - “Dado os números primos x e y ; eles são fatores de z” → 13 e 11 ; 143 / 13 = 11 → factível em tempo polinomial
  - “Dado z encontre os fatores primos x e y” → encontre os fatores primos de 143 → soluções em tempo exponencial

- Com o uso de ferramentas de IA que basicamente estão fazendo força bruta de todas as provas matemáticas e com o lançamento de centenas de artigos com pequenos resultados que a gente não necessariamente entende… alguns pesquisadores estão meio preocupados:
  - Aonde estão os nossos resultados de criptografia?
  - Será que eles sabem de alguma coisa que nós não sabemos?
  - Esses SUPOSTOS resultados escondidos já representam a quebra da criptografia ou eles podem ser um passo para chegarmos lá?

### Tentando explicar criptografia VS computadores quânticos em alguns minutos

- O preceito mais básico da criptografia é que nós vamos embaralhar alguma informação de uma maneira previsível e determinística, porém deve ser rápido desembaralhar ela para quem fez o processo original e impraticável para um terceiro que não tem acesso ao segredo

- É o velho esquema do Bob ↔ Alice com a Eve tentando escutar no meio

- Os algoritmos de criptografia precisam de ‘primitivas’ matemáticas que tem essa característica de ser fácil de resolver para quem tem o segredo e impraticável para quem não tem, algumas delas são:
  - Números primos muito grandes
  - Curvas Elípticas
  - Sistemas de reticulados

- Acontece que para um computador quântico (teórico) já existe (em teoria) um algoritmo que poderia fazer a fatoração de números primos ou quebrar as curvas elípticas em tempo praticável:

[https://pt.wikipedia.org/wiki/Algoritmo_de_Shor](https://pt.wikipedia.org/wiki/Algoritmo_de_Shor (preview))

- Por isso existe a movimentação há alguns anos de mover todos nossos padrões de criptografia para algoritmos “pós quânticos”
  - Algoritmos que mesmo um computador quântico não consegue fazer em tempo hábil
  - O paper que a Anthropic fez um auê todo foi um método, para num computador quântico, quebrar uma criptografia pós quântica (não de maneira prática)

- Mesmo que não exista hoje e nos próximos anos computadores quânticos, pode-se fazer uma estratégia de “guardar tudo agora e decriptar depois”

- Entendem por que é complicado? É um assunto complexo até para os próprios especialistas e quem está de fora e disser que está 100% está mentindo

### Conclusão: Hype VS Pânico VS Psicose de IA VS negacionismo de IA

- O que dificulta a situação é que não existe uma resposta apenas e todos estamos passando por diferentes níveis dos mesmos efeitos
- Provavelmente partes desse vídeo vão ser invalidadas por novas revelações, mas pelo menos eu tentei dar uma boa base pra vocês 

- Fiquem de boas e não entrem em pânico, adeus e obrigado pelos likes.
