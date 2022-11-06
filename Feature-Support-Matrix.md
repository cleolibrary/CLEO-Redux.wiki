|                                                                                         | III | VC  | SA   | re3 (32 bit) | re3 (64 bit) | reVC (32 bit) | reVC (64 bit) | Bully | IV  | III: DE | VC: DE | SA: DE | Unknown |
| --------------------------------------------------------------------------------------- | --- | --- | ---- | ------------ | ------------ | ------------- | ------------- | ----- | --- | ------- | ------ | ------ | ------- |
| [CS support](https://re.cleo.li/docs/en/compiled-scripts.html)                  | ✓   | ✓   | ⚠(1) | ✓            | ✗            | ✓             | ✗             | ✗     | ✗   | ✗       | ✗      | ✓      | ✗       |
| [JS support](https://re.cleo.li/docs/en/javascript.html)              | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✓   | ✓       | ✓      | ✓      | ✓       |
| [FXT files support](https://re.cleo.li/docs/en/using-fxt.html#static-fxt-files) | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✗   | ✓       | ✗      | ✓      | ✗       |
| [FxtStore](https://re.cleo.li/docs/en/using-fxt.html#fxtstore) | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ⚠(2)  | ✗   | ⚠(2)    | ✗      | ⚠(2)   | ✗       |
| log(...)                                                                                | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✓   | ✓       | ✓      | ✓      | ✓       |
| showTextBox(...)                                                                        | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✓   | ✓       | ✗      | ✓      | ✗       |
| version in menu                                                                         | ✓   | ✓   | ✓    | ✓            | ✗            | ✓             | ✗             | ✗     | ✗   | ✗       | ✗      | ✗      | ✗       |
| usage of custom commands in main.scm                                                    | ✓   | ✓   | ✗    | ✓            | ✗            | ✓             | ✗             | ✗     | ✗   | ✗       | ✗      | ✓      | ✗       |
| Memory (Read, Write, Call)                                                              | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✓   | ✓       | ✓      | ✓      | ✓       |
| Memory.Translate                                                                        | ✗   | ✗   | ✗    | ✓            | ✓            | ✓             | ✓             | ✗     | ✗   | ✗       | ✗      | ✗      | ✗       |
| hot reload of cs scripts                                                                | ✓   | ✓   | ✗    | ✓            | ✗            | ✓             | ✗             | ✗     | ✗   | ✗       | ✗      | ✓      | ✗       |
| hot reload of js scripts                                                                | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✓   | ✓       | ✓      | ✓      | ✓       |
| hot reload of fxt files                                                                 | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✗   | ✓       | ✗      | ✓      | ✗       |
| VS Code typings                                                                         | ✓   | ✓   | ✓    | ✓            | ✓            | ✓             | ✓             | ✓     | ✓   | ✓       | ✓      | ✓      | ✓       |

---

### Legend

- ✓ - feature is supported
- ✗ - feature is unsupported
- ⚠(1) - feature is supported only with [CLEO 4 library](https://github.com/cleolibrary/CLEO4) installed
- ⚠(2) - this game doesn't support a [private FXT storage](https://re.cleo.li/docs/en/using-fxt.html#fxtstore), all scripts use and modify one shared storage
