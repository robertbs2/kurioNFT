# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: visual.spec.ts >> regressão visual >> início @mobile
- Location: e2e/visual.spec.ts:26:3

# Error details

```
Error: expect(page).toHaveScreenshot(expected) failed

  144109 pixels (ratio 0.06 of all image pixels) are different.

  Snapshot: inicio.png

Call log:
  - Expect "toHaveScreenshot(inicio.png)" with timeout 8000ms
    - verifying given screenshot expectation
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - 144109 pixels (ratio 0.06 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - captured a stable screenshot
  - 144109 pixels (ratio 0.06 of all image pixels) are different.

```

# Page snapshot

```yaml
- generic [ref=f1e2]:
  - link "Pular para o conteúdo" [ref=f1e3] [cursor=pointer]:
    - /url: "#conteudo"
  - main [ref=f1e4]:
    - generic [ref=f1e5]:
      - generic [ref=f1e6]:
        - generic [ref=f1e7]:
          - generic [ref=f1e8]: Explorar coleções
          - searchbox "Explorar coleções" [ref=f1e9]
        - button "Abrir filtros" [ref=f1e10]
      - region [ref=f1e12]:
        - generic [ref=f1e13]:
          - paragraph [ref=f1e14]: Bem-vindo à Nyxa
          - heading "Seja dono da cultura digital" [level=1] [ref=f1e15]
          - paragraph [ref=f1e16]: Descubra NFTs selecionados de criadores do mundo todo.
          - link "EXPLORAR" [ref=f1e17] [cursor=pointer]:
            - /url: /#mercado
      - region [ref=f1e20]:
        - heading "Catálogo de NFTs" [level=2] [ref=f1e21]
        - generic [ref=f1e22]:
          - group "Visualização do catálogo" [ref=f1e24]:
            - button "Todos os NFTs" [pressed] [ref=f1e25]
            - button "Novos lançamentos" [ref=f1e26]
            - button "Em alta" [ref=f1e27]
          - status [ref=f1e28]: 48 NFTs encontrados
          - generic [ref=f1e29]:
            - list "48 NFTs" [ref=f1e30]:
              - listitem [ref=f1e31]:
                - article [ref=f1e32]:
                  - generic [ref=f1e33]:
                    - link [aria-hidden] [ref=f1e34] [cursor=pointer]:
                      - /url: /nft/nft-01
                    - 'button "Favoritar Emerald Ape #042" [ref=f1e35]'
                  - heading [level=3] [ref=f1e38]:
                    - 'link "Emerald Ape #042" [ref=f1e39] [cursor=pointer]':
                      - /url: /nft/nft-01
                  - paragraph [ref=f1e40]: 1.19 ETH
              - listitem [ref=f1e41]:
                - article [ref=f1e42]:
                  - generic [ref=f1e43]:
                    - link [aria-hidden] [ref=f1e44] [cursor=pointer]:
                      - /url: /nft/nft-02
                    - 'button "Favoritar Sage Nomad #009" [ref=f1e45]'
                  - heading [level=3] [ref=f1e48]:
                    - 'link "Sage Nomad #009" [ref=f1e49] [cursor=pointer]':
                      - /url: /nft/nft-02
                  - paragraph [ref=f1e50]: 1.69 ETH
              - listitem [ref=f1e51]:
                - article [ref=f1e52]:
                  - generic [ref=f1e53]:
                    - link [aria-hidden] [ref=f1e54] [cursor=pointer]:
                      - /url: /nft/nft-03
                    - 'button "Favoritar Neon Vessel #552" [ref=f1e55]'
                  - heading [level=3] [ref=f1e58]:
                    - 'link "Neon Vessel #552" [ref=f1e59] [cursor=pointer]':
                      - /url: /nft/nft-03
                  - paragraph [ref=f1e60]:
                    - text: 1.99 ETH
                    - generic [ref=f1e61]:
                      - generic [ref=f1e62]: ", antes"
                      - text: 2.29 ETH
              - listitem [ref=f1e63]:
                - article [ref=f1e64]:
                  - generic [ref=f1e65]:
                    - link [aria-hidden] [ref=f1e66] [cursor=pointer]:
                      - /url: /nft/nft-04
                    - generic [ref=f1e67]: RARO
                    - 'button "Favoritar Cosmic Bloom #118" [ref=f1e68]'
                  - heading [level=3] [ref=f1e71]:
                    - 'link "Cosmic Bloom #118" [ref=f1e72] [cursor=pointer]':
                      - /url: /nft/nft-04
                  - paragraph [ref=f1e73]: 1.29 ETH
              - listitem [ref=f1e74]:
                - article [ref=f1e75]:
                  - generic [ref=f1e76]:
                    - link [aria-hidden] [ref=f1e77] [cursor=pointer]:
                      - /url: /nft/nft-05
                    - generic [ref=f1e78]: RARO
                    - 'button "Favoritar Violet Nomad #314" [ref=f1e79]'
                  - heading [level=3] [ref=f1e82]:
                    - 'link "Violet Nomad #314" [ref=f1e83] [cursor=pointer]':
                      - /url: /nft/nft-05
                  - paragraph [ref=f1e84]: 1.39 ETH
              - listitem [ref=f1e85]:
                - article [ref=f1e86]:
                  - generic [ref=f1e87]:
                    - link [aria-hidden] [ref=f1e88] [cursor=pointer]:
                      - /url: /nft/nft-06
                    - generic [ref=f1e89]: RARO
                    - 'button "Favoritar Ivory Baron #088" [ref=f1e90]'
                  - heading [level=3] [ref=f1e93]:
                    - 'link "Ivory Baron #088" [ref=f1e94] [cursor=pointer]':
                      - /url: /nft/nft-06
                  - paragraph [ref=f1e95]: 1.79 ETH
              - listitem [ref=f1e96]:
                - article [ref=f1e97]:
                  - generic [ref=f1e98]:
                    - link [aria-hidden] [ref=f1e99] [cursor=pointer]:
                      - /url: /nft/nft-07
                    - 'button "Favoritar Golden Beat #207" [ref=f1e100]'
                  - heading [level=3] [ref=f1e103]:
                    - 'link "Golden Beat #207" [ref=f1e104] [cursor=pointer]':
                      - /url: /nft/nft-07
                  - paragraph [ref=f1e105]: 0.99 ETH
              - listitem [ref=f1e106]:
                - article [ref=f1e107]:
                  - generic [ref=f1e108]:
                    - link [aria-hidden] [ref=f1e109] [cursor=pointer]:
                      - /url: /nft/nft-08
                    - 'button "Favoritar Golden Frequency #071" [ref=f1e110]'
                  - heading [level=3] [ref=f1e113]:
                    - 'link "Golden Frequency #071" [ref=f1e114] [cursor=pointer]':
                      - /url: /nft/nft-08
                  - paragraph [ref=f1e115]: 0.59 ETH
              - listitem [ref=f1e116]:
                - article [ref=f1e117]:
                  - generic [ref=f1e118]:
                    - link [aria-hidden] [ref=f1e119] [cursor=pointer]:
                      - /url: /nft/nft-09
                    - 'button "Favoritar Golden Signal #160" [ref=f1e120]'
                  - heading [level=3] [ref=f1e123]:
                    - 'link "Golden Signal #160" [ref=f1e124] [cursor=pointer]':
                      - /url: /nft/nft-09
                  - paragraph [ref=f1e125]: 0.39 ETH
            - navigation "Paginação do catálogo" [ref=f1e126]:
              - list [ref=f1e127]:
                - listitem [ref=f1e128]:
                  - link "Página 1" [ref=f1e129] [cursor=pointer]:
                    - /url: /#mercado
                    - text: "1"
                - listitem [ref=f1e130]:
                  - link "Página 2" [ref=f1e131] [cursor=pointer]:
                    - /url: /?page=2#mercado
                    - text: "2"
                - listitem [aria-hidden] [ref=f1e132]: …
                - listitem [ref=f1e133]:
                  - link "Página 6" [ref=f1e134] [cursor=pointer]:
                    - /url: /?page=6#mercado
                    - text: "6"
                - listitem [ref=f1e135]:
                  - link "Próxima página" [ref=f1e136] [cursor=pointer]:
                    - /url: /?page=2#mercado
      - region "Coleções em destaque" [ref=f1e139]:
        - article [ref=f1e140]:
          - generic [ref=f1e141]:
            - heading "Lançamentos gênesis de edição limitada" [level=2] [ref=f1e142]
            - paragraph [ref=f1e143]: Colecione edições escassas diretamente dos criadores antes da revelação pública.
            - link "Explorar" [ref=f1e144] [cursor=pointer]:
              - /url: /?featured=true#mercado
        - article [ref=f1e147]:
          - generic [ref=f1e148]:
            - heading "Arte digital selecionada e muito mais" [level=2] [ref=f1e149]
            - paragraph [ref=f1e150]: Explore novos artistas, coleções verificadas e obras digitais que definem a cultura.
            - link "Explorar" [ref=f1e151] [cursor=pointer]:
              - /url: /?category=%5B%22digital-art%22%5D#mercado
      - region [ref=f1e154]:
        - heading "Diário da Cunhagem" [level=2] [ref=f1e155]
        - paragraph [ref=f1e156]: Histórias, guias e insights para colecionadores sobre o universo da propriedade digital.
        - list [ref=f1e157]:
          - listitem [ref=f1e158]:
            - article [ref=f1e159]:
              - generic [ref=f1e160]:
                - paragraph [ref=f1e161]: 12 de setembro | Leitura de 6 min
                - heading "Como funciona a propriedade de NFTs" [level=3] [ref=f1e162]
                - paragraph [ref=f1e163]: Aprenda a colecionar, negociar e verificar ativos digitais.
                - button "Ler mais sobre Como funciona a propriedade de NFTs →" [ref=f1e164]:
                  - text: Ler mais
                  - generic [ref=f1e165]: sobre Como funciona a propriedade de NFTs
                  - text: →
          - listitem [ref=f1e166]:
            - article [ref=f1e167]:
              - generic [ref=f1e168]:
                - paragraph [ref=f1e169]: 13 de setembro | Leitura de 2 min
                - heading "10 artistas digitais para acompanhar" [level=3] [ref=f1e170]
                - paragraph [ref=f1e171]: Conheça criadores que moldam a cultura digital.
                - button "Ler mais sobre 10 artistas digitais para acompanhar →" [ref=f1e172]:
                  - text: Ler mais
                  - generic [ref=f1e173]: sobre 10 artistas digitais para acompanhar
                  - text: →
          - listitem [ref=f1e174]:
            - article [ref=f1e175]:
              - generic [ref=f1e176]:
                - paragraph [ref=f1e177]: 15 de setembro | Leitura de 3 min
                - heading "Raridade, atributos e procedência" [level=3] [ref=f1e178]
                - paragraph [ref=f1e179]: Entenda raridade, procedência, direitos autorais e utilidade.
                - button "Ler mais sobre Raridade, atributos e procedência →" [ref=f1e180]:
                  - text: Ler mais
                  - generic [ref=f1e181]: sobre Raridade, atributos e procedência
                  - text: →
          - listitem [ref=f1e182]:
            - article [ref=f1e183]:
              - generic [ref=f1e184]:
                - paragraph [ref=f1e185]: 15 de setembro | Leitura de 2 min
                - heading "Como proteger sua carteira" [level=3] [ref=f1e186]
                - paragraph [ref=f1e187]: Proteja seus ativos e sua identidade.
                - button "Ler mais sobre Como proteger sua carteira →" [ref=f1e188]:
                  - text: Ler mais
                  - generic [ref=f1e189]: sobre Como proteger sua carteira
                  - text: →
  - contentinfo [ref=f1e190]:
    - generic [ref=f1e191]:
      - generic [ref=f1e192]:
        - generic [ref=f1e193]:
          - generic [ref=f1e194]:
            - generic [aria-hidden] [ref=f1e195]: W
            - heading "Segurança da carteira" [level=2] [ref=f1e196]
            - paragraph [ref=f1e197]: Proteja sua carteira e colecione arte digital verificada com confiança.
          - generic [ref=f1e198]:
            - generic [aria-hidden] [ref=f1e199]: C
            - heading "Criadores em destaque" [level=2] [ref=f1e200]
            - paragraph [ref=f1e201]: Conheça artistas, estúdios e comunidades que moldam a cultura digital na rede.
          - generic [ref=f1e202]:
            - generic [aria-hidden] [ref=f1e203]: D
            - heading "Alertas de lançamentos" [level=2] [ref=f1e204]
            - paragraph [ref=f1e205]: Receba calendários de cunhagem, novidades de listas de acesso e análises do mercado.
          - generic [ref=f1e206]:
            - heading "Antecipe-se ao próximo lançamento" [level=2] [ref=f1e207]
            - generic [ref=f1e208]: Seu e-mail
            - generic [ref=f1e209]:
              - textbox "Seu e-mail" [ref=f1e210]:
                - /placeholder: digite seu e-mail...
              - button "Enviar" [ref=f1e211]
            - paragraph [ref=f1e212]: Receba lançamentos selecionados, histórias de criadores e novidades do mercado.
        - generic [ref=f1e213]:
          - generic [ref=f1e214]: NYXA
          - generic [ref=f1e215]: Feito para colecionadores, criadores e cultura
          - link "contato@email.com" [ref=f1e216] [cursor=pointer]:
            - /url: mailto:contato@email.com
          - link "+55 11 4002 8922" [ref=f1e217] [cursor=pointer]:
            - /url: tel:+551140028922
        - generic [ref=f1e218]:
          - navigation [ref=f1e219]:
            - heading "Meu perfil" [level=2] [ref=f1e220]
            - list [ref=f1e221]:
              - listitem [ref=f1e222]:
                - link "Meu perfil" [ref=f1e223] [cursor=pointer]:
                  - /url: /profile
              - listitem [ref=f1e224]:
                - link "Carteiras" [ref=f1e225] [cursor=pointer]:
                  - /url: /wallets
              - listitem [ref=f1e226]:
                - button "Atividade" [ref=f1e227]
              - listitem [ref=f1e228]:
                - button "Estúdio do criador" [ref=f1e229]
              - listitem [ref=f1e230]:
                - link "Carrinho" [ref=f1e231] [cursor=pointer]:
                  - /url: /cart
          - navigation [ref=f1e232]:
            - heading "Central de ajuda" [level=2] [ref=f1e233]
            - list [ref=f1e234]:
              - listitem [ref=f1e235]:
                - button "Central de ajuda" [ref=f1e236]
              - listitem [ref=f1e237]:
                - button "Como comprar NFTs" [ref=f1e238]
              - listitem [ref=f1e239]:
                - button "Carteira e segurança" [ref=f1e240]
              - listitem [ref=f1e241]:
                - button "Política do mercado" [ref=f1e242]
              - listitem [ref=f1e243]:
                - button "Denunciar item" [ref=f1e244]
          - navigation [ref=f1e245]:
            - heading "Coleções" [level=2] [ref=f1e246]
            - list [ref=f1e247]:
              - listitem [ref=f1e248]:
                - link "Arte digital" [ref=f1e249] [cursor=pointer]:
                  - /url: /?category=%5B%22digital-art%22%5D#mercado
              - listitem [ref=f1e250]:
                - link "Fotografia" [ref=f1e251] [cursor=pointer]:
                  - /url: /?category=%5B%22photography%22%5D#mercado
              - listitem [ref=f1e252]:
                - link "Música" [ref=f1e253] [cursor=pointer]:
                  - /url: /?category=%5B%22music%22%5D#mercado
              - listitem [ref=f1e254]:
                - link "Arte 3D" [ref=f1e255] [cursor=pointer]:
                  - /url: /?category=%5B%223d%22%5D#mercado
              - listitem [ref=f1e256]:
                - link "Utilidade" [ref=f1e257] [cursor=pointer]:
                  - /url: /?category=%5B%22utility%22%5D#mercado
          - generic [ref=f1e258]:
            - heading "Redes sociais" [level=2] [ref=f1e259]
            - generic [ref=f1e260]:
              - button "Facebook" [ref=f1e261]
              - button "Instagram" [ref=f1e264]
              - button "Twitter" [ref=f1e267]
              - button "LinkedIn" [ref=f1e270]
              - button "YouTube" [ref=f1e273]
            - heading "Carteiras compatíveis" [level=2] [ref=f1e276]
            - generic [ref=f1e277]:
              - text: METAMASK
              - generic [aria-hidden] [ref=f1e278]: •
              - text: WALLETCONNECT
              - generic [aria-hidden] [ref=f1e279]: •
              - text: COINBASE
      - paragraph [ref=f1e280]: © 2026 Nyxa. Propriedade digital para todos.
  - navigation "Principal" [ref=f1e281]:
    - list [ref=f1e282]:
      - listitem [ref=f1e283]:
        - link "Início" [ref=f1e284] [cursor=pointer]:
          - /url: /
      - listitem [ref=f1e288]:
        - link "Favoritos" [ref=f1e289] [cursor=pointer]:
          - /url: /profile#favoritos
      - listitem [ref=f1e292]:
        - button "Ler QR Code" [ref=f1e293]
      - listitem [ref=f1e299]:
        - link "Carrinho, 0 itens" [ref=f1e300] [cursor=pointer]:
          - /url: /cart
      - listitem [ref=f1e306]:
        - link "Perfil" [ref=f1e307] [cursor=pointer]:
          - /url: /profile
  - region "Notifications alt+T"
```

