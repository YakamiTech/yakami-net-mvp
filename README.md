# 🌿 YAKAMI-Net MVP: Infraestrutura DePIN para Monitoramento Amazônico

## 🎯 Sobre o Projeto
O protocolo **YAKAMI-Net** é a camada de liquidação (*Settlement Layer*) de uma rede de infraestrutura física descentralizada (DePIN). Desenvolvido para o ecossistema estratégico **C4-AMAZON**, o protocolo resolve o problema da dependência de dados externos através de Oráculos de Hardware, garantindo a **"Verdade de Solo"** (*Ground Truth*). Os dados de telemetria ambiental e de defesa são validados e ancorados de forma imutável, livre de censura e manipulação.

## 🏗️ Arquitetura do Protocolo (Nível Avançado)
Este repositório contém o Smart Contract unificado `YakamiProtocol.sol`, que atende integralmente aos requisitos da Fase Avançada, implementando:
* 🪙 **YakamiToken (ERC-20):** Moeda utilitária (YKM - DataCredit) utilizada para recompensar o tempo de atividade (*uptime*) dos sensores na floresta.
* 🏷️ **YakamiNFT (ERC-721):** Identidade digital unívoca (YECO) que credencia e atrela cada hardware físico (EcoGateway) à rede.
* 🔒 **Staking:** Mecanismo onde operadores travam tokens como garantia de compromisso e honestidade na transmissão de dados.
* ⚖️ **DAO (Governança):** Sistema simplificado de propostas e votação descentralizada, onde o peso do voto é proporcional ao valor em staking.
* 📡 **Integração com Oráculo:** Consumo de dados via **Chainlink** (Preço ETH/USD na Sepolia) simulando o gatilho de validação ciberfísica.

## 🌐 Contratos Implantados (Sepolia Testnet)
*Os contratos foram publicados e verificados na rede pública de testes Sepolia. Consulte os endereços no Etherscan:*
* **Yakami Token (YKM):** `[COLE_AQUI_O_ENDERECO_DO_TOKEN_ERC20]`
* **Yakami NFT (YECO):** `[COLE_AQUI_O_ENDERECO_DO_NFT_ERC721]`
* **Yakami Protocol (Core):** `[COLE_AQUI_O_ENDERECO_DO_PROTOCOLO]`

## 🛡️ Segurança e Padrões
O código foi desenvolvido na versão `^0.8.20` do Solidity e utiliza as bibliotecas consolidadas da **OpenZeppelin** para garantir segurança de nível industrial:
* `AccessControl` (RBAC) para hierarquia de permissões (Defesa Nacional vs. Operadores Locais).
* `ReentrancyGuard` para proteção robusta contra ataques de reentrância nas funções financeiras de staking/unstaking.
* Auditorias preliminares realizadas com **Slither** e **Mythril**.

## 💻 Integração Web3
O repositório inclui o script `yakami_web3.js`, construído com a biblioteca `ethers.js`. Ele demonstra a ponte entre o mundo off-chain e a blockchain, executando de forma programática:
1.  Criação de Propostas na DAO.
2.  Interação de Votação autenticada.
3.  Consulta de estados de execução.

## 🎥 Entregáveis da Residência
* **Vídeo Demonstrativo:** [COLE_O_LINK_DO_SEU_VIDEO_AQUI]
* **Relatório Técnico (PDF):** A documentação detalhada (Unidade 1 | Capítulo 5) está disponível mediante solicitação para detalhamento da arquitetura e evidências de deploy.

---
*Desenvolvido por **Erick de Araújo Mattos** - CEO YAKAMI TECH | Residência em TIC (Blockchain e Contratos Inteligentes).*

📍 Endereço do Contrato (Sepolia): 0xFDb2e64A0A7dc3AF3D050538AFa6Cd0B93038967
