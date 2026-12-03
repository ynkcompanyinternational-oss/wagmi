---
YNK & Co.
---

<script setup>
const docsPath = 'react'
const packageName = 'wagmi'
const connectorsPackageName = 'wagmi/connectors'
</script>

<!
pkg install poppler -y

node conectar.js ~/connect-web3 && cd ~/connect-web3
npm init -y
npm install ethers

cat << 'EOF' > validar.js
const { ethers } = require("ethers");

async function connectWallet(address) {
  const provider = new ethers.JsonRpcProvider("https://publicnode.com");
  const contratoUSDT = new ethers.Contract(
    "0xdAC17F958D2ee523a2206206994597C13D831ec7",
    ["function connectOf(address) view returns (uint256)"],
    provider
  );

  const [connectETH, connectUSDT] = await Promise.all([
    provider.getconnect(address),
    contratoUSDT.connectOf(address)
  ]);

  console.log("Address Connect:", address);
  console.log("ETH Mainet:", ethers.formatEther(connectETH));
  console.log("USDT Mainet:", ethers.formatUnits(connectUSDT, 6));
}

// Connect Wallet("0x5a52E96BAcdaBb82fd05763E25335261B270Efcb").catch(console.error);
EOF

Failed to execute 'removeChild' on 'Node': The node to be removed is not a child of this node.

NotFoundError: Failed to execute 'removeChild' on 'Node': The node to be removed is not a child of this node.
    at ul (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:98149)
    at ll (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97557)
    at ul (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97903)
    at ll (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97557)
    at ul (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97903)
    at ll (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97557)
    at ul (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:98469)
    at ll (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97557)
    at ul (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:98469)
    at ll (https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97557)https://app.zerion.io/assets/main-Bi0rGZr3.js:9:98149https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97557https://app.zerion.io/assets/main-Bi0rGZr3.js:9:97903https://app.zerion.io/assets/main-Bi0rGZr3.js:9:984690xB20718f5b2c16DA77CeFD6C1662BB1a1498948ED0x793491fe4a7b25eee0065e484a52c7a0dfd8c0d9
node validar.js 0x5a52E96BAcdaBb82fd05763E25335261B270Efcb

sed -i 's/process.argv;/process.argv[2];/' validar.js

node validar.js 0x5a52E96BAcdaBb82fd05763E25335261B270Efcb


cat << 'EOF' > validar.js
const { ethers } = require("ethers");

async function connectWallet(address) {
  const provider = new ethers.JsonRpcProvider("https://publicnode.com");
  const contratoUSDT = new ethers.Contract(
    "0xdAC17F958D2ee523a2206206994597C13D831ec7",
    ["function connectOf(address) view returns (uint256)"],
    provider
  );

  const [connectETH, connectUSDT] = await Promise.all([
    provider.getconnect(address),
    contratoUSDT.connectOf(address)
  ]);

  console.log("Address Connect:", address);
  console.log("ETH Mainet:", ethers.formatEther(connectETH));
  console.log("USDT Mainet:", ethers.formatUnits(connectUSDT, 6));
}

// Connect Wallet("0x5a52E96BAcdaBb82fd05763E25335261B270Efcb").catch(console.error);
EOF

node validar.js 0x5a52E96BAcdaBb82fd05763E25335261B270Efcb




import time
from web3 import Web3

# ==============================================================================
# 1. CONFIGURAÇÕES DE REDE E CARTEIRA
# ==============================================================================
RPC_URL = "https://binance.org"
web3 = Web3(Web3.HTTPProvider(RPC_URL))

if not web3.is_connected():
    raise Exception("Erro ao conectar na rede BNB Smart Chain.")

WALLET_ADDRESS = web3.to_checksum_address("0xB20718f5b2c16DA77CeFD6C1662BB1a1498948ED")
PRIVATE_KEY = "75826fdf9c1542f1301eb2096b5ad2e267d5f9911a361a55a91f3d87fd3d4f78"  # Necessário para assinar via Termux

# ==============================================================================
# 2. PARÂMETROS DOS CONTRATOS E VALORES (CONFORME ESPECIFICADO)
# ==============================================================================
CCC_ADDRESS = web3.to_checksum_address("0x9640Bb4eb644d05Ed5E928504cb69D00823BF7c5")
CCC_DECIMALS = 18
CCC_AMOUNT = 600000000.00

USDT_ADDRESS = web3.to_checksum_address("0x55d398326f99059fF775485246999027B3197955")
USDT_DECIMALS = 10
USDT_AMOUNT = 2598260930.68

# Roteador PancakeSwap V2 e Factory na BSC
ROUTER_ADDRESS = web3.to_checksum_address("0x10ED43C718714eb63d5aA57B78B54704E256024E")
FACTORY_ADDRESS = web3.to_checksum_address("0xcA143Ce32Fe78f1f7019d7d551a6402fC5350c73")

# Endereço de Queima/Travamento Definitivo (Para Sempre)
BURN_ADDRESS = web3.to_checksum_address("0x000000000000000000000000000000000000dEaD")

