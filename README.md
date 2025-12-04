import sqlite3

# Conexão com o banco de dados
conn = sqlite3.connect("imc.db")
cursor = conn.cursor()

# Criação da tabela
cursor.execute("""
CREATE TABLE IF NOT EXISTS pacientes (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    peso REAL NOT NULL,
    altura REAL NOT NULL,
    imc REAL NOT NULL,
    classificacao TEXT NOT NULL
)
""")

def calcular_imc(peso, altura):
    imc = peso / (altura ** 2)
    if imc < 18.5:
        classificacao = "Abaixo do peso"
    elif imc < 25:
        classificacao = "Peso normal"
    elif imc < 30:
        classificacao = "Sobrepeso"
    else:
        classificacao = "Obesidade"
    return imc, classificacao

def adicionar_paciente(nome, peso, altura):
    imc, classificacao = calcular_imc(peso, altura)
    cursor.execute("""
    INSERT INTO pacientes (nome, peso, altura, imc, classificacao)
    VALUES (?, ?, ?, ?, ?)
    """, (nome, peso, altura, imc, classificacao))
    conn.commit()
    print(f"Paciente {nome} cadastrado com IMC {imc:.2f} ({classificacao})")

def listar_pacientes():
    cursor.execute("SELECT * FROM pacientes")
    for paciente in cursor.fetchall():
        print(paciente)

# Exemplo de uso
while True:
    print("\n--- Sistema de IMC ---")
    print("1 - Adicionar paciente")
    print("2 - Listar pacientes")
    print("3 - Sair")
    opcao = input("Escolha uma opção: ")

    if opcao == "1":
        nome = input("Nome: ")
        peso = float(input("Peso (kg): "))
        altura = float(input("Altura (m): "))
        adicionar_paciente(nome, peso, altura)
    elif opcao == "2":
        listar_pacientes()
    elif opcao == "3":
        break
    else:
        print("Opção inválida!")
