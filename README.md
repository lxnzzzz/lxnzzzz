import json
import os
import re
from pathlib import Path

import requests
from dotenv import load_dotenv

PASTA = Path(__file__).parent
load_dotenv(PASTA / "api.env")
CLIENT_ID = os.getenv("CLIENT_ID")
CLIENT_SECRET = os.getenv("CLIENT_SECRET")
ARQUIVO_TOKENS = PASTA / "tokens.json"

link = ""
produto_id = re.search(r"MLB\d+", link).group(0)


def renovar_token(tokens):
    """Troca o refresh_token por um token novo e salva no arquivo."""
    resp = requests.post(
        "https://api.mercadolibre.com/oauth/token",
        data={
            "grant_type": "refresh_token",
            "client_id": CLIENT_ID,
            "client_secret": CLIENT_SECRET,
            "refresh_token": tokens.get("refresh_token"),
        },
        headers={"Accept": "application/json"},
        timeout=20,
    )
    if resp.status_code != 200:
        raise SystemExit(
            f"Não consegui renovar o token ({resp.status_code}): {resp.text}\n"
            "Rode o login_ml.py de novo para autorizar."
        )
    novos = resp.json()
    # O refresh_token muda a cada renovação, então o arquivo precisa ser atualizado
    ARQUIVO_TOKENS.write_text(json.dumps(novos), encoding="utf-8")
    return novos


def consultar(token):
    return requests.get(
        f"https://api.mercadolibre.com/products/{produto_id}",
        headers={"Authorization": f"Bearer {token}"},
        timeout=20,
    )


if not ARQUIVO_TOKENS.exists():
    raise SystemExit("Sem tokens.json. Rode o login_ml.py uma vez.")

tokens = json.loads(ARQUIVO_TOKENS.read_text(encoding="utf-8"))

resp = consultar(tokens["access_token"])

# Se o token expirou, renova sozinho e tenta de novo
if resp.status_code == 401:
    tokens = renovar_token(tokens)
    resp = consultar(tokens["access_token"])

print("Status:", resp.status_code)
if resp.status_code != 200:
    raise SystemExit(resp.text)

dados = resp.json()
print("Nome:", dados.get("name"))
print("Categoria (domínio):", dados.get("domain_id"))
print("Preço:", (dados.get("buy_box_winner") or {}).get("price", "não veio nessa resposta"))
print("Campos disponíveis:", list(dados.keys()))
