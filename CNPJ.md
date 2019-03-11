CNPJ é a sigla para Cadastro Nacional da Pessoa Jurídica. É necessário fazer o CNPJ antes do início de qualquer atividade comercial.  O CNPJ é o número que identifica uma empresa mediante a Receita Federal.

Links para entender como funciona o algoritmo de validação e geração do CNPJ:
- [Algoritmo do CNPJ](https://www.geradorcnpj.com/algoritmo_do_cnpj.htm)

# A Classe
Agora uma breve explicação de como usar a classe de CNPJ.

## Importando
Para importar no seu código:
```py
from validate_docbr import CNPJ
```

## Declarando
```py
cnpj = CNPJ()
```

## Métodos
Uma breve descrição dos métodos presentes na classe de CNPJ.

### generate
Esse método gera um CNPJ aleatório e o retorna em formato de `string` de 14 caracteres.
```py
new_cnpj = cnpj.generate()
```

### validate
Esse método serve para verificar se um CNPJ é válido ou não. Retorna `True` ou `False`.
```py
cnpj.validate('01234567890123')
```












