<p align="center">
  <img src="assets/x7rg-logo.png" alt="Logo oficial x7rG Enterprise" width="90">
</p>

## Site da San Nicolás Reformas, S.L. — Reformas en Vigo y toda Galicia

Site institucional da empresa de reformas **San Nicolás Reformas, S.L.**, com base em Vigo (Espanha) e trabalho em toda a Galiza. HTML, CSS e JavaScript puros, sem build, sem frameworks e sem dependências de npm — três ficheiros de código e uma pasta de imagens.

![Apresentação do site San Nicolás Reformas](assets/tour-casa-poster.jpg)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-online-156d16?style=for-the-badge&logo=github&logoColor=white)

**[Ver site publicado](https://xx7rg.github.io/san-nicolas-reformas/)**

---

## O que o site faz

- **Abertura em vídeo controlada só pelo scroll** — a câmara avança para a casa ao entardecer, entra pela porta e percorre hall, sala e cozinha; rolar para trás inverte o tour. Nada se move sozinho (sem autoplay).
- **Três idiomas completos** — espanhol (principal), português de Portugal e inglês, com troca instantânea de todos os textos, formulário, mensagens, textos legais e metadados. A página está marcada `translate="no"` para o navegador não a traduzir por conta própria.
- **Cinco serviços** — reformas integrais; cozinhas e casas de banho; alvenaria e acabamentos; reabilitação e melhorias de imóveis; serviços específicos de reforma.
- **Galeria editorial** — mosaico assimétrico de 10 fotografias com filtros por categoria (Cozinhas, Casas de banho, Interiores, Em obra) e lightbox com teclado, swipe e contador dentro do filtro.
- **Pedido de orçamento sem servidor** — o formulário valida os campos e monta a mensagem completa, abrindo o WhatsApp ou o email do próprio visitante já preenchidos. Sem cookies, sem analytics, sem base de dados.
- **Responsivo total** — telemóvel, tablet, iPad, computador e ecrãs grandes, incluindo zooms de 80% a 125%; movimento discreto e desligado para quem prefere `prefers-reduced-motion`.
- **SEO** — canonical, Open Graph/Twitter cards, dados estruturados `HomeAndConstructionBusiness` só com dados confirmados, `robots.txt` e `sitemap.xml`.

---

## Estrutura

```
san-nicolas-reformas/
├── index.html            ← arquivo principal: estrutura e conteúdo da página
├── style.css             ← todo o visual (paleta, layout, responsivo, movimento)
├── script.js             ← comportamento + dicionários ES/PT/EN
├── favicon.ico           ← logo geométrica na aba do navegador (16/32/48)
├── robots.txt            ← instruções para motores de busca
├── sitemap.xml           ← mapa do site para motores de busca
├── README.md             ← este ficheiro
└── assets/
    ├── tour-casa.mp4          vídeo do tour da abertura (controlado pelo scroll)
    ├── tour-casa-poster.jpg   imagem de abertura / poster do vídeo / partilha social
    ├── salon-lujo.jpg         serviço Reformas integrales
    ├── cocina-isla.jpg        serviço Reformas de cocinas y baños
    ├── enlucido-pared.jpg     serviço Albañilería y acabados + galeria (Em obra)
    ├── cocina-comedor.jpg     serviço Rehabilitación + fundo da secção de contacto
    ├── pintura-pared.jpg      serviço Servicios específicos + galeria (Em obra)
    ├── bano-lujo.jpg          fotografia da secção Sobre nosotros
    ├── cocina-madera.jpg      galeria — Cozinhas
    ├── cocina-blanca.jpg      galeria — Cozinhas
    ├── bano-ventana.jpg       galeria — Casas de banho
    ├── bano-madera.jpg        galeria — Casas de banho
    ├── bano-detalle.jpg       galeria — Casas de banho
    ├── salon-oscuro.jpg       galeria — Interiores
    ├── hero-salon.jpg         galeria — Interiores
    ├── colocacion-suelo.jpg   galeria — Em obra
    ├── favicon.svg            favicon vetorial (formas geométricas)
    ├── favicon-32.png         favicon 32×32
    ├── favicon-192.png        ícone 192×192 (Android)
    ├── favicon-512.png        ícone 512×512
    ├── apple-touch-icon.png   ícone 180×180 (iPhone/iPad)
    └── x7rg-logo.png          escudo x7rG do crédito no rodapé
```

- **`index.html`** — o arquivo principal. Estrutura completa da página (cabeçalho, abertura em vídeo, serviços, sobre, processo, galeria, contacto/formulário, rodapé e modais legais), metadados SEO/OG, dados estruturados e favicons. Os textos visíveis estão em espanhol e são substituídos pelo `script.js` conforme o idioma escolhido.
- **`style.css`** — todo o visual: paleta em variáveis CSS no topo, layout em grelha com alinhamento rigoroso, responsivo por breakpoints, animações discretas e `prefers-reduced-motion`.
- **`script.js`** — todo o comportamento, sem bibliotecas: dicionários de tradução ES/PT/EN, controlador do vídeo por scroll, filtros e lightbox da galeria, validação e envio do formulário, modais legais, revelações ao scroll e parallax discreto no desktop.
- **`assets/`** — fotografias reais, vídeo do tour, favicons e escudo x7rG, referenciados por caminho relativo.

---

## Mapa de criação

Fluxo completo, do briefing à publicação — e o passo futuro do domínio próprio:

```mermaid
flowchart TD
    A[Briefing da empresa<br/>serviços, contactos confirmados,<br/>Vigo + toda a Galiza] --> B[Direção visual<br/>grafite · areia · marfim · verde-oliva<br/>tipografia editorial, modernidade]
    B --> C[Logo geométrica da empresa<br/>triângulo rosa sobre retângulo azul]
    C --> D[Código puro<br/>index.html + style.css + script.js]
    D --> E[Vídeo do tour<br/>entrada pela porta, só por scroll]
    E --> F[Idiomas ES · PT · EN<br/>revisão profissional frase a frase]
    F --> G[Testes<br/>desktop · telemóvel · tablet · zooms<br/>formulário WhatsApp + email]
    G --> H[Push para main<br/>github.com/xx7rg/san-nicolas-reformas]
    H --> I[GitHub Pages publica<br/>xx7rg.github.io/san-nicolas-reformas]
    I --> J{Domínio próprio<br/>www.san-nicolasreformas.com}
    J -->|pendente: DNS| K[Ligar domínio + trocar<br/>canonical · OG · sitemap · robots]
```

### Mapa da página

Cada secção, por ordem, e onde vive no código:

```mermaid
flowchart TD
    subgraph pagina["index.html — secções por ordem"]
        H[Cabeçalho fixo<br/>logo geométrica · nav · ES PT EN · Presupuesto]
        V[Abertura em vídeo #inicio<br/>hero limpo: nome + frase]
        S1[Franja de serviços<br/>5 botões com ícone]
        S2[Servicios #servicios<br/>5 cartões alinhados em grelha]
        S3[Sobre nosotros #sobre-nosotros<br/>manifesto + 5 argumentos]
        S4[Proceso #proceso<br/>5 etapas]
        S5[Galería #galeria<br/>filtros + mosaico + lightbox]
        S6[Contacto #presupuesto<br/>contactos + formulário]
        R[Rodapé todo escuro<br/>legal + crédito x7rG]
        H --> V --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> R
    end
    CSS[style.css<br/>paleta · grelha · responsivo · movimento] -.-> H
    CSS -.-> V
    CSS -.-> S2
    CSS -.-> S5
    JS[script.js<br/>i18n · vídeo por scroll · galeria · formulário] -.-> V
    JS -.-> S5
    JS -.-> S6
```

| Secção | Âncora | Onde editar |
|---|---|---|
| Cabeçalho | — | `<header>` no `index.html`; textos `nav*`/`ctaQuote` no `script.js` |
| Abertura em vídeo / hero | `#inicio` | `<section class="journey">`; vídeo em `assets/tour-casa.mp4` |
| Franja de serviços | — | `<div class="strip">`; textos `strip1`–`strip5` |
| Serviços | `#servicios` | `<section id="servicios">`; textos `svc1`–`svc5` |
| Sobre nós | `#sobre-nosotros` | `<section class="why-sec">`; textos `about*`/`why*` |
| Processo | `#proceso` | `<section class="process-sec">`; textos `step1`–`step5` |
| Galeria | `#galeria` | `<section class="gallery">`; filtros `data-filter`, itens `data-cat` |
| Contacto / formulário | `#presupuesto` | `<section class="contact">`; textos `form*`/`msg*` |
| Rodapé + legais | — | `<footer>` e `<dialog>` legais; textos `foot*`/`legal*`/`privacy*` |

---

## Fluxo do visitante

```mermaid
flowchart LR
    A[Entra no site] --> B[Rola a página<br/>tour pela casa]
    B --> C[Vê os serviços]
    C --> D[Explora a galeria<br/>filtros e ampliação]
    D --> E[Preenche o formulário<br/>de orçamento]
    E --> F{Como enviar?}
    F -->|WhatsApp| G[Abre wa.me/34649223529<br/>mensagem já escrita]
    F -->|Email| H[Abre o email do visitante<br/>para san.nicolas.sl@gmail.com]
    G --> I[Empresa recebe o pedido<br/>e responde diretamente]
    H --> I
```

### Fluxo do formulário

| Campo | Obrigatório | Validação |
|---|---|---|
| Nome | Sim | não vazio |
| Telefone / WhatsApp | Sim | 9 a 15 dígitos |
| Email | Não | formato válido, se preenchido |
| Localidade | Não | livre |
| Tipo de trabalho | Sim | uma das opções selecionada |
| Descrição do projeto | Sim | não vazia |

1. O visitante preenche e prime **Enviar por WhatsApp** ou **Enviar por email**.
2. Todos os campos são validados; erros aparecem junto a cada campo, no idioma ativo, e o foco vai para o primeiro erro.
3. A mensagem é montada com **todas** as informações (campos opcionais vazios aparecem como `—`, para nada desaparecer) e codificada com `encodeURIComponent`.
4. Abre `https://wa.me/34649223529?text=…` numa nova aba, ou `mailto:san.nicolas.sl@gmail.com?subject=…&body=…` no cliente de email do visitante.
5. **Os dados ficam no formulário** depois de abrir o aplicativo — sem reset — e os botões reativam após o feedback de envio.
6. Não há servidor, cookies, analytics nem armazenamento: nada é guardado pelo site. A única ligação externa é o Google Fonts (tipografia Archivo).

---

## Como editar

1. Clone o repositório e entre na pasta:

   ```
   git clone https://github.com/xx7rg/san-nicolas-reformas.git
   cd san-nicolas-reformas
   ```

2. Abra a pasta no VS Code (**Ficheiro → Abrir Pasta**).
3. Pré-visualize com a extensão **Live Server** (botão direito no `index.html` → *Open with Live Server*). Assim o vídeo por scroll e os idiomas funcionam como no site publicado. Não há build: o que edita é o que é publicado.

### Onde editar o quê

- **Textos** — dicionários `I18N` no topo do `script.js`: três blocos `es:`, `pt:` e `en:`, com **210 chaves cada**. ⚠️ **Paridade obrigatória:** qualquer chave nova ou alterada tem de existir nos três idiomas, senão aparece a chave em bruto no site. O HTML contém os textos em espanhol como base; ao trocar de idioma, o JavaScript substitui tudo o que tem `data-i18n` / `data-i18n-attr`.
- **Visual** — variáveis de paleta no topo do `style.css` (`:root`): `--graphite`, `--olive`, `--sand`, `--ivory`, etc. Mude ali para afetar o site inteiro de uma vez. A tipografia é Archivo (Google Fonts), carregada no `<head>`.
- **Fotografias da galeria** — cada item é um `<div class="gal-item" data-cat="…">` no `index.html`, com `data-title-key` a apontar para a chave do título no dicionário. Categorias: `cocina`, `bano`, `interiores`, `acabados` (rótulo visível «En obra»). Para trocar uma foto, substitua o ficheiro em `assets/` ou o `src` do `<img>`; para adicionar, copie um item inteiro e crie as chaves de título/alt nos três idiomas.
- **Fotografias dos serviços/sobre/contacto** — `<img src="assets/…">` diretamente nas secções correspondentes do `index.html`.
- **Contactos** — telefone/WhatsApp, email e morada aparecem em vários sítios e têm de ficar consistentes: metadados e JSON-LD no `<head>`, secção de contacto, rodapé, modais legais e dicionários no `script.js` (incluindo `wa.me/34649223529` e `mailto:san.nicolas.sl@gmail.com` na lógica do formulário). Procure por `649` e `san.nicolas` nos dois ficheiros para encontrar todos.
- **Favicon** — logo geométrica em `favicon.ico` (raiz) e `assets/favicon.svg` / `favicon-32.png` / `favicon-192.png` / `favicon-512.png` / `apple-touch-icon.png`, ligados no `<head>`.
- **Vídeo do tour** — `assets/tour-casa.mp4` com poster `assets/tour-casa-poster.jpg`. O controlador em `script.js` mapeia o scroll da secção `#inicio` (altura `420vh`) para o tempo do vídeo. **Não mexer sem necessidade** — qualquer vídeo novo tem de manter entrada pela porta, plano contínuo e poster correspondente.

### Publicação

Faça commit e push em `main`. O **GitHub Pages** publica automaticamente a partir dessa branch (pasta raiz) em https://xx7rg.github.io/san-nicolas-reformas/ — sem build, sem CI.

**Domínio próprio (pendente):** `www.san-nicolasreformas.com` ainda não está ligado. Quando se souber quem controla o DNS:

1. No painel DNS do domínio, apontar `www` (CNAME) para `xx7rg.github.io` e o domínio raiz (registos A) para os IPs do GitHub Pages.
2. Em *Settings → Pages* do repositório, definir o domínio personalizado e ativar HTTPS.
3. Trocar o URL base em: `canonical`, `og:url`, `og:image`, `twitter:image` e JSON-LD no `index.html`, linha `Sitemap:` do `robots.txt` e `<loc>` do `sitemap.xml`.

---

## Requisitos

Só um navegador moderno para ver o site e o VS Code (com Live Server, recomendado) para editar. Não precisa de Node, npm, Python nem nenhum framework. A tipografia Archivo e os badges deste README precisam de internet; o resto funciona offline a partir da pasta.

---

## Coisas importantes no código

Decisões do projeto que devem ser respeitadas em qualquer edição:

- **Logo da empresa** — as formas geométricas: triângulo rosa claro `#FDE0E4` sobre retângulo azul claro `#E3F1FC`. Aparecem no cabeçalho, no rodapé e no favicon. Não voltar ao ícone da casa.
- **Hero limpo** — só `REFORMAS EN VIGO · TODA GALICIA`, o nome **SAN NICOLÁS REFORMAS** e a frase *«Transformamos tu vivienda, mejoramos tu día a día»* abaixo do nome. Sem botões, sem endereço, sem telefone e sem texto de serviços no hero.
- **Alinhamento perfeito** — cartões de serviços em grelha rigorosa: topos, alturas e links alinhados por linha (0px de diferença), sem deslocamentos «editoriais». O mesmo vale para o processo e restantes secções.
- **Sem cara de IA, modernidade** — nada de palavras outline gigantes, números nos títulos de secção, réguas decorativas repetidas ou gradientes de template. Linguagem plana, espaço, fotografia forte e tipografia precisa.
- **Sem coordenadas/azimutes** — nenhum `42.24° N · 8.72° O` ou variante em lado nenhum do site.
- **Sem etiquetas de banco de imagens** — proibido escrever «ilustrativo», «inspiração» ou créditos de Pexels/Unsplash no site. As fotografias também **não** são apresentadas como obras da empresa.
- **Não inventar factos** — nada de anos de experiência, garantias, avaliações, clientes, preços, prazos, CIF/NIF ou registo mercantil que não estejam confirmados. Os textos legais usam só dados confirmados.
- **Rodapé todo escuro** — sem faixa branca; ©, Aviso legal, Política de privacidad e o crédito **Diseño y desarrollo: x7rG ENTERPRISE** (escudo + nome linkado a https://github.com/xx7rg) vivem dentro do preto.
- **Português de Portugal, registo formal** — tratamento coerente («Ligue-nos», «preencha»), terminologia de construção PT-PT, sem brasileirismos nem calques do espanhol. Inglês natural, sem tradução literal.
- **Acessibilidade** — alvos de toque ≥ 44px, foco visível, `aria-labels` traduzidos, lightbox e modais com Esc e devolução de foco, `prefers-reduced-motion` desliga animações sem esconder conteúdo.

### Dados confirmados da empresa

| | |
|---|---|
| Nome | San Nicolás Reformas, S.L. |
| Morada | C/ Marqués de Valladares Nº 13, 1º, 36201 Vigo |
| Telefone / WhatsApp | 649 223 529 (+34) |
| Email | san.nicolas.sl@gmail.com |
| Área de trabalho | Base em Vigo, toda a Galiza |

### Pendências

- **Credibilidade comercial** — fotografias de obras realmente executadas, antes/depois verdadeiros do mesmo lugar, depoimentos de clientes com autorização e experiência/especialidades verificáveis: acrescentar apenas quando o cliente disponibilizar material real. Nada inventado entretanto.
- **Domínio próprio** — ligar `www.san-nicolasreformas.com` quando se souber quem controla o DNS (passos acima).
- **Teste em Safari real** — os testes foram feitos em Chromium com viewports de telemóvel; confirmar fluidez do scroll/vídeo e formulário no iPhone real.
- **Dados legais** — CIF/NIF e registo mercantil não estão no site porque não foram confirmados; acrescentar aos modais legais apenas com dados reais da empresa.

---

<p align="center"><strong>© 2026 x7rG ENTERPRISE™</strong> — Todos os direitos reservados.</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rgds"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://www.instagram.com/_7ragnar/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white" alt="Instagram"></a>
</p>
