# Jogo Secreto

Um jogo simples em HTML/CSS/JavaScript onde o jogador tenta adivinhar ou interagir com elementos do jogo.

> Projeto estático: não depende de backend. Basta abrir em um navegador moderno.

## Visão geral

- Arquivos principais:
  - `index.html` — página principal do jogo (entrada). 
  - `app.js` — lógica principal do jogo (na raiz). 
  - `style.css` — estilos principais (na raiz).
  - `JS Game.html` — outra versão/variante do jogo (inclui uma pasta `JS Game_files/`).
  - `img/` — imagens usadas pelo jogo (ex.: `bg.png`, `code.png`, `ia.png`, `Ruido.png`).
  - `JS Game_files/` — arquivos gerados/agrupados para a variante `JS Game.html`.

## Como executar (modo rápido)

Opção 1 — abrir diretamente no navegador

- Navegue até a pasta do projeto e abra `index.html` (clique duas vezes ou use `Abrir com > Navegador`).

Opção 2 — servir localmente (recomendado em alguns navegadores para evitar problemas de CORS)

- Com Python instalado (Windows PowerShell):

```powershell
cd "c:\Users\aika-\Downloads\JogoSecreto-main\JogoSecreto-main"
python -m http.server 8000
```

- Depois abra `http://localhost:8000/` no navegador.

Opção 3 — usar a extensão Live Server do VS Code

- Abra a pasta no VS Code e clique em `Go Live` (ou instale a extensão Live Server). Isso serve o projeto automaticamente.

## Requisitos

- Navegador moderno (Chrome, Edge, Firefox, Safari). 
- Não há dependências de terceiros — projeto é estático (HTML/CSS/JS).

## Estrutura do projeto

```
/ (raiz)
├─ index.html
├─ app.js
├─ style.css
├─ JS Game.html
├─ JS Game_files/   # arquivos da variante
├─ img/             # imagens utilizadas
└─ README.md        # (este arquivo)
```

## Notas de desenvolvimento

- O arquivo `app.js` na raiz contém a lógica principal do jogo. Se fizer alterações em JavaScript, atualize o navegador para ver.
- Se você editar caminhos de imagens ou nomes de arquivos, verifique se as referências em `index.html` e em `style.css` estão corretas.

## Possíveis melhorias (sugestões)

- Adicionar um arquivo `LICENSE` (ex.: MIT) se desejar permitir uso/redistribuição clara do projeto.
- Incluir um `CHANGELOG.md` para acompanhar versões/alterações.
- Tornar o jogo responsivo (melhor suporte a mobile/tablet).
- Adicionar testes automatizados simples ou linter (ESLint) se for evoluir para um projeto maior.

## Solução de problemas

- Imagens não aparecem: verifique se os arquivos estão em `img/` e se os caminhos usados no HTML/CSS estão corretos.
- O jogo não carrega recursos ao abrir o HTML diretamente: rode um servidor local (veja a seção "Como executar").
- Erros no console: abra as ferramentas de desenvolvedor (`F12`) e verifique o console para mensagens do `app.js`.

## Contribuição

- Sinta-se à vontade para abrir issues ou enviar pull requests.
- Para pequenas correções, atualize o código, teste abrindo `index.html` (ou usando `http.server`) e envie o PR.

## Autor
- Projeto desenvolvido para fins educacionais, baseado em estudo de caso por Ramon Oliveira.
