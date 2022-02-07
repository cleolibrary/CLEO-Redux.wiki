|                                                                                         | III | VC | SA | re3 | reVC | III: DE | VC: DE | SA: DE |
| --------------------------------------------------------------------------------------- | ------- | ------ | ------ | --- | ---- | ----------- | ---------- | ---------- |
| [CS support](https://github.com/cleolibrary/CLEO-Redux#custom-scripts)                  | ✓       | ✓      | ⚠(1)   | ✓   | ✓    | 🗙           | 🗙          | ✓          |
| [JS support](https://github.com/cleolibrary/CLEO-Redux#javascript-support)              | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| [FXT files support](https://github.com/cleolibrary/CLEO-Redux/blob/master/using-fxt.md) | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ✓          |
| [FxtStore](https://github.com/cleolibrary/CLEO-Redux/blob/master/using-fxt.md#fxtstore) | ✓       | ✓      | ✓      | ✓   | ✓    | ⚠(2)           | 🗙          | ⚠(2)       |
| log(...)                                                                                | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| showTextBox(...)                                                                        | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ✓          |
| op(...)                                                                                 | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| version in menu                                                                         | ✓       | ✓      | ✓      | ✓   | ✓    | 🗙           | 🗙          | 🗙          |
| [new custom commands](https://github.com/cleolibrary/CLEO-Redux#custom-commands)        | ✓       | ✓      | 🗙      | ✓   | ✓    | ✓           | ✓          | ✓          |
| usage of custom commands in main.scm                                                    | ✓       | ✓      | ⚠(1)   | ✓   | ✓    | 🗙           | 🗙          | ✓          |
| Memory Read and Write                                                                   | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| Memory.Translate                                                                        | 🗙       | 🗙      | 🗙      | ✓   | ✓    | 🗙           | 🗙          | 🗙          |
| Memory.Fn                                                                               | ✓       | ✓      | ✓      | ✓   | ✓    | ✓        | ✓       | ✓       |
| hot reload of cs scripts                                                                | ✓       | ✓      | 🗙      | ✓   | ✓    | 🗙           | 🗙          | ✓          |
| hot reload of js scripts                                                                | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| hot reload of fxt files                                                                 | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ✓          |
| scm log                                                                                 | ✓       | ✓      | 🗙(3)   | ✓   | ✓    | ✓           | ✓          | ✓          |
| VS Code typings                                                                         | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |

---

### Legend
- ✓ - feature is supported
- 🗙 - feature is unsupported
- ⚠(1) - feature is supported only with [CLEO 4 library](https://github.com/cleolibrary/CLEO4) installed
- ⚠(2) - GTA III: DE and GTA SA: DE do not support private FXT storage, all scripts use and modify one shared storage
- 🗙(3) - available as [a separate plugin](https://github.com/JuniorDjjr/scrlog)
