# Game Passa na Prova Teórica — versão externa com trava por código

Pacote pronto para hospedar no **GitHub Pages**. O aluno abre o link, digita o código de acesso recebido no WhatsApp após a compra e joga. Nas próximas visitas, no mesmo navegador, o game abre direto, sem pedir o código de novo.

## O que vem no pacote

- `index.html` — o game completo (1.493 questões oficiais, simulado, galeria) com a tela de trava por código na frente. Os códigos **não** estão em texto claro no arquivo: só os hashes SHA-256 dos 20 códigos do lote 1.
- `assets/placas/` — as 146 imagens das placas.
- Este `README.md`.

## Como publicar no GitHub Pages (passo a passo)

Você já usa o GitHub Pages no site da autoescola, então o caminho é o mesmo:

1. **Crie um repositório novo no GitHub** (por exemplo, `game-passa-na-prova-teorica`). Pode ser público ou privado — o Pages funciona nos dois.
2. **Suba todo o conteúdo desta pasta** (`index.html`, a pasta `assets` e este README) para a raiz do repositório. Dá para arrastar os arquivos direto na página do GitHub (botão "Add file" → "Upload files") ou pelo Git, como você já faz no site da autoescola.
3. **Ative o GitHub Pages:** no repositório, vá em **Settings → Pages**. Em "Build and deployment", deixe **Source: Deploy from a branch**, **Branch: main** e a pasta **/(root)**. Salve.
4. **Aguarde 1 ou 2 minutos** e abra o endereço que o GitHub mostra, algo como `https://seu-usuario.github.io/game-passa-na-prova-teorica/`.
5. **Teste o link no celular:** abra o endereço, confira se aparece a tela pedindo o código, digite um código do lote 1 e veja se o game abre. Depois feche e abra de novo — o game deve abrir direto, sem pedir o código.

## Como vender com os códigos

- A cada venda, pegue o próximo código **livre** da planilha "Códigos de acesso — Game Passa na Prova Teórica", envie ao comprador no WhatsApp e marque na planilha: comprador, data da venda e Status **Usado**.
- Quando os 20 códigos acabarem, peça um novo lote.
- Se um comprador trocar de aparelho, ele usa o mesmo código de novo no aparelho novo — não precisa de código novo.

## Limites honestos da trava (importante ler)

- **A trava impede o acesso de quem não tem código**, mas é uma trava de página estática: não há servidor conferindo nada. Quem souber ler o código da página consegue ver que o banco de questões está embutido no arquivo — isso é normal em qualquer site estático e não muda o uso para o aluno comum.
- **Não há bloqueio de um código em vários aparelhos.** Se um comprador passar o código para outra pessoa, essa pessoa também consegue jogar. O controle de "um código por comprador" é a sua planilha: cada código só deve ser vendido uma vez, e você marca como Usado na venda.
- **O progresso do aluno fica no navegador dele.** Se ele limpar os dados do navegador ou trocar de aparelho, o progresso salvo no aparelho antigo se perde (o código continua valendo).
- **Não dá para cancelar um código depois de vendido** sem gerar um novo pacote com a lista atualizada. Se precisar, é só pedir: gero um novo `index.html` com os códigos restantes.
- O game precisa de internet para carregar as fontes do Google; sem internet, ele abre com a fonte padrão do aparelho, mas continua funcionando.

## Preço

- Game sozinho: **R$ 29,90**
- Pacote game + PDF: **R$ 49,90**