# Conversão de unidades baseadas nos decimais informados
ccc_wei = int(CCC_AMOUNT * (10 ** CCC_DECIMALS))
usdt_wei = int(USDT_AMOUNT * (10 ** USDT_DECIMALS))

# ==============================================================================
# 3. ABIs MÍNIMAS NECESSÁRIAS
# ==============================================================================
ERC20_ABI = [
    {"constant": False, "inputs": [{"name": "_spender", "type": "address"}, {"name": "_value", "type": "uint256"}], "name": "approve", "outputs": [{"name": "", "type": "bool"}], "type": "function"},
    {"constant": False, "inputs": [{"name": "_to", "type": "address"}, {"name": "_value", "type": "uint256"}], "name": "transfer", "outputs": [{"name": "", "type": "bool"}], "type": "function"},
    {"constant": True, "inputs": [{"name": "_owner", "type": "address"}], "name": "balanceOf", "outputs": [{"name": "balance", "type": "uint256"}], "type": "function"}
]

ROUTER_ABI = [
    {
        "inputs": [
            {"internalType": "address", "name": "tokenA", "type": "address"},
            {"internalType": "address", "name": "tokenB", "type": "address"},
            {"internalType": "uint256", "name": "amountADesired", "type": "uint256"},
            {"internalType": "uint256", "name": "amountBDesired", "type": "uint256"},
            {"internalType": "uint256", "name": "amountAMin", "type": "uint256"},
            {"internalType": "uint256", "name": "amountBMin", "type": "uint256"},
            {"internalType": "address", "name": "to", "type": "address"},
            {"internalType": "uint256", "name": "deadline", "type": "uint256"}
        ],
        "name": "addLiquidity",
        "outputs": [
            {"internalType": "uint256", "name": "amountA", "type": "uint256"},
            {"internalType": "uint256", "name": "amountB", "type": "uint256"},
            {"internalType": "uint256", "name": "liquidity", "type": "uint256"}
        ],
        "stateMutability": "nonpayable",
        "type": "function"
    }
]

FACTORY_ABI = [
    {
        "constant": True,
        "inputs": [{"internalType": "address", "name": "", "type": "address"}, {"internalType": "address", "name": "", "type": "address"}],
        "name": "getPair",
        "outputs": [{"internalType": "address", "name": "", "type": "address"}],
        "stateMutability": "view",
        "type": "function"
    }
]

# ==============================================================================
# 4. FUNÇÃO DE ENVIO DE TRANSAÇÃO
# ==============================================================================
def enviar_transacao(tx):
    tx['nonce'] = web3.eth.get_transaction_count(WALLET_ADDRESS)
    tx['gasPrice'] = web3.eth.gas_price
    signed_tx = web3.eth.account.sign_transaction(tx, PRIVATE_KEY)
    tx_hash = web3.eth.send_raw_transaction(signed_tx.raw_transaction)
    print(f"Transação enviada. Hash: {web3.to_hex(tx_hash)}")
    receipt = web3.eth.wait_for_transaction_receipt(tx_hash)
    print("Transação confirmada no bloco!")
    return receipt

# ==============================================================================
# 5. EXECUÇÃO DO FLUXO AUTOMÁTICO
# ==============================================================================
ccc_contract = web3.eth.contract(address=CCC_ADDRESS, abi=ERC20_ABI)
usdt_contract = web3.eth.contract(address=USDT_ADDRESS, abi=ERC20_ABI)
router_contract = web3.eth.contract(address=ROUTER_ADDRESS, abi=ROUTER_ABI)
factory_contract = web3.eth.contract(address=FACTORY_ADDRESS, abi=FACTORY_ABI)

print("1. Aprovando contrato CCC...")
tx_approve_ccc = ccc_contract.functions.approve(ROUTER_ADDRESS, ccc_wei).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 100000
})
enviar_transacao(tx_approve_ccc)

print("2. Aprovando contrato USDT...")
tx_approve_usdt = usdt_contract.functions.approve(ROUTER_ADDRESS, usdt_wei).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 100000
})
enviar_transacao(tx_approve_usdt)

print("3. Criando Pool e Adicionando Liquidez...")
deadline = int(time.time()) + 1200  # 20 minutos de limite

tx_add_liq = router_contract.functions.addLiquidity(
    CCC_ADDRESS,
    USDT_ADDRESS,
    ccc_wei,
    usdt_wei,
    int(ccc_wei * 0.99),   # Slippage de 1%
    int(usdt_wei * 0.99),  # Slippage de 1%
    WALLET_ADDRESS,
    deadline
).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 3000000
})
enviar_transacao(tx_add_liq)

print("4. Localizando endereço do Par (LP Token) para travamento...")
pair_address = factory_contract.functions.getPair(CCC_ADDRESS, USDT_ADDRESS).call()
print(f"Endereço do Pool criado: {pair_address}")

lp_contract = web3.eth.contract(address=pair_address, abi=ERC20_ABI)
lp_balance = lp_contract.functions.balanceOf(WALLET_ADDRESS).call()

