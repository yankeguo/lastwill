# lastwill

A standalone system for disclosing my last will automatically

View https://yankeguo.github.io/lastwill

## Encrypted data

The [`@yankeguo/lastwill-data`](https://www.npmjs.com/package/@yankeguo/lastwill-data) npm package includes both the encrypted interview PDF payload and the decryption CLI. No separate ciphertext download, beacon value, or repository checkout is needed.

After the disclosure page shows a decryption key, run:

```sh
npx @yankeguo/lastwill-data
npx @yankeguo/lastwill-data -o ./my-will.pdf
```

Paste the key at the hidden `Decryption password:` prompt. The CLI decrypts and writes the illustrated interview PDF to `./lastwill.pdf` with `0600` permissions (or the path specified by `-o`). Use a private terminal and protect the decrypted PDF as sensitive.

## Credits

Y.-K. Guo, MIT License
