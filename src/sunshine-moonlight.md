# Como usar Sunshine/Moonlight

- Já pensou em usar o seu computador como um videogame na sua sala? Já? Como você faz? Leva ele pra sala, usa um cabo hdmi bem longo? Ou talvez use o Steam Link?

[https://moonlight-stream.org/](https://moonlight-stream.org/ (preview))

- Então hoje eu quero apresentar um, na realidade dois projetos abertos que podem facilitar muito a sua vida

- Eles são: um servidor e um cliente que permitem que dispositivos como TVs, celulares, tablets e videogames façam o streaming de jogos a partir de uma máquina mais potente

- Eles também reconhecem o input de mouse, telcado e joysticks e já redirecionam ele pro computador automaticamente

- Então eu posso por exemplo ir jogar os meus jogos da Steam que estão rodando no meu PC com Linux aqui, ali na minha sala, conectando o um controle com bluetooth na minha TV

### Histórico do projeto

- O Moonlight começou como uma implementação do protocolo Geforce Now de streaming do NVIDIA Game Shield:

[https://en.wikipedia.org/wiki/Nvidia_Shield_Portable](https://en.wikipedia.org/wiki/Nvidia_Shield_Portable (preview))

- Em 2022 o produto foi descontinuado pela NVIDIA e o Moonlight decidiu fazer o seu próprio servidor: o Sunshine
  - O Moonlight não depende do Sunshine, ele ainda funciona com dispositivos que usem o GeForce Now e também outros protocolos

- O projeto funciona como o Steam Link, porém totalmente aberto e com suporte a muitos tipos de dispositivos diferentes, além de suporte a servidores com placas da AMD e Intel desde que suportem a codificação HEVC necessária

## Instalando e rodando

- Primeiro o servidor (o seu computador que vai rodar os jogos)

[https://docs.lizardbyte.dev/projects/sunshine/master/md_docs_2getting__started.html](https://docs.lizardbyte.dev/projects/sunshine/master/md_docs_2getting__started.html (preview))

- O Sunshine possui uma interface web para configuração em <http://localhost:47990>
  - Na primeira vez que você acessar ele pede um usuário e uma senha
  - Aqui você gerencia os dispositivos e confighurações geras do servidor

[https://github.com/SunshineStream/](https://github.com/SunshineStream/ (preview))

- Agora nós vamos instalar o Moonlight em algum dispositivo onde queremos jogar nossos jogos:
  - Vou fazer aqui usando o aplicativo do Moonlight para LGTV do Homebrew (você precisa ter a sua TV desbloqueada, um dia podemos fazer um vídeo sobre) <https://repo.webosbrew.org/apps/com.limelight.webos/>
  - Digitamos o IP do nosso computador na rede, clicamos em conectar
  - Aí voltamos na interface do Sunshine, clicamos em PIN
  - Digitamos o PIN e um nome pro dispotitivo
  - E tá funcionando…

- É bom lembrar que os dispositivos conectados tem acesso ao seu computador e sua tela, então coloque uma senha no seu Sunshine

### Como otimizar a sua conexão?

- O dispositivo servidor precisa ter processamento suficiente para rodar o jogo e codificar a imagem. Uma placa de vídeo não muito jurássica é suficiente para usos comuns
- O dispositivo cliente precisa ter processamento o suficiente para para fazer a decodificação do vídeo
- A rede precisa possuir uma banda suficiente para aguentar o bitrate e uma latência baixa
  - Rede cabeada no servidor é o ideal
  - Com o servidor no ethernet e wifi 6 aqui em casa eu consigo basicamente jogar em tempo real em todos dispositivos?

### Quais dispositivos?

- TV LG: <https://repo.webosbrew.org/apps/com.limelight.webos/>
- Tablet, Celular, ‘tv box’ e caixas de streaming: <https://f-droid.org/en/packages/com.limelight/>
- R36S: precisa do ArkOS para r36s <https://github.com/southoz/dArkOSRE-R36> e o Moonlight baixado do Portmaster <https://portmaster.games/>
- Nintendo Switch: um switch desbloqueado e <https://github.com/XITRIX/Moonlight-Switch/releases>

### Dicas aleatórias

- No Linux a dica que eu dou é usarem o sistema X11, no Wayland ainda acontecem coisas estranhas
- Mesmo que o jogo ou emulador não dependa da Steam eu recomendo passar o launcher por ela porque o Big Picture e o suporte para controles facilita muito a vida
- Se você tem múltiplas telas no computador e o dispositivo não consegue achar a correta a solução mais fácil é desativar a que você não vai usar 

### Tá bom ou querem mais?
