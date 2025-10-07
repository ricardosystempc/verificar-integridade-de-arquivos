# verificar-integridade-de-arquivos
Esse código lê uma lista de pares de hashes, separa cada um, remove espaços desnecessários e compara o hash calculado com o esperado. Se forem iguais, mostra ‘Correto’, senão mostra ‘Inválido’. Ele permite validar a integridade de vários arquivos de forma simples e automatizada.
Descrição
Você foi encarregado de criar um sistema simples que verifica a integridade de arquivos, comparando o hash fornecido pelo usuário com o hash real do arquivo. Na função verificar_hashes que irá receber uma lista de hashes e compará-los com os valores esperados para cada arquivo. Seu objetivo é verificar se o hash calculado é igual ao hash esperado.

Entrada
Uma lista de pares de hashes (hash calculado e hash esperado), separados por vírgulas, e cada par separado por ponto e vírgula.

Saída
Para cada par de hashes fornecido, o código imprime o resultado "Correto" ou "Inválido".

Exemplos
A tabela abaixo apresenta exemplos com alguns dados de entrada e suas respectivas saídas esperadas. Certifique-se de testar seu programa com esses exemplos e com outros casos possíveis.

Entrada	Saída
abc123, abc123	Correto
def456, def789	Inválido
123abc, 123abc; 456def,456def	Correto
Correto

O código começa aqui:

def verificar_hashes(lista_hashes):
    for hash_comparacao in lista_hashes:
        hash_calculado, hash_esperado = hash_comparacao.split(",")
        hash_calculado = hash_calculado.strip()
        hash_esperado = hash_esperado.strip()
        if hash_calculado == hash_esperado:
            print("Correto")
        else:
            print("Inválido")

hashes_usuario = input()
lista_hashes = hashes_usuario.split(";")
verificar_hashes(lista_hashes)
---------------------------------

Melhorias

def verificar_hashes(lista_hashes):
    for hash_comparacao in lista_hashes:
        if not hash_comparacao.strip():
            continue  # Ignora entradas vazias
        try:
            hash_calculado, hash_esperado = map(str.strip, hash_comparacao.split(","))
            print("Correto" if hash_calculado == hash_esperado else "Inválido")
        except ValueError:
            print("Entrada inválida, formato esperado: hash1, hash2")

hashes_usuario = input("Digite os pares de hashes: ")
lista_hashes = hashes_usuario.split(";")
verificar_hashes(lista_hashes)