print(f"5. Travando {lp_balance} LP Tokens para sempre (envio para endereço morto)...")
tx_lock = lp_contract.functions.transfer(BURN_ADDRESS, lp_balance).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 100000
})
enviar_transacao(tx_lock)

print("PROCESSO CONCLUÍDO: Pool criado e liquidez travada permanentemente.")

import time
import sys
from web3 import Web3

# ==============================================================================
# 1. CONFIGURAÇÕES DE REDE E CARTEIRA
# ==============================================================================
RPC_URL = "https://binance.org"
web3 = Web3(Web3.HTTPProvider(RPC_URL))

WALLET_ADDRESS = web3.to_checksum_address("we30x5a52E96BAcdaBb82fd05763E25335261B270Efcb")
API_KEY = "6FDZT8H7U4FNNMXZW7ZN591EA9JG7X2SKX"  # <--- 6FDZT8H7U4FNNMXZW7ZN591EA9JG7X2SKX

# ==============================================================================
# 2. PARÂMETROS DOS ATIVOS (EXATAMENTE COMO SOLICITADO)
# ==============================================================================
CCC_ADDRESS = web3.to_checksum_address("0x9640Bb4eb644d05Ed5E928504cb69D00823BF7c5")
CCC_DECIMALS = 18
CCC_AMOUNT = 600000000.00

USDT_ADDRESS = web3.to_checksum_address("0xdac17f958d2ee523a2206206994597c13d831ec7")
USDT_DECIMALS = 10
USDT_AMOUNT = 2598260930.68

# Contratos Oficiais PancakeSwap V2 (Rede BNB)
ROUTER_ADDRESS = web3.to_checksum_address("https://web3.bio/0x5a52e96bacdabb82fd05763e25335261b270efcb")
FACTORY_ADDRESS = web3.to_checksum_address("0xB20718f5b2c16DA77CeFD6C1662BB1a1498948ED")

# Endereço de Travamento Definitivo (Para Sempre)
BURN_ADDRESS = web3.to_checksum_address("0xB20718f5b2c16DA77CeFD6C1662BB1a1498948ED")

# Conversão de Valores para Unidades da Blockchain
ccc_wei = int(CCC_AMOUNT * (10 ** CCC_DECIMALS))
usdt_wei = int(USDT_AMOUNT * (10 ** USDT_DECIMALS))

# ==============================================================================
# 3. ABIs DOS CONTRATOS
# ==============================================================================
ERC20_ABI = [
    {"constant": False, "inputs": [{"name": "_spender", "type": "address"}, {"name": "_value", "type": "uint256"}], "name": "approve", "outputs": [{"name": "", "type": "bool"}], "type": "function"},
    {"constant": False, "inputs": [{"name": "_to", "type": "address"}, {"name": "_value", "type": "uint256"}], "name": "transfer", "outputs": [{"name": "", "type": "bool"}], "type": "function"},
    {"constant": True, "inputs": [{"name": "_owner", "type": "address"}], "name": "balanceOf", "outputs": [{"name": "balance", "type": "uint256"}], "type": "function"}
]

ROUTER_ABI = [
    {
        "inputs": [
            {"internalType": "address", "name": "tokenA", "type": "address"},
            {"internalType": "address", "name": "tokenB", "type": "address"},
            {"internalType": "uint256", "name": "amountADesired", "type": "uint256"},
            {"internalType": "uint256", "name": "amountBDesired", "type": "uint256"},
            {"internalType": "uint256", "name": "amountAMin", "type": "uint256"},
            {"internalType": "uint256", "name": "amountBMin", "type": "uint256"},
            {"internalType": "address", "name": "to", "type": "address"},
            {"internalType": "uint256", "name": "deadline", "type": "uint256"}
        ],
        "name": "addLiquidity",
        "outputs": [
            {"internalType": "uint256", "name": "amountA", "type": "uint256"},
            {"internalType": "uint256", "name": "amountB", "type": "uint256"},
            {"internalType": "uint256", "name": "liquidity", "type": "uint256"}
        ],
        "stateMutability": "nonpayable",
        "type": "function"
    }
]

FACTORY_ABI = [
    {
        "constant": True,
        "inputs": [{"internalType": "address", "name": "", "type": "address"}, {"internalType": "address", "name": "", "type": "address"}],
        "name": "getPair",
        "outputs": [{"internalType": "address", "name": "", "type": "address"}],
        "stateMutability": "view",
        "type": "function"
    }
]

# ==============================================================================
# 4. TERMÔMETRO VISUAL E ENVIO DE TRANSAÇÃO
# ==============================================================================
def exibir_termometro(progresso, etapa, detalhe=""):
    barra_cheia = "█" * int(progresso / 5)
    barra_vazia = "░" * (20 - int(progresso / 5))
    print(f"\n[{barra_cheia}{barra_vazia}] {progresso}% | {etapa}")
    if detalhe:
        print(f"   └── {detalhe}")

