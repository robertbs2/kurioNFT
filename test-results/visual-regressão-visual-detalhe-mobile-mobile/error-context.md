# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: visual.spec.ts >> regressão visual >> detalhe @mobile
- Location: e2e/visual.spec.ts:33:3

# Error details

```
Error: expect(page).toHaveScreenshot(expected) failed

  Expected an image 412px by 3517px, received 412px by 3537px. 43842 pixels (ratio 0.04 of all image pixels) are different.

  Snapshot: detalhe.png

Call log:
  - Expect "toHaveScreenshot(detalhe.png)" with timeout 8000ms
    - verifying given screenshot expectation
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - Expected an image 412px by 3517px, received 412px by 3537px. 43842 pixels (ratio 0.04 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - captured a stable screenshot
  - Expected an image 412px by 3517px, received 412px by 3537px. 43842 pixels (ratio 0.04 of all image pixels) are different.

```

# Page snapshot

```yaml
- generic [ref=f1e2]:
  - link "Pular para o conteúdo" [ref=f1e3] [cursor=pointer]:
    - /url: "#conteudo"
  - main [ref=f1e4]:
    - generic [ref=f1e5]:
      - generic [ref=f1e6]:
        - button "Voltar" [ref=f1e7]
        - button "Favoritar" [ref=f1e10]
      - generic [ref=f1e13]:
        - generic [ref=f1e14]:
          - list "Imagens do NFT" [ref=f1e15]:
            - listitem [ref=f1e16]:
              - button "Ver imagem 1 de 4" [pressed] [ref=f1e17]
            - listitem [ref=f1e18]:
              - button "Ver imagem 2 de 4" [ref=f1e19]
            - listitem [ref=f1e20]:
              - button "Ver imagem 3 de 4" [ref=f1e21]
            - listitem [ref=f1e22]:
              - button "Ver imagem 4 de 4" [ref=f1e23]
          - generic [ref=f1e24]:
            - 'img "Emerald Ape #042: ilustração da coleção Nyxa Apes" [ref=f1e25]'
            - button "Ampliar imagem" [ref=f1e26]
        - generic [ref=f1e30]:
          - generic [ref=f1e31]:
            - 'heading "Emerald Ape #042" [level=1] [ref=f1e32]'
            - generic [ref=f1e33]:
              - generic [ref=f1e36]: "4.2"
              - generic [ref=f1e37]: (17)
              - generic [ref=f1e38]: avaliação média, 17 avaliações
          - paragraph [ref=f1e39]: Um colecionável digital finalizado à mão da coleção Nyxa Apes, verificado na rede, com arte desbloqueável e acesso para colecionadores.
          - group "Edição:" [ref=f1e40]:
            - radiogroup "Edição" [ref=f1e42]:
              - radio "1/1" [ref=f1e43]
              - radio "1/10" [ref=f1e44]
              - radio "1/50" [ref=f1e45]
              - radio "Aberta" [checked] [ref=f1e46]
          - paragraph [ref=f1e47]: 397 de 500 disponíveis · máx. 10 por pedido
          - generic [ref=f1e48]:
            - generic [ref=f1e49]:
              - term [ref=f1e50]: "ID do token:"
              - definition [ref=f1e51]: "#0042"
            - generic [ref=f1e52]:
              - term [ref=f1e53]: "Coleção:"
              - definition [ref=f1e54]: Nyxa Apes
            - generic [ref=f1e55]:
              - term [ref=f1e56]: "Atributos:"
              - definition [ref=f1e57]: Óculos, Esmeralda, Comum
      - region [ref=f1e58]:
        - heading "Mais desta coleção" [level=2] [ref=f1e59]
        - list [ref=f1e60]:
          - listitem [ref=f1e61]:
            - article [ref=f1e62]:
              - generic [ref=f1e63]:
                - link [aria-hidden] [ref=f1e64] [cursor=pointer]:
                  - /url: /nft/nft-02
                - 'button "Favoritar Sage Nomad #009" [ref=f1e65]'
              - heading [level=3] [ref=f1e68]:
                - 'link "Sage Nomad #009" [ref=f1e69] [cursor=pointer]':
                  - /url: /nft/nft-02
              - paragraph [ref=f1e70]: 1.69 ETH
          - listitem [ref=f1e71]:
            - article [ref=f1e72]:
              - generic [ref=f1e73]:
                - link [aria-hidden] [ref=f1e74] [cursor=pointer]:
                  - /url: /nft/nft-09
                - 'button "Favoritar Golden Signal #160" [ref=f1e75]'
              - heading [level=3] [ref=f1e78]:
                - 'link "Golden Signal #160" [ref=f1e79] [cursor=pointer]':
                  - /url: /nft/nft-09
              - paragraph [ref=f1e80]: 0.39 ETH
          - listitem [ref=f1e81]:
            - article [ref=f1e82]:
              - generic [ref=f1e83]:
                - link [aria-hidden] [ref=f1e84] [cursor=pointer]:
                  - /url: /nft/nft-10
                - generic [ref=f1e85]: RARO
                - generic [ref=f1e86]: Esgotado
                - 'button "Favoritar Mint Drifter #503" [ref=f1e87]'
              - heading [level=3] [ref=f1e90]:
                - 'link "Mint Drifter #503" [ref=f1e91] [cursor=pointer]':
                  - /url: /nft/nft-10
              - paragraph [ref=f1e92]: 0.06 ETH
          - listitem [ref=f1e93]:
            - article [ref=f1e94]:
              - generic [ref=f1e95]:
                - link [aria-hidden] [ref=f1e96] [cursor=pointer]:
                  - /url: /nft/nft-17
                - generic [ref=f1e97]: RARO
                - 'button "Favoritar Velvet Captain #178" [ref=f1e98]'
              - heading [level=3] [ref=f1e101]:
                - 'link "Velvet Captain #178" [ref=f1e102] [cursor=pointer]':
                  - /url: /nft/nft-17
              - paragraph [ref=f1e103]: 2.72 ETH
          - listitem [ref=f1e104]:
            - article [ref=f1e105]:
              - generic [ref=f1e106]:
                - link [aria-hidden] [ref=f1e107] [cursor=pointer]:
                  - /url: /nft/nft-18
                - 'button "Favoritar Copper Bloom #996" [ref=f1e108]'
              - heading [level=3] [ref=f1e111]:
                - 'link "Copper Bloom #996" [ref=f1e112] [cursor=pointer]':
                  - /url: /nft/nft-18
              - paragraph [ref=f1e113]: 2.22 ETH
    - generic [ref=f1e114]:
      - generic [ref=f1e115]:
        - generic [ref=f1e116]:
          - generic [ref=f1e117]: Qtd.
          - group "Quantidade" [ref=f1e118]:
            - button "Diminuir quantidade" [disabled] [ref=f1e119]
            - status "Quantidade" [ref=f1e121]: "1"
            - button "Aumentar quantidade" [ref=f1e122]
        - paragraph [ref=f1e124]: 1.19 ETH
      - generic [ref=f1e125]:
        - button "Comprar NFT" [ref=f1e126]
        - button "Adicionar ao carrinho" [ref=f1e127]
  - contentinfo [ref=f1e133]:
    - generic [ref=f1e134]:
      - generic [ref=f1e135]:
        - generic [ref=f1e136]:
          - generic [ref=f1e137]:
            - generic [aria-hidden] [ref=f1e138]: W
            - heading "Segurança da carteira" [level=2] [ref=f1e139]
            - paragraph [ref=f1e140]: Proteja sua carteira e colecione arte digital verificada com confiança.
          - generic [ref=f1e141]:
            - generic [aria-hidden] [ref=f1e142]: C
            - heading "Criadores em destaque" [level=2] [ref=f1e143]
            - paragraph [ref=f1e144]: Conheça artistas, estúdios e comunidades que moldam a cultura digital na rede.
          - generic [ref=f1e145]:
            - generic [aria-hidden] [ref=f1e146]: D
            - heading "Alertas de lançamentos" [level=2] [ref=f1e147]
            - paragraph [ref=f1e148]: Receba calendários de cunhagem, novidades de listas de acesso e análises do mercado.
          - generic [ref=f1e149]:
            - heading "Antecipe-se ao próximo lançamento" [level=2] [ref=f1e150]
            - generic [ref=f1e151]: Seu e-mail
            - generic [ref=f1e152]:
              - textbox "Seu e-mail" [ref=f1e153]:
                - /placeholder: digite seu e-mail...
              - button "Enviar" [ref=f1e154]
            - paragraph [ref=f1e155]: Receba lançamentos selecionados, histórias de criadores e novidades do mercado.
        - generic [ref=f1e156]:
          - generic [ref=f1e157]: NYXA
          - generic [ref=f1e158]: Feito para colecionadores, criadores e cultura
          - link "contato@email.com" [ref=f1e159] [cursor=pointer]:
            - /url: mailto:contato@email.com
          - link "+55 11 4002 8922" [ref=f1e160] [cursor=pointer]:
            - /url: tel:+551140028922
        - generic [ref=f1e161]:
          - navigation [ref=f1e162]:
            - heading "Meu perfil" [level=2] [ref=f1e163]
            - list [ref=f1e164]:
              - listitem [ref=f1e165]:
                - link "Meu perfil" [ref=f1e166] [cursor=pointer]:
                  - /url: /profile
              - listitem [ref=f1e167]:
                - link "Carteiras" [ref=f1e168] [cursor=pointer]:
                  - /url: /wallets
              - listitem [ref=f1e169]:
                - button "Atividade" [ref=f1e170]
              - listitem [ref=f1e171]:
                - button "Estúdio do criador" [ref=f1e172]
              - listitem [ref=f1e173]:
                - link "Carrinho" [ref=f1e174] [cursor=pointer]:
                  - /url: /cart
          - navigation [ref=f1e175]:
            - heading "Central de ajuda" [level=2] [ref=f1e176]
            - list [ref=f1e177]:
              - listitem [ref=f1e178]:
                - button "Central de ajuda" [ref=f1e179]
              - listitem [ref=f1e180]:
                - button "Como comprar NFTs" [ref=f1e181]
              - listitem [ref=f1e182]:
                - button "Carteira e segurança" [ref=f1e183]
              - listitem [ref=f1e184]:
                - button "Política do mercado" [ref=f1e185]
              - listitem [ref=f1e186]:
                - button "Denunciar item" [ref=f1e187]
          - navigation [ref=f1e188]:
            - heading "Coleções" [level=2] [ref=f1e189]
            - list [ref=f1e190]:
              - listitem [ref=f1e191]:
                - link "Arte digital" [ref=f1e192] [cursor=pointer]:
                  - /url: /?category=%5B%22digital-art%22%5D#mercado
              - listitem [ref=f1e193]:
                - link "Fotografia" [ref=f1e194] [cursor=pointer]:
                  - /url: /?category=%5B%22photography%22%5D#mercado
              - listitem [ref=f1e195]:
                - link "Música" [ref=f1e196] [cursor=pointer]:
                  - /url: /?category=%5B%22music%22%5D#mercado
              - listitem [ref=f1e197]:
                - link "Arte 3D" [ref=f1e198] [cursor=pointer]:
                  - /url: /?category=%5B%223d%22%5D#mercado
              - listitem [ref=f1e199]:
                - link "Utilidade" [ref=f1e200] [cursor=pointer]:
                  - /url: /?category=%5B%22utility%22%5D#mercado
          - generic [ref=f1e201]:
            - heading "Redes sociais" [level=2] [ref=f1e202]
            - generic [ref=f1e203]:
              - button "Facebook" [ref=f1e204]
              - button "Instagram" [ref=f1e207]
              - button "Twitter" [ref=f1e210]
              - button "LinkedIn" [ref=f1e213]
              - button "YouTube" [ref=f1e216]
            - heading "Carteiras compatíveis" [level=2] [ref=f1e219]
            - generic [ref=f1e220]:
              - text: METAMASK
              - generic [aria-hidden] [ref=f1e221]: •
              - text: WALLETCONNECT
              - generic [aria-hidden] [ref=f1e222]: •
              - text: COINBASE
      - paragraph [ref=f1e223]: © 2026 Nyxa. Propriedade digital para todos.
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
  30 |     await expect(page).toHaveScreenshot('inicio.png', { fullPage: true })
  31 |   })
  32 | 
  33 |   test('detalhe @mobile', async ({ page }) => {
  34 |     await start(page, { path: '/nft/nft-01' })
  35 |     await expect(page.getByRole('heading', { level: 1 })).toHaveText('Emerald Ape #042')
  36 |     await expect(page.getByRole('heading', { name: 'Mais desta coleção' })).toBeVisible()
  37 |     await settle(page)
> 38 |     await expect(page).toHaveScreenshot('detalhe.png', { fullPage: true })
     |                        ^ Error: expect(page).toHaveScreenshot(expected) failed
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