# Test source

```ts
  1  | import { test, expect, type Page } from '@playwright/test'
  2  | import { addFromDetail, loginAt, start } from './helpers'
  3  | 
  4  | /**
  5  |  * Regressão visual com dados estáveis (seed determinístico, cenário default).
  6  |  * Baselines em e2e/__screenshots__. Para atualizar: npm run test:e2e -- --update-snapshots
  7  |  * (o antialiasing de fontes varia entre sistemas; gere as baselines no mesmo SO do CI).
  8  |  */
  9  | async function settle(page: Page) {
  10 |   await page.evaluate(() => document.fonts.ready)
  11 |   await page.waitForLoadState('networkidle')
  12 |   // Toasts não fazem parte da tela
  13 |   await page.evaluate(() => document.querySelectorAll('[data-sonner-toaster]').forEach((t) => t.remove()))
  14 |   // Carrega as imagens lazy antes do print de página inteira
  15 |   await page.evaluate(async () => {
  16 |     for (let y = 0; y < document.body.scrollHeight; y += 700) {
  17 |       window.scrollTo(0, y)
  18 |       await new Promise((r) => setTimeout(r, 30))
  19 |     }
  20 |     window.scrollTo(0, 0)
  21 |   })
  22 |   await page.waitForTimeout(300)
  23 | }
  24 | 
  25 | test.describe('regressão visual', () => {
  26 |   test('início @mobile', async ({ page }) => {
  27 |     await start(page)
  28 |     await expect(page.locator('#mercado article h3').first()).toHaveText('Emerald Ape #042')
  29 |     await settle(page)
> 30 |     await expect(page).toHaveScreenshot('inicio.png', { fullPage: true })
     |                        ^ Error: expect(page).toHaveScreenshot(expected) failed
  31 |   })
  32 | 
  33 |   test('detalhe @mobile', async ({ page }) => {
  34 |     await start(page, { path: '/nft/nft-01' })
  35 |     await expect(page.getByRole('heading', { level: 1 })).toHaveText('Emerald Ape #042')
  36 |     await expect(page.getByRole('heading', { name: 'Mais desta coleção' })).toBeVisible()
  37 |     await settle(page)
  38 |     await expect(page).toHaveScreenshot('detalhe.png', { fullPage: true })
  39 |   })
  40 | 
  41 |   test('carrinho @mobile', async ({ page }) => {
  42 |     await start(page)
  43 |     await addFromDetail(page, 'nft-01', 2)
  44 |     await addFromDetail(page, 'nft-05')
  45 |     await page.goto('/cart')
  46 |     await expect(page.locator('dd[aria-live="polite"]:visible')).toHaveText('3.786 ETH')
  47 |     await settle(page)
  48 |     await expect(page).toHaveScreenshot('carrinho.png', { fullPage: true })
  49 |   })
  50 | 
  51 |   test('pagamento @mobile', async ({ page }) => {
  52 |     await start(page)
  53 |     await loginAt(page, 'ana')
  54 |     await addFromDetail(page, 'nft-01', 2)
  55 |     await page.goto('/checkout')
  56 |     await expect(page.getByRole('radio', { name: /Principal/ })).toBeVisible()
  57 |     await expect(page.locator('dd[aria-live="polite"]:visible')).toHaveText('2.396 ETH')
  58 |     await settle(page)
  59 |     await expect(page).toHaveScreenshot('pagamento.png', { fullPage: true })
  60 |   })
  61 | })
  62 | 
```