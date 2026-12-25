# Estudo de Python — Funções

Registro de prática: 25/12/2026.

## O que são funções?

Funções agrupam instruções reutilizáveis e ajudam a dividir um programa em partes menores.

```python
def calcular_media(notas):
    if not notas:
        return 0
    return sum(notas) / len(notas)

resultado = calcular_media([8, 7.5, 9])
print(f"Média: {resultado:.2f}")
```

## Conceitos praticados

- `def`: declara uma função.
- Parâmetros: recebem os dados usados pela função.
- `return`: devolve o resultado para quem chamou a função.
- Validação: tratar entradas vazias evita erros e resultados inesperados.

## Próximo exercício

Criar uma função que receba uma lista de números e retorne o maior valor, tratando também uma lista vazia.