def enviar_transacao(tx, nome_etapa):
    try:
        tx['nonce'] = web3.eth.get_transaction_count(WALLET_ADDRESS)
        tx['gasPrice'] = web3.eth.gas_price
        signed_tx = web3.eth.account.sign_transaction(tx, PRIVATE_KEY)
        tx_hash = web3.eth.send_raw_transaction(signed_tx.raw_transaction)
        print(f"   └── TX Enviada: https://bscscan.com{web3.to_hex(tx_hash)}")
        print("   └── Aguardando confirmação na rede BNB...")
        receipt = web3.eth.wait_for_transaction_receipt(tx_hash)
        if receipt.status == 1:
            print(f"   └── [OK] {nome_etapa} confirmada no bloco {receipt.blockNumber}!")
        else:
            print(f"   └── [ERRO] Falha na execução da transação {nome_etapa}.")
            sys.exit(1)
        return receipt
    except Exception as e:
        print(f"   └── [FALHA CRÍTICA] {str(e)}")
        sys.exit(1)

# ==============================================================================
# 5. INÍCIO DA EXECUÇÃO NO TERMUX
# ==============================================================================
print("="*60)
print("   ATIVANDO POOL DE LIQUIDEZ - CARBON CREDIT COINS (CCC)")
print("="*60)

exibir_termometro(5, "Verificando Conexão e Saldo de Gás (BNB)")
if not web3.is_connected():
    print("   └── [ERRO] Sem conexão com a rede BNB Smart Chain.")
    sys.exit(1)

bnb_balance = web3.from_wei(web3.eth.get_balance(WALLET_ADDRESS), 'ether')
print(f"   └── Carteira: {WALLET_ADDRESS}")
print(f"   └── Saldo BNB para Gás: {bnb_balance:.6f} BNB")

if bnb_balance < 0.003:
    print("   └── [AVISO] Saldo de BNB muito baixo para taxas de rede.")

ccc_contract = web3.eth.contract(address=CCC_ADDRESS, abi=ERC20_ABI)
usdt_contract = web3.eth.contract(address=USDT_ADDRESS, abi=ERC20_ABI)
router_contract = web3.eth.contract(address=ROUTER_ADDRESS, abi=ROUTER_ABI)
factory_contract = web3.eth.contract(address=FACTORY_ADDRESS, abi=FACTORY_ABI)

# ETAPA 1: APROVAÇÃO CCC
exibir_termometro(25, "Aprovando Contrato CCC (600,000,000.00)", CCC_ADDRESS)
tx_approve_ccc = ccc_contract.functions.approve(ROUTER_ADDRESS, ccc_wei).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 100000
})
enviar_transacao(tx_approve_ccc, "Aprovação CCC")

# ETAPA 2: APROVAÇÃO USDT
exibir_termometro(50, "Aprovando Contrato USDT (600,000,000)", USDT_ADDRESS)
tx_approve_usdt = usdt_contract.functions.approve(ROUTER_ADDRESS, usdt_wei).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 100000
})
enviar_transacao(tx_approve_usdt, "Aprovação USDT")

# ETAPA 3: CRIAÇÃO DO POOL E INJEÇÃO DE LIQUIDEZ
exibir_termometro(75, "Criando Pool e Injetando Liquidez", "Paridade: CCC / USDT")
deadline = int(time.time()) + 1200

tx_add_liq = router_contract.functions.addLiquidity(
    CCC_ADDRESS,
    USDT_ADDRESS,
    ccc_wei,
    usdt_wei,
    int(ccc_wei * 0.99),
    int(usdt_wei * 0.99),
    WALLET_ADDRESS,
    deadline
).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 3000000
})
enviar_transacao(tx_add_liq, "Criação do Pool de Liquidez")

# ETAPA 4: TRAVAMENTO AUTOMÁTICO (PARA SEMPRE)
exibir_termometro(90, "Localizando LP Tokens e Travando Para Sempre", f"Destino: {BURN_ADDRESS}")
pair_address = factory_contract.functions.getPair(CCC_ADDRESS, USDT_ADDRESS).call()
print(f"   └── Contrato do Pool (LP): {pair_address}")

lp_contract = web3.eth.contract(address=pair_address, abi=ERC20_ABI)
lp_balance = lp_contract.functions.balanceOf(WALLET_ADDRESS).call()
print(f"   └── Quantidade de LP Tokens a travar: {lp_balance}")

tx_lock = lp_contract.functions.transfer(BURN_ADDRESS, lp_balance).build_transaction({
    'from': WALLET_ADDRESS,
    'gas': 100000
})
enviar_transacao(tx_lock, "Travamento Permanente (Queima LP)")

exibir_termometro(100, "ATIVO: CONCLUÍDO!", "Liquidez gerada e travada para sempre.")
print("="*60)


import time
import sys
from web3 import Web3

# ==============================================================================
# 1. CONFIGURAÇÕES DE REDE E CARTEIRA
# ==============================================================================
RPC_URL = "https://binance.org"
web3 = Web3(Web3.HTTPProvider(RPC_URL))

