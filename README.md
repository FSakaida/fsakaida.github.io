# Portfólio — Filipe Sakaida

Página estática em HTML e CSS, sem JavaScript, bibliotecas ou instalação de dependências.

## Visualizar

Abra `index.html` no navegador. Mantenha `style.css` na mesma pasta.

## Publicar no GitHub Pages

1. Entre na conta **FSakaida** no GitHub.
2. Crie um repositório público chamado **fsakaida.github.io**. Se já existir, use o existente e revise os arquivos antes de substituí-los.
3. Em **Add file → Upload files**, envie `index.html` e `style.css` diretamente para a raiz do repositório (sem a pasta `portfolio`). Confirme em **Commit changes**.
4. Entre em **Settings → Pages**.
5. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
6. Escolha a branch **main**, a pasta **/ (root)** e clique em **Save**.
7. Aguarde a publicação. O endereço será https://fsakaida.github.io/ . O processo pode levar até 10 minutos.

Documentação: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Adicionar projetos

Em `index.html`, procure os blocos `<article class="project-card">`. Cada um representa um espaço reservado. Troque o título dentro de `<h3>`, a descrição em `<p>` e o status “Em breve”. Substitua o elemento com a classe `card-footer` por um link real, por exemplo:

```html
<a class="card-footer" href="https://github.com/FSakaida/NOME-DO-REPOSITORIO">Ver código →</a>
```

Substitua `NOME-DO-REPOSITORIO` pelo nome correto. Para acrescentar outro cartão, copie um bloco `<article>` inteiro e dê ao título um `id` único, atualizando também seu `aria-labelledby`.

## Entender e personalizar

- `index.html`: conteúdo e estrutura. `header` é o cabeçalho; `nav`, a navegação; `main`, o conteúdo principal; `section`, cada seção; `article`, cada projeto; e `footer`, o rodapé.
- `style.css`: cores, fontes, espaçamentos e adaptação ao celular. As cores principais estão no bloco `:root`. As regras `@media` ajustam a página a telas menores.
- Links como `href="#projetos"` levam ao elemento com `id="projetos"` na própria página.

Nenhum repositório atual é destacado; os três cartões são espaços reservados para trabalhos futuros.
