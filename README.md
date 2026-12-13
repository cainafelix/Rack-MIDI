# Rack MIDI

Reprodutor de instrumentos virtuais no navegador, sem instalação e sem servidor.

## O que faz
- Toca com controlador MIDI (notas, velocity, pedal de sustain, pitch bend, modulação, volume e troca de programa)
- 5 sintetizadores internos
- Abre SoundFonts `.sf2` e samples de áudio (`.wav`, `.mp3`, `.ogg`)
- Teclado na tela e pelo teclado do computador

## Publicar no GitHub Pages
1. Crie um repositório público no GitHub (por exemplo, `rack-midi`).
2. Em **Add file > Upload files**, envie o `index.html` e este `README.md`, e confirme em **Commit changes**.
3. Vá em **Settings > Pages**. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em alguns minutos o site estará em `https://SEU-USUARIO.github.io/rack-midi/`.

## Uso
Ligue o controlador no USB, abra o site no Chrome ou Edge, clique em **Conectar MIDI** e permita o acesso.

Para samples, coloque a nota no nome do arquivo (`piano_C4.wav`, `piano_F#3.wav`). Sem nota no nome, o arquivo é tratado como C4.

## Limitações
- Plugins VST/VST3/AU não rodam em navegadores.
- `.sf3` (samples comprimidos) não é suportado.
- O leitor de `.sf2` é simplificado: não aplica moduladores nem envelopes de filtro, então alguns timbres soam um pouco diferentes do original.
- Os arquivos que você abre ficam só no seu navegador, nada é enviado para a internet.