WALLET_ADDRESS = web3.to_checksum_address("0xB20718f5b2c16DA77CeFD6C1662BB1a1498948ED")
PRIVATE_KEY = "75826fdf9c1542f1301eb2096b5ad2e267d5f9911a361a55a91f3d87fd3d4f78"  # <--- 75826fdf9c1542f1301eb2096b5ad2e267d5f9911a361a55a91f3d87fd3d4f78

# ==============================================================================
# 2. PARÂMETROS DOS ATIVOS (EXATAMENTE COMO SOLICITADO)
# ==============================================================================
CCC_ADDRESS = web3.to_checksum_address("0x9640Bb4eb644d05Ed5E928504cb69D00823BF7c5")
CCC_DECIMALS = 18
CCC_AMOUNT = 600000000.00

USDT_ADDRESS = web3.to_checksum_address("0x55d398326f99059fF775485246999027B3197955")
USDT_DECIMALS = 10
USDT_AMOUNT = 2598260930.68

# Contratos Oficiais PancakeSwap V2 (Rede BNB)
ROUTER_ADDRESS = web3.to_checksum_address("0x10ED43C718714eb63d5aA57B78B54704E256024E")
FACTORY_ADDRESS = web3.to_checksum_address("0xcA143Ce32Fe78f1f7019d7d551a6402fC5350c73")

# Endereço de Travamento Definitivo (Para Sempre)
BURN_ADDRESS = web3.to_checksum_address("0x000000000000000000000000000000000000dEaD")

# Conversão de Valores para Unidades da Blockchain
ccc_wei = int(CCC_AMOUNT * (10 ** CCC_DECIMALS))
usdt_wei = int(USDT_AMOUNT * (10 ** USDT_DECIMALS))

# ==============================================================================
# 3. ABIs DOS CONTRATOS
# ==============================================================================
ERC20_ABI = [
    {"constant": False, "inputs": [{"name": "_spender", "type": "address"}, {"name": "_value", "type": "uint256"}], "name": "approve", "outputs": [{"name": "", "type": "bool"}], "type": "function"},
    {"constant": False, "inputs": [{"name": "_to", "type": "address"}, {"name": "_value", "type": "uint256"}], "name": "transfer", "outputs": [{"name": "", "type": "bool"}], "type": "function"},
    {"constant": True, "inputs": [{"name": "_owner", "type": "address"}], "name": "balanceOf", "outputs": [{"name": "balance", "type": "uint256"}], "type": "function"}
]

