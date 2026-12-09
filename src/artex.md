# Artex para invasão / virou passeio

Ultimamente o canal mal tem tempo pra falar de todas as invasões e vulnerabilidades de segurança rolando por aí. E a culpada provavelmente é essa ferramenta chamada Artex que inaugurou a época do “vibe hacking”.

**Veja também no canal:**

{{#embed https://youtube.com/watch?v=nMXAht-Q8Bk}}

- Vamos começar avisando sobre essa vulnerabilidade do Telegram, que é um dos mensageiros mais usados no Brasil:

{{#embed https://youtube.com/watch?v=h9kRxCVNWcg}}

- Um áudio malicioso consegue execução de código em qualquer cliente Telegram

[https://x.com/k_firsov/status/2129867812432732298](https://x.com/k_firsov/status/2129867812432732298 (preview))

- Atualizar pra qual versão? A última, porque o Telegram lidou mal com essa situação
  - Disseram que é culpa do ffmpeg, não criaram CVE, não divulgaram em blog ou Xwitter
  - Mas pra ficar postando meme eles tem dia todo né?

- Esse é um exemplo de uma vulnerabilidade que pode ser encadeada com outras para conseguir

- Eu vou basear esse roteiro principalmente nesse artigo que tem um excelente resumo do ARTEX e todos os ataques feitos com ele

<https://www.darkreading.com/cyberattacks-data-breaches/artex-ai-pen-test-tool-hackers-weapon>

> Em julho, o desenvolvedor independente Autumn-27 publicou no GitHub o Artex, um framework de testes de intrusão (pen-test) baseado em IA multiagente e de código aberto, desenvolvido na linguagem Go. Trata-se, por concepção, de uma ferramenta legítima. No entanto, como frequentemente ocorre com ferramentas de testes de intrusão (como o notório Cobalt Strike), agentes de ameaças encontraram uma maneira de explorá-la para fins maliciosos. Entre o final do verão e o início do outono, diversos agentes de ameaças já a utilizavam como parte de seu arsenal.
>
> O Artex é capaz de realizar ataques de força bruta em senhas, extrair dados de bancos de dados, enumerar e explorar APIs, entre outras funcionalidades. Isso o torna, por si só, uma ferramenta apta para o comprometimento de credenciais e a movimentação lateral; contudo, sua natureza baseada em agentes permite que o Artex opere a velocidades sobre-humanas. A Microsoft, por exemplo, observou um agente de IA que, em apenas cinco minutos, passou da varredura do GitHub em busca de segredos (chaves, senhas, etc.) para a exfiltração de dados de um Azure Key Vault.

- Em resumo:
  - Uma ferramenta de pentest automatizado que pluga modelos de IA nos passos intermediários
  - O foco é principalmente servidores e infraestruturas de organizações e vários países já estão denunciando os ataques
  - Em Novembro o FBI mandou um alerta específico sobre o uso dessa ferramenta por grupos criminosos
  - O autor original tirou o código da ferramenta do ar em Outubro, mas isso teve basicamente nenhum efeito na sua proliferação
- Eu ouvi de profissionais da área: “nos últimos meses todo mundo tá sendo auditado pelo Artex”

- O problema é que não tem segredo nenhum nessa ferramenta, nós estamos reportando que isso vem acontecendo em diferentes níveis faz alguns anos
  - É uma harness que deixa qualquer modelo trabalhando consistentemente nas tarefas de pentesting e isso é extremamente eficaz
  - O trabalho tedioso e lento de encadear vulnerabilidades e ir avançando com extração de credenciais e dados é automatizado
  - Até modelos mais fracos como o Deepseek Flash (meu xodó) são suficientes
  - O Artex e seus filhos ajudaram a popularizar o “vibe hacking”

- O que fazemos a partir disso?
  - Não é uma situação de “IA quebrando as regras da criptografia” como geralmente está sendo anunciado por agências dos EUA ou Big Techs (nós vamos falar mais desse assunto ainda)
  - São os nossos velhos problemas de sempre: foco em feature e não em segurança, infras antigas e desatualizadas e etc…
  - Auditar, atualizar, consertar bugs e tudo mais ainda é o melhor que podemos fazer  

- Essa onda de ataques é com alvo em instituições por que é aí que está a grana, MAS…

- Nós podemos em breve ver uma onda de ataques focados em indivíduos, utilizando nossos dados pessoais, vulnerabilidades de nossos dispositivos e com “monetizações” inesperadas…
  - A segurança digital pessoal é mais importante do que nunca
  - E esse é um assunto pro pessoal da segurança começar a focar desde agora
