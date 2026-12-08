# Guia de rotações do MTC

Guia em português com 341 fichas organizadas nas seis classes. Escolha a classe para ver a grade de miniaturas. Toque no retrato para abrir a rotação. Fechar retorna à grade. O campo de busca aceita nomes em português e inglês. O guia contém 340 rotações e uma ficha pendente de confirmação (Magik Stellar-Forged).

## Publicar pelo GitHub

1. Extraia o ZIP.
2. Crie um repositório público e envie todos os arquivos extraídos para a raiz pelo menu **Add file → Upload files**. Confirme em **Commit changes**.
3. Em **Settings → Pages**, selecione **Deploy from a branch**, branch **main**, pasta **/ (root)** e clique em **Save**. Se o repositório usar outro nome de branch, selecione a branch que recebeu os arquivos.
4. Quando a publicação terminar, abra **Visit site** nessa mesma tela. Salve esse endereço no telefone. O endereço padrão de um projeto é https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/.
5. Para testar no computador antes da publicação, abra index.html mantendo retratos.css na mesma pasta.

## Atualizar uma rotação

Abra index.html no GitHub. Clique no lápis para editar, localize o nome do campeão no atributo data-name e altere os passos entre as tags <li> e </li> daquela ficha. Cada passo ocupa uma linha. Salve em **Commit changes**. O GitHub Pages publicará a atualização no mesmo endereço.

## Adicionar uma ficha

Copie o bloco de um campeão, de <details> até </details>, dentro da seção da classe desejada. Atualize o nome visível, os nomes de busca, as iniciais, o retrato, os passos e o link da fonte. O filtro recalcula os totais quando a página abre. Atualize também a contagem no cabeçalho da classe para quem navegar sem JavaScript.

## Retratos

O arquivo retratos.css contém 337 retratos em WebP incorporados. Ele fica junto do index.html e pode ser enviado de uma só vez. Três fichas usam imagens online com uma segunda fonte caso a primeira falhe: Doutor Destino (Doomsday), Doutor Destino (Stellar Forged) e Senhor das Estrelas (Kitty Pryde). A ficha de Magik (Stellar Forged) usa iniciais até que um retrato específico esteja disponível.

Para adicionar ou substituir uma imagem, envie por exemplo fotos/meu-campeao.webp e use este trecho no summary da ficha, no lugar do span de retrato anterior:

```html
<span class="portrait" aria-hidden="true">MC<img alt="" src="./fotos/meu-campeao.webp"></span>
```

## Créditos

- Rotas de ataque e guias individuais: https://mcocchampguides.com/
- Anúncios do jogo: https://playcontestofchampions.com/
- Símbolos das classes: https://github.com/simstre/mcocdle
- Coleções de retratos: https://github.com/tibianito/mcocpro-assets e https://github.com/ikerfichaje/mcoc-personajes
- Retratos alternativos: Marvel Contest of Champions Wiki, conforme índice https://github.com/swiksie/mcoc-champion-lookup
- Documentação do GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

Guia de fã. Personagens e ilustrações pertencem aos respectivos titulares.

## Golpes e equipamentos

Cada ficha traz a sequência de entrada, a relíquia indicada e os focos para ataque e defesa quando existe versão 7★. Edite os passos em execution e as recomendações em gear dentro da ficha. Os ícones dos focos são os do jogo, obtidos no MCOCHUB. As artes das relíquias de combate e das famílias de atributos vêm do MCOC Vault. Ambos estão incorporados no HTML. Os nomes descritivos das variantes foram traduzidos para português. O nome identifica a opção do jogo. As escolhas podem variar por confronto.

## Abertura e atalho do celular

O banner acompanha o HTML. Na raiz do site, mantenha também manifest.webmanifest e os três arquivos icone-mtc em PNG. No iPhone, abra o endereço publicado no Safari e use Compartilhar → Adicionar à Tela de Início. O atalho se chama Guia MTC. No Chrome para Android, use o menu do navegador para adicionar à tela inicial. A instalação de um atalho não garante navegação offline. Arte de abertura e retrato do Doutor Destino: tibianito/mcocpro-assets.
