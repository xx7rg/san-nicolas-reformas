# San Nicolás Reformas — site

Site institucional estático da San Nicolás Reformas, S.L. (Vigo, atendimento em toda a Galiza).
Idioma principal: espanhol, com português e inglês no seletor ES | PT | EN.

## Estrutura

```
index.html      página principal (conteúdo, textos e SEO/JSON-LD)
style.css       estilos (visual grafite / areia / marfim / verde-oliva)
script.js       idiomas ES/PT/EN, menu, galeria e formulário de orçamento
assets/         fotografias reais + vídeo do tour da abertura (tour-casa.mp4) e poster
robots.txt      instruções para motores de busca
sitemap.xml     mapa do site para motores de busca
README.md       este ficheiro
```

Contactos no site: telefone/WhatsApp 649 223 529 · san.nicolas.sl@gmail.com ·
C/ Marqués de Valladares Nº 13, 1º, 36201 Vigo.

## Abrir no computador / VS Code

1. Extraia o ZIP para uma pasta, por exemplo `san-nicolas-reformas`.
2. No VS Code: **File → Open Folder…** e escolha essa pasta.
3. Para ver o site, abra o `index.html` diretamente no navegador (duplo clique).
   Não precisa de servidor: os caminhos de `style.css`, `script.js` e `assets/` são relativos.
   Se tiver a extensão **Live Server**, pode usá-la para recarregar ao editar.
4. A fonte (Archivo, Google Fonts) carrega da internet; sem internet o site usa a fonte do sistema e continua a funcionar.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `san-nicolas-reformas`).
2. Envie para a raiz do repositório o **conteúdo** desta pasta — `index.html`, `style.css`,
   `script.js`, `assets/` e `README.md` (não envie a pasta dentro de outra pasta).
3. No repositório: **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, pasta `/ (root)`. Guarde.
4. Ao fim de alguns minutos o GitHub mostra o endereço `https://<utilizador>.github.io/<repositorio>/`.

## Ligar o domínio www.san-nicolasreformas.com (depois)

Faça isto só quando tiver acesso ao painel onde o domínio está registado:

1. Em **Settings → Pages → Custom domain**, escreva `www.san-nicolasreformas.com` e guarde.
   O GitHub cria automaticamente um ficheiro `CNAME` no repositório.
2. No painel DNS do domínio, crie um registo **CNAME** para `www` a apontar para
   `<utilizador>.github.io` (sem `https://` e sem o nome do repositório).
3. Aguarde a propagação do DNS e, em **Settings → Pages**, ative **Enforce HTTPS**
   quando essa opção ficar disponível.

Até o DNS estar configurado, o domínio atual continua como está — publicar no
GitHub Pages não o altera.

## Notas

- As fotografias da galeria são reais. Para usar fotos de obras verdadeiras,
  substitua os ficheiros em `assets/` mantendo os mesmos nomes, ou atualize os
  caminhos no `index.html`.
- A abertura é um vídeo (casa ao entardecer, entrada pela porta e tour pelo
  interior) controlado apenas pelo scroll: rolar avança, rolar para trás
  inverte. Para o scrubbing funcionar bem localmente, use o Live Server ou outro servidor
  com suporte a pedidos Range; abrir o ficheiro diretamente pode limitar
  os saltos do vídeo em alguns navegadores.
- O formulário de orçamento prepara a mensagem para WhatsApp/email; não há
  servidor nem base de dados por trás do site.

## SEO e domínio

- Canonical, Open Graph e JSON-LD apontam para o endereço atual
  `https://xx7rg.github.io/san-nicolas-reformas/`, porque o domínio próprio
  ainda não responde.
- Quando `www.san-nicolasreformas.com` estiver ligado e com HTTPS ativo,
  trocar esse endereço pelo domínio próprio em: `index.html` (canonical,
  og:url, og:image, twitter:image e JSON-LD), `robots.txt` e `sitemap.xml`.
