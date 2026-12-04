# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: visual.spec.ts >> regressão visual >> carrinho @mobile
- Location: e2e/visual.spec.ts:41:3

# Error details

```
Error: expect(page).toHaveScreenshot(expected) failed

  Expected an image 412px by 2869px, received 412px by 2889px. 49266 pixels (ratio 0.05 of all image pixels) are different.

  Snapshot: carrinho.png

Call log:
  - Expect "toHaveScreenshot(carrinho.png)" with timeout 8000ms
    - verifying given screenshot expectation
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - Expected an image 412px by 2869px, received 412px by 2889px. 49266 pixels (ratio 0.05 of all image pixels) are different.
  - waiting 100ms before taking screenshot
  - taking page screenshot
    - disabled all CSS animations
  - waiting for fonts to load...
  - fonts loaded
  - captured a stable screenshot
  - Expected an image 412px by 2869px, received 412px by 2889px. 49266 pixels (ratio 0.05 of all image pixels) are different.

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
        - heading "Carrinho de NFTs" [level=1] [ref=f4e10]
      - heading "Carrinho" [level=1] [ref=f4e11]
      - region [ref=f4e13]:
        - heading "Itens do carrinho" [level=2] [ref=f4e14]
        - list [ref=f4e15]:
          - listitem [ref=f4e16]:
            - generic [ref=f4e17]:
              - generic [ref=f4e19]:
                - 'link "Emerald Ape #042" [ref=f4e20] [cursor=pointer]':
                  - /url: /nft/nft-01
                - paragraph [ref=f4e21]: "Edição: Aberta"
              - paragraph [ref=f4e22]:
                - generic [ref=f4e23]: "Preço unitário:"
                - text: 1.19 ETH
              - generic [ref=f4e24]:
                - 'group "Quantidade de Emerald Ape #042" [ref=f4e25]':
                  - button "Diminuir quantidade" [ref=f4e26]
                  - status "Quantidade" [ref=f4e28]: "2"
                  - button "Aumentar quantidade" [ref=f4e29]
                - 'button "Remover Emerald Ape #042 do carrinho" [ref=f4e31]'
          - listitem [ref=f4e35]:
            - generic [ref=f4e36]:
              - generic [ref=f4e38]:
                - 'link "Violet Nomad #314" [ref=f4e39] [cursor=pointer]':
                  - /url: /nft/nft-05
                - paragraph [ref=f4e40]: "Edição: Aberta"
              - paragraph [ref=f4e41]:
                - generic [ref=f4e42]: "Preço unitário:"
                - text: 1.39 ETH
              - generic [ref=f4e43]:
                - 'group "Quantidade de Violet Nomad #314" [ref=f4e44]':
                  - button "Diminuir quantidade" [disabled] [ref=f4e45]
                  - status "Quantidade" [ref=f4e47]: "1"
                  - button "Aumentar quantidade" [ref=f4e48]
                - 'button "Remover Violet Nomad #314 do carrinho" [ref=f4e50]'
      - complementary "Resumo do carrinho" [ref=f4e54]:
        - generic [ref=f4e55]:
          - generic [ref=f4e56]: Código promocional
          - generic [ref=f4e57]:
            - textbox "Código promocional" [ref=f4e58]:
              - /placeholder: Digite o código promocional...
            - button "Aplicar" [ref=f4e59]
          - paragraph [ref=f4e60]: Experimente WELCOME10 ou ETHER5.
        - generic [ref=f4e62]:
          - generic [ref=f4e63]:
            - term [ref=f4e64]: Subtotal
            - definition [ref=f4e65]: 3.77 ETH
          - generic [ref=f4e66]:
            - term [ref=f4e67]: Desconto do lançamento
            - definition [ref=f4e68]: (-) 0 ETH
          - generic [ref=f4e69]:
            - generic [ref=f4e70]:
              - term [ref=f4e71]: Taxa de rede
              - definition [ref=f4e72]: 0.016 ETH
            - paragraph [ref=f4e73]: Taxa estimada
          - generic [ref=f4e74]:
            - term [ref=f4e75]: Total
            - definition [ref=f4e76]: 3.786 ETH
        - button "Conectar e finalizar" [ref=f4e77]
  - contentinfo [ref=f4e78]:
    - generic [ref=f4e79]:
      - generic [ref=f4e80]:
        - generic [ref=f4e81]:
          - generic [ref=f4e82]:
            - generic [aria-hidden] [ref=f4e83]: W
            - heading "Segurança da carteira" [level=2] [ref=f4e84]
            - paragraph [ref=f4e85]: Proteja sua carteira e colecione arte digital verificada com confiança.
          - generic [ref=f4e86]:
            - generic [aria-hidden] [ref=f4e87]: C
            - heading "Criadores em destaque" [level=2] [ref=f4e88]
            - paragraph [ref=f4e89]: Conheça artistas, estúdios e comunidades que moldam a cultura digital na rede.
          - generic [ref=f4e90]:
            - generic [aria-hidden] [ref=f4e91]: D
            - heading "Alertas de lançamentos" [level=2] [ref=f4e92]
            - paragraph [ref=f4e93]: Receba calendários de cunhagem, novidades de listas de acesso e análises do mercado.
          - generic [ref=f4e94]:
            - heading "Antecipe-se ao próximo lançamento" [level=2] [ref=f4e95]
            - generic [ref=f4e96]: Seu e-mail
            - generic [ref=f4e97]:
              - textbox "Seu e-mail" [ref=f4e98]:
                - /placeholder: digite seu e-mail...
              - button "Enviar" [ref=f4e99]
            - paragraph [ref=f4e100]: Receba lançamentos selecionados, histórias de criadores e novidades do mercado.
        - generic [ref=f4e101]:
          - generic [ref=f4e102]: NYXA
          - generic [ref=f4e103]: Feito para colecionadores, criadores e cultura
          - link "contato@email.com" [ref=f4e104] [cursor=pointer]:
            - /url: mailto:contato@email.com
          - link "+55 11 4002 8922" [ref=f4e105] [cursor=pointer]:
            - /url: tel:+551140028922
        - generic [ref=f4e106]:
          - navigation [ref=f4e107]:
            - heading "Meu perfil" [level=2] [ref=f4e108]
            - list [ref=f4e109]:
              - listitem [ref=f4e110]:
                - link "Meu perfil" [ref=f4e111] [cursor=pointer]:
                  - /url: /profile
              - listitem [ref=f4e112]:
                - link "Carteiras" [ref=f4e113] [cursor=pointer]:
                  - /url: /wallets
              - listitem [ref=f4e114]:
                - button "Atividade" [ref=f4e115]
              - listitem [ref=f4e116]:
                - button "Estúdio do criador" [ref=f4e117]
              - listitem [ref=f4e118]:
                - link "Carrinho" [ref=f4e119] [cursor=pointer]:
                  - /url: /cart
          - navigation [ref=f4e120]:
            - heading "Central de ajuda" [level=2] [ref=f4e121]
            - list [ref=f4e122]:
              - listitem [ref=f4e123]:
                - button "Central de ajuda" [ref=f4e124]
              - listitem [ref=f4e125]:
                - button "Como comprar NFTs" [ref=f4e126]
              - listitem [ref=f4e127]:
                - button "Carteira e segurança" [ref=f4e128]
              - listitem [ref=f4e129]:
                - button "Política do mercado" [ref=f4e130]
              - listitem [ref=f4e131]:
                - button "Denunciar item" [ref=f4e132]
          - navigation [ref=f4e133]:
            - heading "Coleções" [level=2] [ref=f4e134]
            - list [ref=f4e135]:
              - listitem [ref=f4e136]:
                - link "Arte digital" [ref=f4e137] [cursor=pointer]:
                  - /url: /?category=%5B%22digital-art%22%5D#mercado
              - listitem [ref=f4e138]:
                - link "Fotografia" [ref=f4e139] [cursor=pointer]:
                  - /url: /?category=%5B%22photography%22%5D#mercado
              - listitem [ref=f4e140]:
                - link "Música" [ref=f4e141] [cursor=pointer]:
                  - /url: /?category=%5B%22music%22%5D#mercado
              - listitem [ref=f4e142]:
                - link "Arte 3D" [ref=f4e143] [cursor=pointer]:
                  - /url: /?category=%5B%223d%22%5D#mercado
              - listitem [ref=f4e144]:
                - link "Utilidade" [ref=f4e145] [cursor=pointer]:
                  - /url: /?category=%5B%22utility%22%5D#mercado
          - generic [ref=f4e146]:
            - heading "Redes sociais" [level=2] [ref=f4e147]
            - generic [ref=f4e148]:
              - button "Facebook" [ref=f4e149]
              - button "Instagram" [ref=f4e152]
              - button "Twitter" [ref=f4e155]
              - button "LinkedIn" [ref=f4e158]
              - button "YouTube" [ref=f4e161]
            - heading "Carteiras compatíveis" [level=2] [ref=f4e164]
            - generic [ref=f4e165]:
              - text: METAMASK
              - generic [aria-hidden] [ref=f4e166]: •
              - text: WALLETCONNECT
              - generic [aria-hidden] [ref=f4e167]: •
              - text: COINBASE
      - paragraph [ref=f4e168]: © 2026 Nyxa. Propriedade digital para todos.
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
> 48 |     await expect(page).toHaveScreenshot('carrinho.png', { fullPage: true })
     |                        ^ Error: expect(page).toHaveScreenshot(expected) failed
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