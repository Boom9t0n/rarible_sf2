Требованияbash

pip install web3 requests python-dotenv

Создайте файл .env:env

PRIVATE_KEY=ваш_приватный_ключ_от_кошелька
PINATA_API_KEY=ваш_pinata_jwt_или_api_key
PINATA_SECRET=ваш_pinata_secret

Зарегистрируйтесь на https://pinata.cloud → получите JWT
Код: rarible_lazy_mint.pypython

import os
import requests
import json
from web3 import Web3
from dotenv import load_dotenv
import time

load_dotenv()

# === Настройки ===
WALLET_PRIVATE_KEY = os.getenv('PRIVATE_KEY')
PINATA_JWT = os.getenv('PINATA_API_KEY')  # или используйте API Key + Secret

# Rarible API
RARIBLE_API = "https://api.rarible.org/v0.1"
CHAIN = "POLYGON"  # или ETHEREUM
CREATOR_ADDRESS = Web3.to_checksum_address(Web3(Web3.HTTPProvider()).eth.account.from_key(WALLET_PRIVATE_KEY).address)

# Файл NFT
IMAGE_PATH = "nft_image.png"  # замените на ваш файл
NFT_NAME = "Мой Крутой NFT #1"
NFT_DESCRIPTION = "Это тестовый NFT, созданный через Python скрипт!"

# === Шаг 1: Загрузка изображения на IPFS ===
def upload_to_ipfs(file_path):
    url = "https://api.pinata.cloud/pinning/pinFileToIPFS"
    headers = {
        "Authorization": f"Bearer {PINATA_JWT}"
    }
    files = {'file': open(file_path, 'rb')}
    data = {
        'pinataMetadata': json.dumps({'name': os.path.basename(file_path)})
    }
    response = requests.post(url, headers=headers, files=files, data=data)
    if response.status_code == 200:
        ipfs_hash = response.json()['IpfsHash']
        return f"ipfs://{ipfs_hash}"
    else:
        raise Exception(f"IPFS upload failed: {response.text}")

# === Шаг 2: Создание метаданных и загрузка на IPFS ===
def create_metadata(image_uri):
    metadata = {
        "name": NFT_NAME,
        "description": NFT_DESCRIPTION,
        "image": image_uri,
        "attributes": [
            {"trait_type": "Rarity", "value": "Epic"},
            {"trait_type": "Created By", "value": "Python Script"}
        ]
    }
    url = "https://api.pinata.cloud/pinning/pinJSONToIPFS"
    headers = {
        "Authorization": f"Bearer {PINATA_JWT}",
        "Content-Type": "application/json"
    }
    response = requests.post(url, headers=headers, json={
        "pinataMetadata": {"name": "metadata.json"},
        "pinataContent": metadata
    })
    if response.status_code == 200:
        return f"ipfs://{response.json()['IpfsHash']}"
    else:
        raise Exception("Metadata upload failed")

# === Шаг 3: Создание Lazy Mint заказа через Rarible API ===
def create_lazy_mint(metadata_uri):
    url = f"{RARIBLE_API}/orders/sell"
    
    order = {
        "make": {
            "assetType": {
                "assetClass": "ERC721",
                "contract": "0x0000000000000000000000000000000000000000",  # будет заполнено Rarible
                "tokenId": "0"  # Lazy mint — ID генерируется при покупке
            },
            "value": "1"
        },
        "take": {
            "assetType": {
                "assetClass": "ETH"
            },
            "value": Web3.to_wei(0.05, 'ether')  # Цена: 0.05 MATIC
        },
        "type": "RARIBLE_V2",
        "data": {
            "dataType": "RARIBLE_V2_DATA_V2",
            "payouts": [],
            "originFees": [],
            "isMakeFill": False
        },
        "salt": str(int(time.time() * 1000)),
        "uri": metadata_uri,
        "creator": CREATOR_ADDRESS,
        "chainId": 137 if CHAIN == "POLYGON" else 1,
        "signature": ""  # будет добавлено ниже
    }

    # Подписываем заказ
    w3 = Web3()
    account = w3.eth.account.from_key(WALLET_PRIVATE_KEY)

    # Формируем типизированные данные (EIP-712)
    domain = {
        "name": "Exchange",
        "version": "2",
        "chainId": 137 if CHAIN == "POLYGON" else 1,
        "verifyingContract": "0x4f3f2C7dA37eB2a44B3D0A1D3F7D8D3F7E3F7E3F"  # Rarible Proxy (пример)
    }
    # В реальности нужно использовать точный тип и структуру — лучше использовать @rarible/sdk
    # Здесь упрощённо — используем raw hash

    message_hash = w3.solidity_keccak(
        ['address', 'uint256', 'uint256', 'bytes32'],
        [CREATOR_ADDRESS, order['salt'], order['take']['value'], w3.to_bytes(hexstr=metadata_uri)]
    )
    signed = account.sign_message(w3.eth.account.encode_defunct(message_hash))
    order['signature'] = signed.signature.hex()

    # Отправляем заказ
    headers = {"Content-Type": "application/json"}
    response = requests.post(url, json=order, headers=headers)
    if response.status_code in [200, 201]:
        result = response.json()
        print("NFT успешно выставлен на Lazy Mint!")
        print(f"Ссылка: https://rarible.com/token/polygon/{result['id']}?tab=overview")
        return result
    else:
        print("Ошибка:", response.text)
        return None

# === Основной запуск ===
if __name__ == "__main__":
    if not os.path.exists(IMAGE_PATH):
        print(f"Файл {IMAGE_PATH} не найден!")
    else:
        print("1. Загрузка изображения на IPFS...")
        image_uri = upload_to_ipfs(IMAGE_PATH)
        print(f"Изображение: {image_uri}")

        print("2. Создание метаданных...")
        metadata_uri = create_metadata(image_uri)
        print(f"Метаданные: {metadata_uri}")

        print("3. Создание Lazy Mint заказа...")
        result = create_lazy_mint(metadata_uri)

        if result:
            print("\nГотово! Ваш NFT на Rarible (Lazy Mint).")
            print("Покупатель заплатит за минт при покупке.")

Как использовать:Подготовьте изображение: nft_image.png (до 100 МБ)
Заполните .env
Запустите:

bash

python rarible_lazy_mint.py

