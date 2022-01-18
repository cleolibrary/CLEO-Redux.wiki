|                                                                                         | GTA III | GTA VC | GTA SA | re3 | reVC | GTA III: DE | GTA VC: DE | GTA SA: DE |
| --------------------------------------------------------------------------------------- | ------- | ------ | ------ | --- | ---- | ----------- | ---------- | ---------- |
| [CS support](https://github.com/cleolibrary/CLEO-Redux#custom-scripts)                  | ✓       | ✓      | ⚠(1)   | ✓   | ✓    | 🗙           | 🗙          | ✓          |
| [JS support](https://github.com/cleolibrary/CLEO-Redux#javascript-support)              | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| [FXT files support](https://github.com/cleolibrary/CLEO-Redux/blob/master/using-fxt.md) | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ✓          |
| [FxtStore](https://github.com/cleolibrary/CLEO-Redux/blob/master/using-fxt.md#fxtstore) | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ⚠(2)       |
| log(...)                                                                                | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| showTextBox(...)                                                                        | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ✓          |
| op(...)                                                                                 | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| version in menu                                                                         | ✓       | ✓      | ✓      | ✓   | ✓    | 🗙           | 🗙          | 🗙          |
| [new custom commands](https://github.com/cleolibrary/CLEO-Redux#custom-commands)        | ✓       | ✓      | 🗙      | ✓   | ✓    | ✓           | ✓          | ✓          |
| usage of custom commands in main.scm                                                    | ✓       | ✓      | ⚠(1)   | ✓   | ✓    | 🗙           | ✓          | ✓          |
| Memory Read and Write                                                                   | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| Memory.Translate                                                                        | 🗙       | 🗙      | 🗙      | ✓   | ✓    | 🗙           | 🗙          | 🗙          |
| Memory.Fn                                                                               | ✓       | ✓      | ✓      | ✓   | ✓    | ⚠(4)        | ⚠(4)       | ⚠(4)       |
| hot reload of cs scripts                                                                | ✓       | ✓      | 🗙      | ✓   | ✓    | 🗙           | 🗙          | ✓          |
| hot reload of js scripts                                                                | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |
| hot reload of fxt files                                                                 | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | 🗙          | ✓          |
| scm log                                                                                 | ✓       | ✓      | 🗙(3)   | ✓   | ✓    | ✓           | ✓          | ✓          |
| VS Code typings                                                                         | ✓       | ✓      | ✓      | ✓   | ✓    | ✓           | ✓          | ✓          |

---

- ⚠(1) - only with [CLEO 4 library](https://github.com/cleolibrary/CLEO4)
- ⚠(2) - GTA SA: DE does not support private FXT storage, all scripts use and modify one shared storage
- 🗙(3) - available as [a separate plugin](https://github.com/JuniorDjjr/scrlog)
- ⚠(4) - there is a [known issue](https://github.com/cleolibrary/CLEO-Redux/blob/master/using-memory-64.md#calling-foreign-functions) with floating-point arguments
