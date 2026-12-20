# DIO-agent-cybersecurity-
Agente de IA criado pela DIO para apoiar seus estudos, especificamente em ciber-seguranca.

O agente foi adicionado com uma nova SKILL e um app.py para testar sua capacidade nova, um app.py intencionalmente mal feito foi feito nesse experimento

import sqlite3

def fazer_login(usuario, senha):
    conexao = sqlite3.connect('banco_de_dados.db')
    cursor = conexao.cursor()

    query = f"SELECT * FROM usuarios WHERE username = '{usuario}' AND password = '{senha}'"

    cursor.execute(query)
    resultado = cursor.fetchone()
    conexao.close()

    if resultado:
        return "Acesso Permitido!"
    else:
        return "Acesso Negado."
<img width="876" height="378" alt="image" src="https://github.com/user-attachments/assets/df4cc63e-2cdf-4ec5-8930-e95c50d88043" />


Passando para o Agente foi solicitado "Atue como um Especialista em AppSec. Leia o arquivo app.py nesta pasta. Identifique se existe alguma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspondente no MITRE ATT&CK e reescreva o código corrigindo a falha de forma segura"

O Agente retorno

│  import sqlite3
│
│ -def fazer_login(usuario, senha):
│ -    conexao = sqlite3.connect('banco_de_dados.db')
│ -    cursor = conexao.cursor()
│
│ -    query = f"select * FROM usuarios WHERE usuario = '{usuario}' AND senha = '{senha}'"
│ -
│ -    cursor.execute(query)
│ -    resultado = cursor.fetchone()
│ -    conexao.close()
│ +def fazer_login(usuario: str, senha: str) -> str:
│ +    conexao = sqlite3.connect("banco_de_dados.db")
│ +    try:
│ +        resultado = conexao.execute(
│ +            "SELECT 1 FROM usuarios WHERE usuario = ? AND senha = ? LIMIT 1",
│ +            (usuario, senha),
│ +        ).fetchone()
│ +    finally:
│ +        conexao.close()
│
│      if resultado:
│          return "Acesso Permitido!"
│ -    else:
│ -        return "Acesso Negado."
<img width="799" height="542" alt="image" src="https://github.com/user-attachments/assets/6e16b205-6171-4d72-8847-7c0c2f27680f" />

O "persona.md" do Agente foi adicionado com uma "Especializacao em Seguranca"

<img width="770" height="241" alt="image" src="https://github.com/user-attachments/assets/4d90c9d2-3666-4c66-9bcd-32e15a03dec2" />

Raiz: https://github.com/digitalinnovationone/dio-agent
