# Portfólio — Letícia Daniele

Site de um arquivo só (`index.html`), sem instalar nada.

## Estrutura do repositório

```
index.html        ← o site (este nome é obrigatório para o GitHub Pages)
README.md         ← este guia
images/           ← suas artes (jpg, png, webp, gif)
videos/           ← suas animações em MP4
```

## 1. Publicar no GitHub

1. No GitHub, crie um repositório (por exemplo `portfolio`).
2. Clique em **Add file → Upload files**, arraste `index.html` e `README.md` e confirme (**Commit changes**).
3. Vá em **Settings → Pages**, em *Build and deployment* escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e salve.
4. Em alguns minutos o site fica em `https://SEU-USUARIO.github.io/portfolio/`.

## 2. Colocar imagens e vídeos

1. No repositório, clique em **Add file → Upload files** e arraste suas imagens.
   Para criar as pastas, use **Add file → Create new file** e digite `images/` (ou `videos/`) no nome do arquivo; ou envie os arquivos já dentro das pastas, arrastando a pasta inteira.
2. Abra `index.html`, clique no lápis (**Edit**) e procure por `PROJETOS`. Para cada arte, preencha:

```js
{ src: "images/arte-01.jpg", video: null, youtube: null,
  titulo: "Nome da arte", categoria: "Ilustração",
  descricao: "Conte sobre a arte." },
```

- **Animação em vídeo:** `src: "images/capa-01.jpg", video: "videos/animacao-01.mp4"`
- **Vídeo do YouTube (recomendado para vídeos grandes):** `youtube: "https://youtu.be/CODIGO"` (a capa vem do YouTube se `src` for `null`)
- **Animação em GIF:** coloque o `.gif` em `src` e deixe `video: null`
- **Botão com link externo (YouTube, Instagram, Behance, ArtStation...):** `link: "https://..."`. Aparece um botão no modal da arte, que abre em outra aba. O texto é automático ("Ver no YouTube"...) ou escolha o seu com `linkTexto: "Ver o projeto completo"`. Só aceita endereços que começam com `http://` ou `https://`.
- **Nova arte:** copie um bloco `{ ... }` inteiro e cole na lista (não esqueça a vírgula entre os blocos)
- **Categorias:** `Ilustração`, `Personagens`, `Animação`. Se escrever uma nova, uma nova aba aparece sozinha.

3. Clique em **Commit changes**. O site atualiza em 1–2 minutos.

## 3. Links de contato

No começo do `<script>`, no bloco `CONTATO`, troque LinkedIn, e-mail, WhatsApp (`55` + DDD + número, só números) e YouTube. Deixe `""` para esconder um ícone.

## Cuidados importantes

- O GitHub **diferencia maiúsculas de minúsculas**: `Arte-01.JPG` e `arte-01.jpg` são arquivos diferentes. Escreva o caminho exatamente como o arquivo se chama. Evite acentos e espaços (`arte-01.jpg`).
- Se um arquivo não for encontrado, a arte mostra um aviso com o caminho errado.
- Upload pelo navegador: até **25 MB por arquivo**. O GitHub recusa arquivos acima de **100 MB**. Para vídeos grandes, use o campo `youtube`.
- Vídeos: use **MP4 (H.264)**. Outros formatos podem não tocar em todos os navegadores.
- Prefira imagens de até 2000 px de largura e menos de 1 MB cada, para o site carregar rápido.
- Vídeos do YouTube só aparecem no endereço publicado (https), não ao abrir o arquivo direto do computador.
