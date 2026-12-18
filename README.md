# Estudo sobre Ataques de Força Bruta com Medusa (Desafio DIO)

> **Aviso legal e ético:** Este repositório tem finalidade exclusivamente **educacional e defensiva (Blue Team)**. Os exemplos e conceitos aqui descritos devem ser estudados apenas em ambientes controlados e isolados (como laboratórios locais com máquinas virtuais próprias).

## O que é um Ataque de Força Bruta?

Um ataque de **força bruta** (*brute force*) consiste em tentar sistematicamente diversas combinações de usuários e senhas até encontrar uma credencial válida. Quando o atacante utiliza listas prontas de palavras comuns, a técnica também é conhecida como **ataque de dicionário**.

## O papel da ferramenta Medusa

O **Medusa** é uma ferramenta de linha de comando presente em distribuições de testes de invasão (como o Kali Linux) usada para realizar testes de autenticação em paralelo contra diversos serviços de rede (como SSH, FTP, HTTP, Telnet, entre outros).

### Exemplo conceitual de sintaxe (apenas para estudo em laboratório)

```bash
medusa -h <IP-DO-ALVO-DE-TESTE> -U wordlists/exemplo-usuarios.txt -P wordlists/exemplo-senhas.txt -M ssh
```

- `-h`: endereço IP do host de teste em ambiente isolado.
- `-U`: arquivo contendo a lista de usuários (*wordlist*).
- `-P`: arquivo contendo a lista de senhas (*wordlist*).
- `-M`: módulo do serviço a ser testado (ex.: `ssh`, `ftp`).

## Estrutura deste Repositório

- `README.md`: documentação teórica sobre força bruta, Medusa e estratégias defensivas.
- `wordlists/exemplo-usuarios.txt`: lista curta e fictícia de usuários para ilustrar o formato de uma *wordlist*.
- `wordlists/exemplo-senhas.txt`: lista curta e fictícia de senhas fracas comuns para estudo.

## Como Detectar e Prevenir (Visão Blue Team)

A melhor forma de combater ataques de força bruta é combinar **prevenção**, **endurecimento de configuração (hardening)** e **monitoramento contínuo**:

### 1. Prevenção e Hardening
- **Senhas fortes e únicas:** utilizar frases-senha longas e gerenciadores de senhas.
- **Autenticação Multifator (MFA/2FA):** mesmo que a senha seja descoberta, o acesso é bloqueado sem o segundo fator.
- **Desabilitar login por senha no SSH:** preferir autenticação por chaves criptográficas (SSH keys) e bloquear login direto do usuário `root`.
- **Bloqueio de tentativas / Rate Limiting:** limitar o número de tentativas falhas por IP em um curto período (usando ferramentas como **Fail2ban** ou regras de firewall).
- **Trocar portas padrão (defesa em profundidade):** apenas como camada extra, nunca como única proteção.

### 2. Detecção e Monitoramento
- **Análise de logs de autenticação:** monitorar arquivos como `/var/log/auth.log` (Linux/Debian/Ubuntu) ou o Visualizador de Eventos do Windows em busca de picos de falhas de login (`Failed password`, `Invalid user`).
- **Alertas em SIEM:** configurar regras para alertar quando um mesmo IP gerar várias falhas de autenticação consecutivas em poucos segundos.
- **Monitoramento de rede:** identificar tráfego anômalo de conexões repetitivas direcionadas a portas administrativas (ex.: 22/SSH, 21/FTP, 3389/RDP).
