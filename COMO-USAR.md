# Ponto: MVP interno do Grupo Martins

O app fala o roteiro no seu fone, uma frase por vez. Você repete cada frase olhando para a lente, e o celular grava. Não precisa decorar nem ler.

## Para quem vai gravar

1. Abra o link do app no **Safari** do iPhone. Toque em Compartilhar e depois em **Adicionar à Tela de Início**. A partir daí ele abre como um app.
2. Toque em **+ Novo roteiro** e cole o texto.
   - Para a IA escrever o roteiro, toque em **Criar roteiro com IA**. Descreva a ideia e toque em **Copiar pedido**. Cole no Claude e traga o texto de volta para o app.
3. Confira a lista de frases embaixo do texto. Se alguma ficou longa, ponha um ponto final no meio dela.
4. **Coloque o fone.** Prefira fone com fio. Sem fone, o microfone grava a voz do app junto com a sua.
5. Toque em **Gravar com ponto** e depois em **Começar**. Depois de uma contagem de 3 segundos:
   - **Ouça** quer dizer que o app está falando a frase.
   - **Fale** quer dizer que é a sua vez, e a barra mostra quanto tempo falta.
   - Os botões **Voltar**, **Repetir**, **Pausar**, **Próxima** e **Parar** funcionam durante a gravação.
6. No fim, toque em **Salvar no Fotos** e escolha **Salvar Vídeo**. O vídeo vai para o app Fotos.

Para treinar antes de gravar, use **Só o áudio do ponto**: o app fala as frases e não liga a câmera.

### Gravar com a câmera nativa do celular

Para usar a câmera nativa, o ponto precisa tocar num **segundo aparelho**, como outro celular, um tablet ou o notebook:

1. No segundo aparelho, abra o app, conecte o fone e toque em **Só o áudio do ponto**.
2. No celular principal, abra a câmera nativa e comece a gravar.
3. Toque em **Começar** no segundo aparelho e repita as frases olhando para a lente.

Tudo num celular só funciona apenas com a gravação dentro do app. Com a câmera nativa aberta, o iPhone não deixa outro app falar nem mostrar texto por cima dela.

## Voz no iPhone: precisa da ElevenLabs

No iPhone, a voz embutida do aparelho e a câmera não funcionam juntas pelo navegador: quando a voz fala, a câmera cai; quando a câmera grava, a voz fica muda. Por isso, para gravar com o ponto no iPhone, o app usa a ElevenLabs, que entrega cada frase como um arquivo de áudio comum.

1. Em elevenlabs.io, entre em **Developers → API Keys** e crie uma chave.
2. No app, abra **Ajustes**, cole a chave e toque em **Carregar vozes**. Escolha uma voz.
3. Ao abrir **Gravar com ponto**, o app prepara a voz de cada frase. Isso leva alguns segundos e só acontece uma vez por frase: depois o áudio fica guardado no aparelho e não gasta créditos de novo.

A chave fica só no seu aparelho. Cada roteiro de 1 minuto usa algo como 800 a 1.000 caracteres dos créditos da ElevenLabs.

## Ajustes

- **Voz:** escolha uma voz em português do Brasil. No iPhone, as vozes "Aprimoradas" ou "Premium" soam bem melhor. Para instalar: Ajustes > Acessibilidade > Conteúdo Falado > Vozes > Português (Brasil).
- **Como a voz lê:**
  - **Contínuo (padrão):** a voz lê o roteiro inteiro sem parar. Você começa a falar 1 ou 2 segundos depois dela e vai falando junto.
    - **Quanto você fala atrás da voz** faz o texto da tela trocar junto com você.
    - A voz lê o roteiro inteiro de uma vez, com as pausas naturais da fala.
  - **Frase a frase:** a voz fala uma frase, para e espera você repetir.
- No modo frase a frase, **Velocidade da voz** e **Tempo para você repetir:** aumente o tempo se a próxima frase começar antes de você terminar.
- **Como avançar:** escolha entre automático (o app espera o tempo da frase) e toque na tela.
- **Formato do vídeo:** original, vertical 9:16, horizontal 16:9 ou **os dois no mesmo take**. Também dá para trocar no botão **Formato** da tela da câmera.
  - Os formatos vertical e horizontal são recortes da imagem da câmera. Fique no centro: a linha tracejada mostra a área do outro formato.
  - Com o celular deitado, o horizontal sai em resolução cheia e o vertical sai mais suave. Com o celular em pé, é o contrário.
  - No fim, **Salvar os 2 no Fotos** manda os dois vídeos de uma vez.
- **Mostrar a frase na tela:** ajuda no ensaio, mas deixe desligado na gravação para o olhar ficar na lente.

## O que fica guardado

Os roteiros e as gravações ficam **só no aparelho**, sem servidor e sem conta. Para apagar uma gravação, vá em "Gravações guardadas" no roteiro. Se você apagar os dados do Safari, tudo isso some.

## Limites conhecidos deste MVP

- Sem a chave da ElevenLabs, o iPhone só consegue o ensaio (voz sem câmera).
- A IA não está dentro do app. Por enquanto, você copia o pedido e cola no Claude.
- O app não corta silêncios nem coloca legenda. Faça a edição depois, por exemplo com a skill de edição de vídeo.
- Ainda não foi testado num iPhone de verdade. O navegador de teste não libera a câmera, então a gravação foi testada com uma câmera simulada.
