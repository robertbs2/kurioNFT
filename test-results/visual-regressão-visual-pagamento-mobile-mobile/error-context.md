# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: visual.spec.ts >> regressão visual >> pagamento @mobile
- Location: e2e/visual.spec.ts:51:3

# Error details

```
Error: expect(page).toHaveScreenshot(expected) failed

  Expected an image 412px by 3880px, received 412px by 3868px. 104823 pixels (ratio 0.07 of all image pixels) are different.

  Snapshot: pagamento.png

Call log:
  - Expect "toHaveScreenshot(pagamento.png)" with timeout 8000ms
    - verifying given screenshot expectation
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - Expected an image 412px by 3880px, received 412px by 3868px. 104823 pixels (ratio 0.07 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - captured a stable screenshot
  - Expected an image 412px by 3880px, received 412px by 3868px. 104823 pixels (ratio 0.07 of all image pixels) are different.

```

# Page snapshot

```yaml
- generic [ref=f4e2]:
  - link "Pular para o conteúdo" [ref=f4e3] [cursor=pointer]:
    - /url: "#conteudo"
  - main [ref=f4e4]:
    - generic [ref=f4e5]:
      - generic [ref=f4e6]:
        - button "Voltar" [ref=f4e7]
        - heading "Pagamento com carteira" [level=1] [ref=f4e10]
      - form "Pagamento" [ref=f4e11]:
        - region [ref=f4e12]:
          - heading "Perfil do colecionador" [level=2] [ref=f4e13]
          - generic [ref=f4e14]:
            - generic [ref=f4e15]:
              - generic [ref=f4e16]: Nome de exibição*
              - textbox "Nome de exibição" [ref=f4e17]: Ana Colecionadora
            - generic [ref=f4e18]:
              - generic [ref=f4e19]: Nome de usuário*
              - textbox "Nome de usuário" [ref=f4e20]: ana_colecionadora
            - generic [ref=f4e21]:
              - generic [ref=f4e22]: E-mail*
              - textbox "E-mail" [ref=f4e23]: ana@example.com
            - generic [ref=f4e24]:
              - generic [ref=f4e25]: Rede*
              - combobox "Rede" [ref=f4e26]:
                - generic: Ethereum
              - combobox [aria-hidden] [ref=f4e27]
            - generic [ref=f4e28]:
              - generic [ref=f4e29]: Endereço da carteira
              - textbox "Endereço da carteira" [ref=f4e30]:
                - /placeholder: Selecione uma carteira
                - text: "0xa91f000000000000000000000000000000e82c"
              - paragraph [ref=f4e31]: Definido pela carteira selecionada.
            - generic [ref=f4e32]:
              - generic [ref=f4e33]: Observação do colecionador (opcional)
              - textbox "Observação do colecionador (opcional)" [ref=f4e34]
        - complementary [ref=f4e35]:
          - generic [ref=f4e36]:
            - heading "Seus NFTs" [level=2] [ref=f4e37]
            - generic [aria-hidden] [ref=f4e38]:
              - generic [ref=f4e39]: NFTs
              - generic [ref=f4e40]: Subtotal
            - list [ref=f4e41]:
              - listitem [ref=f4e42]:
                - generic [ref=f4e43]:
                  - paragraph [ref=f4e44]: "Emerald Ape #042"
                  - paragraph [ref=f4e45]: "ID do token: #0042"
                - generic [ref=f4e46]: (x 2)
                - generic [ref=f4e47]: 2.38 ETH
            - paragraph [ref=f4e48]:
              - text: Tem um código promocional?
              - link "Aplique aqui" [ref=f4e49] [cursor=pointer]:
                - /url: /cart
          - generic [ref=f4e50]:
            - generic [ref=f4e51]:
              - term [ref=f4e52]: Subtotal
              - definition [ref=f4e53]: 2.38 ETH
            - generic [ref=f4e54]:
              - term [ref=f4e55]: Desconto do lançamento
              - definition [ref=f4e56]: (-) 0 ETH
            - generic [ref=f4e57]:
              - generic [ref=f4e58]:
                - term [ref=f4e59]: Taxa de rede
                - definition [ref=f4e60]: 0.016 ETH
              - paragraph [ref=f4e61]: Taxa estimada
            - generic [ref=f4e62]:
              - term [ref=f4e63]: Total
              - definition [ref=f4e64]: 2.396 ETH
          - generic [ref=f4e65]:
            - group [ref=f4e66]:
              - generic [ref=f4e67]:
                - generic [ref=f4e68]: Carteira conectada
                - link "Trocar carteira" [ref=f4e69] [cursor=pointer]:
                  - /url: /wallets
              - radiogroup "Carteira para pagamento" [ref=f4e70]:
                - radio "Principal (principal) 0xA91F…E82C Rede Ethereum · MetaMask" [checked] [ref=f4e71]:
                  - generic [ref=f4e74]:
                    - generic [ref=f4e75]: Principal (principal)
                    - generic [ref=f4e76]: 0xA91F…E82C
                    - generic [ref=f4e77]: Rede Ethereum · MetaMask
                - radio "Reserva nova.nyxa.eth Rede Polygon · Coinbase Wallet" [ref=f4e78]:
                  - generic [ref=f4e80]:
                    - generic [ref=f4e81]: Reserva
                    - generic [ref=f4e82]: nova.nyxa.eth
                    - generic [ref=f4e83]: Rede Polygon · Coinbase Wallet
            - group "Carteira e rede" [ref=f4e84]:
              - radiogroup "Provedor da carteira" [ref=f4e86]:
                - radio "M MetaMask" [checked] [ref=f4e87]:
                  - generic [ref=f4e88]: M
                  - generic [ref=f4e89]: MetaMask
                - radio "W WalletConnect" [ref=f4e92]:
                  - generic [ref=f4e93]: W
                  - generic [ref=f4e94]: WalletConnect
                - radio "Coinbase Wallet" [ref=f4e96]
            - generic [ref=f4e103]:
              - generic [ref=f4e104]: Carteira desconectada
              - button "Conectar carteira" [ref=f4e105]
          - button "Confirmar compra" [ref=f4e106]
  - contentinfo [ref=f4e107]:
    - generic [ref=f4e108]:
      - generic [ref=f4e109]:
        - generic [ref=f4e110]:
          - generic [ref=f4e111]:
            - generic [aria-hidden] [ref=f4e112]: W
            - heading "Segurança da carteira" [level=2] [ref=f4e113]
            - paragraph [ref=f4e114]: Proteja sua carteira e colecione arte digital verificada com confiança.
          - generic [ref=f4e115]:
            - generic [aria-hidden] [ref=f4e116]: C
            - heading "Criadores em destaque" [level=2] [ref=f4e117]
            - paragraph [ref=f4e118]: Conheça artistas, estúdios e comunidades que moldam a cultura digital na rede.
          - generic [ref=f4e119]:
            - generic [aria-hidden] [ref=f4e120]: D
            - heading "Alertas de lançamentos" [level=2] [ref=f4e121]
            - paragraph [ref=f4e122]: Receba calendários de cunhagem, novidades de listas de acesso e análises do mercado.
          - generic [ref=f4e123]:
            - heading "Antecipe-se ao próximo lançamento" [level=2] [ref=f4e124]
            - generic [ref=f4e125]: Seu e-mail
            - generic [ref=f4e126]:
              - textbox "Seu e-mail" [ref=f4e127]:
                - /placeholder: digite seu e-mail...
              - button "Enviar" [ref=f4e128]
            - paragraph [ref=f4e129]: Receba lançamentos selecionados, histórias de criadores e novidades do mercado.
        - generic [ref=f4e130]:
          - generic [ref=f4e131]: NYXA
          - generic [ref=f4e132]: Feito para colecionadores, criadores e cultura
          - link "contato@email.com" [ref=f4e133] [cursor=pointer]:
            - /url: mailto:contato@email.com
          - link "+55 11 4002 8922" [ref=f4e134] [cursor=pointer]:
            - /url: tel:+551140028922
        - generic [ref=f4e135]:
          - navigation [ref=f4e136]:
            - heading "Meu perfil" [level=2] [ref=f4e137]
            - list [ref=f4e138]:
              - listitem [ref=f4e139]:
                - link "Meu perfil" [ref=f4e140] [cursor=pointer]:
                  - /url: /profile
              - listitem [ref=f4e141]:
                - link "Carteiras" [ref=f4e142] [cursor=pointer]:
                  - /url: /wallets
              - listitem [ref=f4e143]:
                - button "Atividade" [ref=f4e144]
              - listitem [ref=f4e145]:
                - button "Estúdio do criador" [ref=f4e146]
              - listitem [ref=f4e147]:
                - link "Carrinho" [ref=f4e148] [cursor=pointer]:
                  - /url: /cart
          - navigation [ref=f4e149]:
            - heading "Central de ajuda" [level=2] [ref=f4e150]
            - list [ref=f4e151]:
              - listitem [ref=f4e152]:
                - button "Central de ajuda" [ref=f4e153]
              - listitem [ref=f4e154]:
                - button "Como comprar NFTs" [ref=f4e155]
              - listitem [ref=f4e156]:
                - button "Carteira e segurança" [ref=f4e157]
              - listitem [ref=f4e158]:
                - button "Política do mercado" [ref=f4e159]
              - listitem [ref=f4e160]:
                - button "Denunciar item" [ref=f4e161]
          - navigation [ref=f4e162]:
            - heading "Coleções" [level=2] [ref=f4e163]
            - list [ref=f4e164]:
              - listitem [ref=f4e165]:
                - link "Arte digital" [ref=f4e166] [cursor=pointer]:
                  - /url: /?category=%5B%22digital-art%22%5D#mercado
              - listitem [ref=f4e167]:
                - link "Fotografia" [ref=f4e168] [cursor=pointer]:
                  - /url: /?category=%5B%22photography%22%5D#mercado
              - listitem [ref=f4e169]:
                - link "Música" [ref=f4e170] [cursor=pointer]:
                  - /url: /?category=%5B%22music%22%5D#mercado
              - listitem [ref=f4e171]:
                - link "Arte 3D" [ref=f4e172] [cursor=pointer]:
                  - /url: /?category=%5B%223d%22%5D#mercado
              - listitem [ref=f4e173]:
                - link "Utilidade" [ref=f4e174] [cursor=pointer]:
                  - /url: /?category=%5B%22utility%22%5D#mercado
          - generic [ref=f4e175]:
            - heading "Redes sociais" [level=2] [ref=f4e176]
            - generic [ref=f4e177]:
              - button "Facebook" [ref=f4e178]
              - button "Instagram" [ref=f4e181]
              - button "Twitter" [ref=f4e184]
              - button "LinkedIn" [ref=f4e187]
              - button "YouTube" [ref=f4e190]
            - heading "Carteiras compatíveis" [level=2] [ref=f4e193]
            - generic [ref=f4e194]:
              - text: METAMASK
              - generic [aria-hidden] [ref=f4e195]: •
              - text: WALLETCONNECT
              - generic [aria-hidden] [ref=f4e196]: •
              - text: COINBASE
      - paragraph [ref=f4e197]: © 2026 Nyxa. Propriedade digital para todos.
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
> 59 |     await expect(page).toHaveScreenshot('pagamento.png', { fullPage: true })
     |                        ^ Error: expect(page).toHaveScreenshot(expected) failed
  60 |   })
  61 | })
  62 | 
```