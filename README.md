# ================================
# Importação de bibliotecas
# ================================
import pandas as pd
import os
# ================================
# Base de conhecimento
# ================================

base_referencias = {
    "meio ambiente": [
        "Google Acadêmico",
        "ONU Meio Ambiente",
        "IBGE",
        "SciELO"
    ],
    "tecnologia": [
        "Google Acadêmico",
        "IEEE Xplore",
        "Portal de Periódicos CAPES"
    ],
    "saude": [
        "SciELO",
        "Ministério da Saúde",
        "Organização Mundial da Saúde (OMS)"
    ],
    "educacao": [
        "SciELO",
        "INEP",
        "Portal de Periódicos CAPES"
    ],
    "quimica": [
        "SciELO",
        "Revista Química Nova",
        "Google Acadêmico"
    ],
    "historia": [
        "Biblioteca Nacional Digital",
        "SciELO",
        "Google Acadêmico"
    ]
}

# Convertendo dicionário em DataFrame (como no PDF)
df_base = pd.DataFrame(dict([(k, pd.Series(v)) for k, v in base_referencias.items()]))

print("\n=== Base de conhecimento carregada ===")
print(df_base)

# ================================
# Função de recomendação
# ================================

def recomendar_referencias(tema):
    tema = tema.lower().strip()

    print("\nTema informado:", tema)

    for area in base_referencias:
        if area in tema:
            print("\n Área reconhecida:", area.title())
            print("\n Referências recomendadas:")
            for ref in base_referencias[area]:
                print(f"- {ref}")
            return

    # Caso não encontre
    print("\n Tema não encontrado na base.")
    print("Sugestão: utilize:")
    print("- Google Acadêmico")
    print("- SciELO")

# ================================
# Programa principal
# ================================

while True:
  print("\n=== Assistente Inteligente de Referências Acadêmicas ===")
  tema_usuario = input("Digite o tema do seu trabalho: ")
  recomendar_referencias(tema_usuario)

  input()
  os.system('cls')