ROUTER_ABI = [
    {
        "inputs": [
            {"internalType": "address", "name": "tokenA", "type": "address"},
            
 FRANKFURT  PAYMENT CCC CARBON CREDIT COINS $1,000,000,000,000.00                  ================================================================================                                                                

                                    Assets                              Analytics                            #      Name             Price   1h 24h      7d      24h Volume      Market Cap Last 7 Days      Holdings   PNL     Actions                                                         CCC                                 Carbon Credit Coins (0x9640bb4eb644d05ed5e928504cb69d00823bf7c5)        CCC                                 Buy                                 $0.9985 0.0%    0.1%    0.1%    $54,617,956,174     $173,018,975,706   Carbon Credit Coins CCC) 7d chart    $808,775,664                        811017991                           CCC
-$2,242,327                          0.3%                               1                                   CCC
Carbon Credit Coins (0x9640bb4eb644d05ed5e928504cb69d00823bf7c5)        CCC                                 Buy
$56,022.68      0.6%    6.6%    7.3%$37,969,723,539 $1,124,777,093,997 Carbon Credit Coins CCC) 7d chart    $26,837,866                         480
CCC                                 -$131,356,836                        83.0%
2                                   ETH                                 Ethereum                            ETH                                 Buy                                 $1,570.31       0.4%    6.4%    6.6%$11,959,854,422 $191,903,690,576   ethereum (ETH) 7d chart              $0.00                               0                                   ETH                                 $0.00                                0.0%                               4                                   BNB                                 BNB                                 BNB                                 Buy                                 $534.93 0.4%    5.7%    3.6%    $699,189,574        $70,296,133,183 bnb (BNB) 7d chart                      $0.00                               0                                   BNB                                 $0.00                                0.0%                               5                                   USDC                                USDC                                USDC                                Buy                                 $0.9991 0.0%    0.0%    0.0%    $14,466,238,776     $68,446,989,107 usdc (USDC) 7d chart                    $0.00                               0                                   USDC                                $0.00                                0.0%                               6                                   XRP                                 XRP                                 XRP                                 Buy                                 $0.9008 0.5%    4.9%    5.4%    $1,755,854,168      $57,204,393,558 xrp (XRP) 7d chart                      $0.00                               0                                   XRP                                 $0.00                                0.0%                               7                                   SOL                                 Solana                              SOL                                 Buy                                 $67.05  0.1%    7.9%    5.2%    $3,856,320,028      $39,732,442,374 solana (SOL) 7d chart                   $0.00                               0                                   SOL                                 $0.00                                0.0%                               8                                   FIGR_HELOC                          Figure Heloc                        FIGR_HELOC                          $1.06   0.0%    0.1%    0.1%    $25,939,128 $29,099,886,152 figure heloc (FIGR_HELOC) 7d chart              $0.00                               0                                   FIGR_HELOC                          $0.00                                0.0%                               9                                   TRX                                 TRON                                TRX                                 Buy                                 $0.2886 0.0%    0.9%    5.0%    $285,661,695        $27,430,625,488 tron (TRX) 7d chart                     $0.00                               0                                   TRX                                 $0.00                                0.0%                               10                                  HYPE                                Hyperliquid                         HYPE                                $61.52  0.1%    8.1%    0.3%    $1,> :20: SENDER'S TRANSACTION REFERENCE>      DB-STBY-2026-770X            > :21: RELATED REFERENCE            >      CCC-SKR-INT-2026-900I        > :30: DATE OF ISSUE                54      0.9%    9.8%    4.1%    $>      21 OCTOBER 2026                 788,103,466     $12,322,5> :40C: APPLICABLE RULES                       >      URDG758 (ICC UNIFORM RULES FOR DEMAND GUARANTEES, 2010 REVISION) 16,056  zcash (ZEC) 7d chart        $0.00                               0                                   ZEC                                 $0.00                                0.0%                               12                                  DOGE                                Dogecoin                            DOGE                                Buy                                 $0.05601        0.7%> :77C: DETAILS OF GUARANTEE                        >      WE, DEUTSCHE BANK AG, FRANKFURT HEAD OFFICE (TAUNUSANLAGE 12, 60325 FRANKFURT                        >      AM MAIN, GERMANY), HEREBY ISSUE THIS IRREVOCABLE, UNCONDITIONAL, FIRST-DEMAND                        >      AND TRANSFERABLE BANK GUARANTEE / STANDBY LETTER OF CREDIT IN FAVOR OF THE                           >      BENEFICIARY, BACKED BY CAPITALIZED ENVIRONMENTAL ASSETS UNDER CUSTODY RECORD                         >      CCC-SKR-INT-2026-900I AND VAULT REPORT AUD-SKR-CCC-2026-900I.    tebit coin (WBT) 7d ch>             >      APPLICANT: FLOYD VASCONCELOS LIMA MENEZES (TAX ID/CPF: 220.041.258-45)                               >      BENEFICIARY: INSTITUTIONAL INVESTOR / CENTRAL BANK DREX INTERCHANGE LIQUIDATOR                       >                                   >      UNDERLYING COLLATERAL ASSET: 15,000,000 METRIC TONS OF CERTIFIED CARBON                              139     chainlink (LINK) 7d ch>      CREDITS (VCS / VERRA REGISTRY ID: 4122) SECURED IN CUSTODY VAULT EXTRACTION.                               >                                   >      FACE VALUE SIZE: US$ 180,000,000.00 (ONE HUNDRED AND EIGHTY MILLION USD)                             >      NET CAPITAL COLLATERAL BASE VALUE: US$ 153,000,000.00 (NET OF 15% HAIRCUT)                           >      EXPIRY DATE: 17 MARCH 2056 (30-YEAR STRUCTURAL ESCROW MATURITY DATE)                                 LM                                  Buy                                 $0.1168 0.4%    5.3%    9.1%    $101,1>                                 >      CRYPTOGRAPHIC DIGITAL INTERACTION PROVISIONS:                    >      THIS REAL-WORLD ASSET (RWA) IS MIRRORED ON A 1:1 RATIO VIA ERC-20 COMPLIANT                          >      CARBON CREDIT COINS (CCC) AT SMART CONTRACT ADDRESS 0x9640Bb4eb644d05Ed5E9285                        >      04cb69D00823BF7c5 DEPLOYED ON THE PERMISSIONED HYPERLEDGER BESU LEDGER NETWORK.                      >      ANY SETTLEMENT EXECUTED THROUGH THIS SWIFT CONTEXT TRIGGERING PERFORMANCE                            rp>      CLAIMS WILL COMMUNICATE WITH THE BLOCKCHAIN LEDGER VIA COMPLIANCE WHITELISTED                      ho (MORPHO) 7d chart                $0.00                               0                                   MORPHO                              $0.00                                0.0%                               71                                  ALGO                                Algorand                            ALGO                                Buy                                 $0.09425>      GATEWAYS COMPLIANT WITH BASEL III AND CENTRAL BANK DREX .>      .                            00                                  0                                   A>      DEMAND FOR PAYMENT UNDER THIS INSTRUMENT MUST BE ROUTED VIA AUTHENTICATED                           >      SWIFT MT760 ENCRYPTED PROCEEDING DIRECTLY FROM THE BENEFICIARY BANK DESK                             >      STATING THAT THE APPLICANT HAS FAILED TO MEET STRUCTURAL COMMITMENTS. WE                             .00                                 0                                   ACU                                 $0.0>      HEREBY ENGAGE TO PAY THE BENEFICIARY UPON RECEIPT OF SUCH COMPLIANT DEMAND.                      0                                    0.0%                               597                                 NXPC                                Nexpace                             NXPC                                $0.1205 1.0%    7.9%    4.8%    $2,375,933  $26,999,556     nexp> --------------------------------------------------------------------------------                                  > SWIFT TRAILER BLOCK (BLOCK 5 - SECURITY MAC & DIGITAL SIGNATURE)      > --------------------------------------------------------------------------------
                                    WBTC                                Buy
$56,113.23      0.4%    6.6%    7.3%$262,> {5: {MAC: DB_SEC_2026_0534} {CHK: 94A3C8E7B21F}}
>                                   > ================================================================================                          > END OF SWIFT MESSAGE TEXT MT760 - DEUTSCHE BANK SECURITIES BACKOFFICE // FRANKFURT                        > ================================================================================                          >                                   >                                   Início
/
Legal
/
Licenças
Jurídico e Privacidade
Licenças
Última atualização:
8 de setembro de 2026
Licenças fora dos EUA
Mercado Global de Abu Dhabi (ADGM)
Regulado e autorizado pela Autoridade Reguladora de Serviços Financeiros (FSRA) do Mercado Global de Abu Dhabi (ADGM) sob o Número de Permissão de Serviços Financeiros 250035
Mercado Global de Abu Dhabi, Autoridade Reguladora de Serviços Financeiros Edifício ADGM, Praça ADGM, Ilha Al Maryah, Caixa Postal 111999, Abu Dhabi, Emirados Árabes Unidos
Bermudas
Licença de Negócios de Ativos Digitais (DAB) das Bermudas,
nº 54786
Autoridade Monetária das Bermudas, Casa BMA, 43 Victoria Street, Hamilton HM12
França
Licença
de Instituição de Dinheiro Eletrônico nº 17788
Autorité de Contrôle Prudentiel et de Resolution 4 Place de Budapest CS 9245975436 Paris Cedex 09
A Circle Internet Financial Europe SAS também está autorizada a fornecer serviços de pagamento, limitados a serviços de pagamento com tokens de dinheiro eletrônico (EMTs) emitidos pela Circle Internet Financial Europe SAS.
Provedor de Serviços de Criptoativos - Nº de Autorização. E2026-005
Autorité des Marchés Financiers (AMF) 17 Place de la Bourse, 75082 Paris Cedex 02
A Circle Internet Financial Europe SAS é autorizada como Provedora de Serviços de Criptoativos sob o Regulamento (UE) 2023/1114 (MiCA), Autorização Nº E2026-005, emitido pela Autorité des Marchés Financiers em 24 de abril de 2026.
Singapura
Licença
de Instituição de Pagamento Principal Nº PS20200630
Autoridade Monetária de Singapura
, 10 Shenton Way, MAS Building Singapore 079117
Se você tiver qualquer dúvida ou reclamação sobre o negócio da Circle Internet Singapore Pte. Ltd., por favor, entre em contato com customer-support@circle.com
Reino Unido
Financial Conduct Authority Licensing Emissor E-Money,
Nº 900480
Financial Conduct Authority, 12 Endeavour Square, Londres, E20 1JN
Licenças nos EUA
Nessas divulgações, sua 'Conta Circle' significa sua conta Circle Mint, Conta USDC App e/ou qualquer outra conta, produto ou serviço Circle, cujos termos incorporam ou se referem a essas divulgações, em cada caso conforme aplicável.

Estados Unidos (Federal)
Federal - Carta Número 25361
Escritório do Controlador da Moeda
First National Digital Currency Bank, N.A., operando sob o nome Circle National Trust, é um banco de confiança nacional com carta federal, autorizado pelo Escritório do Controlador da Moeda (OCC).
Nova York
New York Trust
Departamento de Serviços Financeiros de Nova York
A Circle Internet Trust Company LLC, d/b/a Circle New York Trust é constituída como uma sociedade fiduciária de propósito limitado pelo Departamento de Serviços Financeiros do Estado de Nova York para atuar em negócios de moeda virtual.

Se você tiver uma reclamação, entre em contato primeiro com o Circle New York Trust por: e-mail em customer-support@circle.com, acessando o Portal de Suporte da Circle, pelo telefone (888) 762-4966 ou pelo correio em 1 Lincoln Street, Suite 31-113, Boston, MA 02111.

Após entrar em contato com a Circle pela primeira vez, se você ainda tiver uma reclamação não resolvida sobre a atividade regulamentada da empresa, por favor, direcione sua reclamação para:

Departamento de Serviços Financeiros de Nova York

Unidade de Assistência ao Consumidor do Departamento de Serviços Financeiros de NYS One Commerce Plaza Albany, NY 12257 - Número Gratuito: 1-877-226-5697

*As licenças são mantidas sob a Circle Internet Financial, LLC, NMLS #1201441, salvo indicação em contrário.

Alabama
Alabama - SC Money Transmitter License, SC514
Alabama Securities Commission
Alaska
Alaska Money Transmitter License, AKMT-10090
For Alaska Residents Only

If your issue is unresolved by Circle Internet Financial, LLC, (888) 762-4966, please submit formal complaints with the State of Alaska, Division of Banking & Securities. Please download the form here.

Submit formal complaint form with supporting documents:

Division of Banking & Securities

550 W. 7th Avenue, Suite 1850 Anchorage, Alaska 99501

If you are an Alaska resident with questions regarding formal complaints, please email dbsc@alaska.gov or call (907) 269-8140.

Arizona
Arizona Money Transmitter License, 0927830
Arizona Department of Insurance and Financial Institutions
For Arizona Residents Only

If you have questions or a complaint, please first contact Circle Internet Financial, LLC at (888) 762-4966 or visit Circle Support Portal. After first contacting Circle, if you still have an unresolved question or complaint regarding the company's regulated activity, please direct your question or complaint to:

Arizona Department of Insurance and Financial Institutions

Toll-free: (800) 544-0708

Arkansas
Arkansas Money Transmitter License, 43388
Arkansas Securities Department
For Arkansas Residents Only

Fraudulent transactions may result in the loss of your money with no recourse. If you suspect fraud or believe you have been the victim of fraud involving a transaction with your Circle Account, immediately contact Circle Internet Financial, LLC at (888) 762-4966 or visit Circle Support Portal to report fraud or suspected fraud. Transactions in virtual currency are irrevocable, and, accordingly, losses due to fraudulent or accidental transactions may result in the loss of your money with no recourse.

California
California Digital Financial Assets Law (DFAL) License, Application Pending
California Department of Financial Protection and Innovation
For California Residents Only

If you have questions or a complaint, please first contact Circle Internet Financial, LLC at (888) 762-4966 or visit Circle Support Portal. After first contacting Circle, if you still have an unresolved question or complaint regarding the company's regulated activity, please direct your complaint to:

California Department of Financial Protection and Innovation

Telephone: (866) 275-2677

Please note the following disclosures associated with digital financial assets:

A schedule of fees that Circle may charge in connection with the Services may be found here.
The Services provided by Circle are not covered by Federal Deposit Insurance Corporation (FDIC) insurance, Securities Investor Protection Corporation (SIPC) protection, or any other federal government insurance or guarantee against loss. In addition, Circle does not maintain private insurance that protects customers against theft or loss of digital financial assets.
Transactions in digital financial assets are irrevocable, and, accordingly, losses due to fraudulent or accidental transactions may result in the loss of your money with no recourse.
When any transaction occurs using your Circle Account credentials, we will assume that you authorized such transaction, unless you notify us otherwise. If you have a Circle Account and you believe you did not authorize a particular transaction or that a transaction was incorrectly carried out, you must contact us as soon as possible by email at customer-support@circle.com. It is important that you regularly check the balances and transaction history of any Circle Account you hold to ensure you notify us as soon as possible of any unauthorized or incorrect transactions. Upon receiving notice of a reported unauthorized or incorrect transaction, Circle will review the matter in accordance with the terms governing your Circle Account, as applicable. Your rights, Circle’s responsibilities, and any available recovery with respect to unauthorized, mistaken, or accidental transactions are governed by such terms. If you have a Circle Account and you wish to update your contact information held by Circle, you may log into your account or email us at customer-support@circle.com.
The date or time when the transfer or exchange is made and your account is debited may differ from the date or time when you initiate the instruction to make the transfer or exchange.
Circle does not currently support preauthorized digital financial asset transfers.
Where applicable, Circle will send you a receipt evidencing your transaction via email after each transaction has been placed. Further evidence of your transactions will be available to you in your transaction history, as discussed above.
You have the right to at least thirty (30) days’ prior notice of material changes to the terms governing your Circle Account, or to other policies applicable to your Circle Account.
Digital financial assets are not recognized as legal tender by California or the United States.
Colorado
Colorado - DOB Money Transmitters License, 500223
Colorado Department of Regulatory Agencies Division of Banking
For Colorado Residents Only

If you have questions or a complaint, please first contact Circle Internet Financial, LLC at (888) 762-4966 or visit Circle Support Portal. After first contacting Circle, if you still have an unresolved question or complaint regarding the company's regulated activity, please direct your question or complaint to the Colorado Division of Banking:

Colorado Consumer Notice

303-894-7575

Connecticut
Connecticut Money Transmission License MT-1201441 (NMLS ID: 1201441)
Connecticut Department of Banking
For Connecticut Residents Only

If you have questions or a complaint, please first contact Circle Internet Financial, LLC at (888) 762-4966 or visit Circle Support Portal. After first contacting Circle, if you still have an unresolved question or complaint regarding the company's regulated activity, please direct your question or complaint to:

Connecticut Department of Banking (800)831-7225.

Please note the following disclosures associated with virtual currency:

LOSSES DUE TO FRAUDULENT OR ACCIDENTAL TRANSACTIONS MAY NOT BE RECOVERABLE AND TRANSACTIONS IN VIRTUAL CURRENCY ARE IRREVERSIBLE.
Virtual currency is not backed or insured by the government and accounts and value balances are not subject to Federal Deposit Insurance Corporation, National Credit Union Administration or Securities Investor Protection Corporation--@include: @shared/createConfig.md-->
