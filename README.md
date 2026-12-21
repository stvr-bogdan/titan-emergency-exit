# Safe by Titan — emergency exit / аварийный выход

**The page / страница: https://stvr-bogdan.github.io/titan-emergency-exit/** — bookmark it now / сохраните в закладки сейчас.

[English](#english) · [Русский](#русский)

---

## English

This page takes everything on your Titan smart accounts to your own wallet address. It does not use Titan's servers at all: if Titan's app, API or company are gone, the page still works, because all it needs is the blockchain and your wallet.

**Your accounts.** Titan keeps your funds on a _smart account_: a wallet that is a contract, controlled only by your wallet's key. It is the address the Titan app shows under Receive. You also have a second one, the _transit account_, which deposits from your own wallet pass through. The page looks at both, on Base, Ethereum, Optimism, Arbitrum and Robinhood Chain: the addresses are the same on all five.

The whole page is the one file `index.html` in this repository. It is not minified: you can read what it does.

### What you need

- **The wallet you use with Titan** (MetaMask, Rabby, Coinbase Wallet or another): a browser extension on a computer, or a mobile wallet app with its own built-in browser. Only its key can sign for your accounts — if you no longer have that wallet, nobody, Titan included, can take the funds out.
- **A little ETH on your wallet's own address**, on the network you take funds out on. ETH on the Titan account itself does not count. On Base, Optimism and Arbitrum the fee is a cent or less, on Robinhood Chain a few cents; your address must hold a little more for a moment (what is not used comes back in the same transaction). On Ethereum both depend on how busy the network is, from cents to tens of dollars. The page shows the exact amounts before you press anything.

### How to use it

1. Open https://stvr-bogdan.github.io/titan-emergency-exit/ (on a phone: inside your wallet app's browser). The language button is at the top right.
2. Press your wallet's button and connect the address you use with Titan.
3. The page reads the five networks and shows, for each, what your main account and your transit account hold, and what the operation will do.
4. Press **Take everything to 0x…** for an account. Your wallet then asks:
   - if it is on another network, to **switch** to the right one (or to add it): agree;
   - for a **signature**. The wallet shows a string of characters, not words: it is the fingerprint of the operation listed on the page. Only your key can make it, and the operation can only send to your address;
   - to confirm a **transaction** to Superform's paymaster contract (`0x30C14BF80F5230991B8eB6955437f8Ca8Bd762DE`), which runs the signed operation. The wallet shows an amount of ETH sent with it: that is the most the gas can cost; what is not used comes back in the same transaction.
5. When the page says **Done**, everything listed is on your address. Your wallet may not show all of it (Titan vault shares, tokens it does not know): add them in the wallet by their address, or look your address up on the network's explorer (basescan.org for Base).

**A token is not shown?** Under each network open **Not every token is shown?**: paste the token's address and press **Add**, or press **Find all tokens** and tick what it finds. On Base the search often cannot run (public services limit it); the page then links to your account's token list in the explorer, where you can copy the address.

**A withdrawal is pending?** Leave it. Only the vault's own service can pay it; once it has, open this page again and take everything — the payout comes to your address. Tick **Ask it back** only if you want the shares back instead of the payout; the vault's service carries that out too, not at once.

**The page finds nothing?** Check that you connected the address you used with Titan (**Use another address**). Shares of deposits made straight from your wallet are already on your wallet's own address: this page looks only at Titan accounts.

### What it cannot do

- Pay out a pending withdrawal, or turn Titan vault shares into USDC or WETH: only the vault's own service does that. The page sends Titan vault shares to your address as they are. Shares of other managers' vaults (Morpho and the like) are turned into their asset where the vault pays at once.
- Work without ETH on your wallet's own address.
- Work for an owner that is a contract (a Safe): Titan accounts belong to addresses with a key.

### Is this the real page?

- The real page lives only at **https://stvr-bogdan.github.io/titan-emergency-exit/**: check the address bar.
- Titan will never ask you for your seed phrase or private key, and neither does this page.
- A downloaded copy can be checked against [`SHA256SUMS`](SHA256SUMS). Download the exact file — on GitHub open `index.html` and press **Download raw file**, or run `curl -LO https://stvr-bogdan.github.io/titan-emergency-exit/index.html` — put `SHA256SUMS` next to it and run:

```bash
sha256sum -c SHA256SUMS          # Linux
shasum -a 256 -c SHA256SUMS      # macOS
certutil -hashfile index.html SHA256   # Windows: compare with SHA256SUMS yourself
```

The first two print `index.html: OK` for the real file. The version of the page is written at its bottom.

### Running it from your own disk

You can open a downloaded `index.html` straight from your disk, but some wallet extensions do not connect to pages opened from a file. Serving it yourself avoids that: put `index.html` in a folder of its own and run, in that folder, `python3 -m http.server 8000 --bind 127.0.0.1` (Windows: `py -m http.server 8000 --bind 127.0.0.1`), then open http://localhost:8000.

---

## Русский

Эта страница забирает всё с ваших смарт‑аккаунтов Titan на адрес вашего кошелька. Серверы Titan она не использует вовсе: если приложение, API или сама компания Titan пропадут, страница продолжит работать — ей нужны только блокчейн и ваш кошелёк.

**Ваши аккаунты.** Titan держит ваши деньги на _смарт‑аккаунте_ — кошельке‑контракте, которым распоряжается только ключ вашего кошелька. Это адрес, который приложение Titan показывает в разделе Receive. Есть и второй, _транзитный_ аккаунт: через него проходят депозиты с вашего кошелька. Страница смотрит оба, в сетях Base, Ethereum, Optimism, Arbitrum и Robinhood Chain: адреса во всех пяти одни и те же.

Вся страница — это один файл `index.html` в этом репозитории. Он не сжат: можно прочитать, что он делает.

### Что нужно

- **Кошелёк, с которым вы пользуетесь Titan** (MetaMask, Rabby, Coinbase Wallet или другой): расширение в браузере на компьютере или мобильный кошелёк со встроенным браузером. Подписать за ваши аккаунты может только его ключ — если этого кошелька у вас больше нет, забрать деньги не сможет никто, включая Titan.
- **Немного ETH на адресе самого кошелька** в той сети, из которой забираете. ETH на аккаунте Titan не в счёт. В Base, Optimism и Arbitrum плата — цент или меньше, в Robinhood Chain — несколько центов; на адресе на мгновение должно лежать чуть больше (неизрасходованное возвращается в той же транзакции). В Ethereum обе суммы зависят от загрузки сети — от центов до десятков долларов. Точные суммы страница покажет до того, как вы что‑то нажмёте.

### Как пользоваться

1. Откройте https://stvr-bogdan.github.io/titan-emergency-exit/ (на телефоне — во встроенном браузере приложения‑кошелька). Кнопка языка — вверху справа.
2. Нажмите кнопку своего кошелька и подключите адрес, с которым пользуетесь Titan.
3. Страница прочитает пять сетей и покажет для каждой, что лежит на основном и на транзитном аккаунтах и что сделает операция.
4. Нажмите **«Забрать всё на 0x…»** у аккаунта. Кошелёк попросит:
   - если он в другой сети — **переключиться** на нужную (или добавить её): согласитесь;
   - **подпись**. Кошелёк покажет набор символов, а не слова: это отпечаток операции, перечисленной на странице. Сделать её может только ваш ключ, и отправить операция может только на ваш адрес;
   - подтвердить **транзакцию** контракту оплаты газа Superform (`0x30C14BF80F5230991B8eB6955437f8Ca8Bd762DE`), который исполняет подписанную операцию. Кошелёк покажет сумму ETH, отправляемую с ней: это наибольшая плата за газ; неизрасходованное вернётся в той же транзакции.
5. Когда страница напишет **«Готово»**, всё перечисленное лежит на вашем адресе. Кошелёк может показать не всё (доли vault'ов Titan, незнакомые ему токены): добавьте их в кошельке по адресу или найдите свой адрес в обозревателе сети (для Base — basescan.org).

**Не виден токен?** Под каждой сетью раскройте **«Видны не все токены?»**: вставьте адрес токена и нажмите **«Добавить»** или нажмите **«Найти все токены»** и отметьте найденное. В Base поиск часто не работает (общедоступные службы его ограничивают); тогда страница даст ссылку на список токенов аккаунта в обозревателе, откуда можно скопировать адрес.

**Ждёт вывод?** Оставьте его. Исполнить вывод может только собственный сервис vault'а (хранилища, в которое вы вкладывали); когда он это сделает, откройте страницу снова и заберите всё — выплата придёт на ваш адрес. Галочку **«Или отменить вывод»** ставьте, только если хотите вместо выплаты получить доли обратно; отмену тоже исполняет сервис vault'а, и не сразу.

**Страница ничего не нашла?** Проверьте, что подключён адрес, с которым вы пользовались Titan (**«Другой адрес»**). Доли от депозитов прямо с кошелька уже лежат на адресе самого кошелька: эта страница смотрит только аккаунты Titan.

### Чего она не может

- Исполнить ждущий вывод или превратить доли vault'ов Titan в USDC или WETH: это делает только собственный сервис vault'а. Доли vault'ов Titan страница переводит на ваш адрес как есть. Доли vault'ов других управляющих (Morpho и подобных) она погашает в их актив, если vault платит сразу.
- Работать без ETH на адресе самого кошелька.
- Работать для владельца‑контракта (Safe): аккаунты Titan принадлежат адресам с ключом.

### Настоящая ли это страница?

- Настоящая страница живёт только по адресу **https://stvr-bogdan.github.io/titan-emergency-exit/** — посмотрите в адресную строку.
- Titan никогда не попросит у вас сид‑фразу или приватный ключ, и эта страница тоже.
- Скачанную копию можно сверить с [`SHA256SUMS`](SHA256SUMS). Скачайте точный файл — на GitHub откройте `index.html` и нажмите **Download raw file** или выполните `curl -LO https://stvr-bogdan.github.io/titan-emergency-exit/index.html`, — положите рядом `SHA256SUMS` и выполните:

```bash
sha256sum -c SHA256SUMS          # Linux
shasum -a 256 -c SHA256SUMS      # macOS
certutil -hashfile index.html SHA256   # Windows: сравните с SHA256SUMS сами
```

Первые две для настоящего файла напишут `index.html: OK`. Версия страницы написана внизу страницы.

### Со своего диска

Скачанный `index.html` можно открыть прямо с диска, но некоторые расширения‑кошельки не подключаются к страницам, открытым из файла. Если раздать его самому, этого нет: положите `index.html` в отдельную папку и выполните в ней `python3 -m http.server 8000 --bind 127.0.0.1` (Windows: `py -m http.server 8000 --bind 127.0.0.1`), затем откройте http://localhost:8000.
