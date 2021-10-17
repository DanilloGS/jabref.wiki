## Métodos
 
### addDotIfAbbreviation

|D  |Condição                                  |Situação para True                                  |Situação para False                               |
|---|------------------------------------------|----------------------------------------------------|--------------------------------------------------|
|40 |name == null                              |Nome igual a nulo                                   |Nome diferente de nulo                            |
|40 |name == tamanho 0                         |Nome vazio                                          |Nome diferente de vazio                           |
|44 |name tamanho ==  1                        |Tamanho do nome deve ser igual a 1                  |Tamanho do nome diferente de 1                    |
|44 |char == letra                             |O char deve ser uma letra                           |Quando char for diferente de uma letra            |
|44 |Letra maiuscula maiuscula                 |A letra deve ser maiúscula                          |Quando a letra for minuscula                      |
|51 |i < tamanho da palavra                    |Enquanto i < tamanho da palavra                     |Quando i == tamanho palavra                       |
|52 |Posição atual maior que 0                 |Pega a letra correspondente a posição i-1           |Só quando for a primeira letra do nome            |
|58 |currentChar == .                          |Se o char atual for um .                            |Se char for diferente de um .                     |
|60 |i + 1 < tamanho do nome                   |O valor de i + 1 deve ser menor que tamanho do nome |A posição de i + 1 for igual ao tamanho do nome   |
|60 |Letra na posição i + 1 é maiúscula        |O char na posição i + 1 deve ser uma letra maiúscula|Se o char for uma letra minuscula ou não for letra|
|66 |Char atual deve ser uma letra             |O char deve ser uma letra                           |Char diferente de letra                           |
|66 |Char atual deve ser maiúsculo             |O char deve ser uma letra maiúscula                 |O char deve ser uma letra minuscula               |
|72 |O último char do nome deve ser uma letra  |O char deve ser uma letra                           |Char diferente de letra                           |
|72 |O último char do nome deve ser maiúsculo  |O char deve ser uma letra maiúscula                 |O char deve ser uma letra minuscula               |
|77 |Posição i + 1 maior que o nome            |Quando i + 1 maior ou igual que o nome              |Quando i + 1 menor que o nome                     |
|84 |Char na posição i + 1 igual -             |Quando o char for igual a -                         |Quando o char for diferente de -                  |
|89 |Char na posição i + 1 igual .             |Quando o char for igual a .                         |Quando o char for diferente de .                  |
|98 |Posição j menor que o restante da palavra |Enquanto posição j menor que tamanho da palavra     |Quando j igual ao tamanho do restante da palavra   |
|100|Char na posição j é um espaço em branco   |Quando char igual a um espaço em branco             |Quando char diferente a um espaço em branco       |
|100|Ou char na posição j é um -               |Quando char igual a -                               |Quando char diferente a -                         |
|100|Ou char na posição j é um ~               |Quando char igual a ~                               |Quando char diferente a ~                         |
|100|Ou char na posição j é um .               |Quando char igual a .                               |Quando char diferente a .                         |
|106|O char não deve ser uma letra             |Char diferente de letra                             |O char deve ser uma letra                         |
|106|O char não deve ser uma letra maiúscula   |O char deve ser uma letra minuscula                 |O char deve ser uma letra maiúscula               |
|111|Próxima palavra começa com letra maiúscula|O primeiro char deve ser maiúsculo                  |O primeiro char deve ser minusculo                |
|112|O char seguinte é um espaço               |O char deve ser um espaço                           |O char deve ser diferente de espaço               |

### latexFree
|D  |Condição                                  |Situação para True                                  |Situação para False                               |
|---|------------------------------------------|----------------------------------------------------|--------------------------------------------------|
|364|Se latexFreeAuthor for null               |Quando latexFreeAuthor igual a nulo                 |Quando latexFreeAuthor diferente de nulo          |

### getNameForAlphabetization
|D  |Condição                                  |Situação para True                                  |Situação para False                               |
|---|------------------------------------------|----------------------------------------------------|--------------------------------------------------|
|354|Tamanho do nome > 0                       |Enquanto tamanho maior que 0                        |Quando tamanho igual a 0                          |
|354|Char na posição 0 igual a {               |Enquanto char 0 igual a {                           |Quando char 0 diferente de {                      |


* **Obs.**: Métodos com condições booleanas e privados não foram documentados

