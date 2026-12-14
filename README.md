# Portfólio — João Pinheiro

Site pessoal (PT/EN) com bio, currículo, vídeos do YouTube e contactos.

## Publicar no GitHub Pages

1. Crie uma conta em github.com (o nome de utilizador vai para o endereço do site).
2. Clique em **New repository** e dê o nome `SEUUSUARIO.github.io` (exatamente o seu nome de utilizador + `.github.io`). Deixe-o **Public**.
3. Na página do repositório, clique em **Add file → Upload files**, arraste `index.html` (e a pasta `img`, se existir) e clique em **Commit changes**.
4. Vá a **Settings → Pages** e confirme que a fonte é **Deploy from a branch**, branch `main`, pasta `/ (root)`.
5. Em 1–2 minutos o site fica em `https://SEUUSUARIO.github.io`.

Para atualizar: faça upload do novo `index.html` por cima do antigo.

## Fotos

As fotos estão na pasta `img` (`hero.jpg` = estúdio, `foto.jpg` = retrato). Suba a pasta `img` junto com o `index.html`.

## Onde mudar o conteúdo

- Textos PT/EN: objeto `i18n` no fim do `index.html`.
- Vídeos: lista `videos` (ID do YouTube + título).
- Cores: variáveis no topo do `<style>` (`--teal`, `--yellow`…).
