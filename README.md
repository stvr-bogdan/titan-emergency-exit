# Titan — emergency exit / аварийный выход

**Page / страница: https://stvr-bogdan.github.io/titan-emergency-exit/**

[English](#english) · [Русский](#русский)

---

## English

This page takes everything on your Titan smart accounts to your own wallet address. It does not use Titan's servers at all: if Titan's app, API or company are gone, the page still works, because everything it needs is the blockchain and your wallet.

The whole page is the one file `index.html` in this repository. It is not minified: you can read what it does.

### What you need

- The wallet you use with Titan (MetaMask, Rabby, Coinbase Wallet or another), in a desktop browser as an extension, or a mobile wallet app with its own built-in browser.
- A little ETH on your wallet's address, on the network you take funds out on. On Base, Optimism and Arbitrum the fee is a fraction of a cent, but your address must hold a little more (up to a couple of dollars' worth) for a moment: what is not used comes back in the same transaction. On Ethereum the fee is a few dollars.

### How to use it

1. Open https://stvr-bogdan.github.io/titan-emergency-exit/ (on a phone: inside your wallet app's browser).
2. Press your wallet's button and connect the address you use with Titan.
3. The page reads Base, Ethereum, Optimism and Arbitrum and shows, for each, what your main account and your transit account hold, and what the operation will do.
4. Press **Take everything to 0x…** for an account. Your wallet asks for two things:
   - a **signature**. The wallet shows a string of characters, not words: it is the fingerprint of the operation listed on the page. Only your key can make it, and the operation can only send to your address;
   - a **transaction** to Superform's paymaster contract (`0x30C14BF80F5230991B8eB6955437f8Ca8Bd762DE`), which runs the signed operation. You pay its fee in ETH.
5. When the page says **Done**, everything listed is on your address.

A token Titan does not know is not shown by itself: add it by its address, or press **Find all tokens**.

### What it cannot do

- Pay out a pending withdrawal from a Titan vault, or turn Titan vault shares into USDC or WETH: only the vault's own service does that. The page sends the shares to your address as they are, collects a payout the vault already made, and can ask a pending withdrawal back (a box to tick).
- Work without ETH on your address.
- Work for an owner that is a contract (a Safe): Titan accounts belong to addresses with a key.

### Is this the real page?

Titan will never ask you for your seed phrase or private key, and neither does this page. Check that the file you opened is the published one: its SHA-256 is in [`SHA256SUMS`](SHA256SUMS). For a downloaded copy:

```bash
sha256sum index.html        # Linux
shasum -a 256 index.html    # macOS
```

The version and the commit the page was built from are written at the bottom of the page.

### Running it from your own disk

You can download `index.html` and open it from your disk, or serve it yourself (`python3 -m http.server` in the folder, then open http://localhost:8000). Some wallet extensions do not connect to pages opened straight from a file; serving it on localhost avoids that.

---

## Русский

Эта страница забирает всё с ваших смарт‑аккаунтов Titan на адрес вашего кошелька. Серверы Titan она не использует вовсе: если приложение, API или сама компания Titan пропадут, страница продолжит работать — ей нужны только блокчейн и ваш кошелёк.

Вся страница — это один файл `index.html` в этом репозитории. Он не сжат: можно прочитать, что он делает.

### Что нужно

- Кошелёк, с которым вы пользуетесь Titan (MetaMask, Rabby, Coinbase Wallet или другой): расширение в браузере на компьютере или мобильный кошелёк со встроенным браузером.
- Немного ETH на адресе кошелька в той сети, из которой забираете. В Base, Optimism и Arbitrum плата — доли цента, но на адресе на мгновение должно быть чуть больше (до пары долларов): неизрасходованное возвращается в той же транзакции. В Ethereum плата — несколько долларов.

### Как пользоваться

1. Откройте https://stvr-bogdan.github.io/titan-emergency-exit/ (на телефоне — во встроенном браузере приложения‑кошелька).
2. Нажмите кнопку своего кошелька и подключите адрес, с которым пользуетесь Titan.
3. Страница прочитает Base, Ethereum, Optimism и Arbitrum и покажет для каждой сети, что лежит на основном и на транзитном аккаунтах и что сделает операция.
4. Нажмите **«Забрать всё на 0x…»** у аккаунта. Кошелёк попросит две вещи:
   - **подпись**. Кошелёк покажет набор символов, а не слова: это отпечаток операции, перечисленной на странице. Сделать её может только ваш ключ, и отправить операция может только на ваш адрес;
   - **транзакцию** контракту оплаты газа Superform (`0x30C14BF80F5230991B8eB6955437f8Ca8Bd762DE`), который исполняет подписанную операцию. Плату за неё вы платите в ETH.
5. Когда страница напишет **«Готово»**, всё перечисленное лежит на вашем адресе.

Токен, которого Titan не знает, сам не показывается: добавьте его по адресу или нажмите **«Найти все токены»**.

### Чего она не может

- Исполнить ждущий вывод из vault'а Titan или превратить доли vault'а Titan в USDC или WETH: это делает только сервис самого vault'а. Страница переводит доли на ваш адрес как есть, забирает уже начисленную выплату и может отменить ждущий вывод (по галочке).
- Работать без ETH на вашем адресе.
- Работать для владельца‑контракта (Safe): аккаунты Titan принадлежат адресам с ключом.

### Настоящая ли это страница?

Titan никогда не попросит у вас сид‑фразу или приватный ключ, и эта страница тоже. Проверьте, что открытый файл — опубликованный: его SHA-256 записан в [`SHA256SUMS`](SHA256SUMS). Для скачанной копии:

```bash
sha256sum index.html        # Linux
shasum -a 256 index.html    # macOS
```

Версия и коммит, из которого собрана страница, написаны внизу страницы.

### Со своего диска

Можно скачать `index.html` и открыть его с диска или раздать самому (`python3 -m http.server` в папке с файлом, затем открыть http://localhost:8000). Некоторые расширения‑кошельки не подключаются к страницам, открытым прямо из файла; через localhost этого нет.
