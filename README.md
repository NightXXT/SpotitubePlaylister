# Playlist Sugestiva

App desktop em JavaScript para sugerir playlists e criar no Spotify somente depois da aprovacao do usuario.

## Como funciona

1. A pessoa descreve a vibe da playlist.
2. O app busca faixas no Spotify usando buscas, perfil musical e regras simples de variedade.
3. A lista aparece para revisar, trocar, remover e reordenar.
4. O app cria a playlist no Spotify quando a pessoa confirma.

## Preparar o Spotify

1. Entre em https://developer.spotify.com/dashboard.
2. Crie um app.
3. Em Redirect URIs, adicione exatamente:

```text
http://127.0.0.1:43887/callback
```

4. Copie o Client ID do app.
5. No Playlist Sugestiva, abra CFG, cole o Client ID e salve.

## Preparar o YouTube

1. Entre no Google Cloud Console.
2. Crie um projeto e ative a YouTube Data API v3.
3. Configure a tela de consentimento OAuth.
4. Crie um Client ID OAuth do tipo aplicativo para computador/desktop.
5. Se o Google pedir redirect URI, use:

```text
http://127.0.0.1:43888/callback
```

6. No Playlist Sugestiva, abra CFG, cole o Google OAuth Client ID e a Chave secreta do cliente, depois salve.

Use o **OAuth Client ID**, nao a **API Key**. API Key costuma comecar com `AIza...` e causa `Erro 401: invalid_client`. O OAuth Client ID normalmente se parece com:

```text
1234567890-abcxyz.apps.googleusercontent.com
```

Para este fluxo do Google/YouTube em aplicativo desktop, a Chave secreta do cliente pode ser exigida na troca do token. Ela fica salva localmente na maquina do usuario. Como o app e desktop, essa chave nao deve ser tratada como segredo forte de servidor.

O recurso de exportacao cria uma playlist no YouTube a partir dos nomes e artistas das faixas do Spotify. Ele nao baixa audio.

## Rodar em desenvolvimento

Instale o Node.js LTS na maquina e rode:

```bash
npm install
npm run dev
```

No Windows, tambem da para abrir o arquivo `iniciar-dev.bat`.

Nao abra `src/renderer/index.html` direto no navegador ou no preview do editor. Essa tela precisa ser aberta pelo Electron, porque o Electron cria a ponte `window.playlistApp` usada para conversar com o Spotify.

## Gerar um arquivo para entregar

Depois de instalar as dependencias:

```bash
npm run build
```

O executavel portatil fica na pasta `dist`.

## Observacoes importantes

- O Spotify usa OAuth com PKCE e nao precisa de Client Secret no programa. O Google/YouTube pode exigir a Chave secreta do cliente para concluir a troca do token em app desktop.
- Em modo Development do Spotify, o app tem limite de usuarios permitidos. Para distribuir para muita gente, sera necessario seguir o processo de quota/app review do Spotify.
- O app abre o navegador para o login e usa `127.0.0.1` apenas como retorno de autorizacao.
