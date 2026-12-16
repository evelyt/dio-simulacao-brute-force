# Relatório de Laboratório: Simulação de Ataque de Brute Force e Password Spraying com Medusa no Kali Linux

> **Aviso de Uso Ético:** Este laboratório foi realizado exclusivamente em ambiente controlado e isolado (máquinas virtuais locais), com finalidade estritamente educacional e defensiva. Não reproduza técnicas de força bruta em sistemas sem autorização prévia e formal.

---

## 📋 Metadados do Laboratório

| Campo | Descrição |
| :--- | :--- |
| **Autor(a)** | `Evely Tereza` |
| **Data** | `15/12/2026` |
| **Ambiente / Plataforma** | `VirtualBox` |
| **Máquina Atacante** | Kali Linux |
| **Máquina Alvo** | Metasploitable 2 |
| **Ferramentas Utilizadas** | `Medusa`, `Nmap` |

---

## 🎯 1. Objetivo

Documentar a preparação do ambiente, a criação de arqwuivos de usuarios e senhas, a criação de wordlist, a execução controlada de ataques de **Força Bruta** em formulários de login web, **Password Spraying** com Medusa e validação de acesso via `smbclient`, finalizando com recomendações de mitigação.

---

## 🖥️ 2. Ambiente com Kali Linux e Metasploitable 2

### 2.1 Instalação 
 
#### Para Download
1. Kali Linux. [Visite o site](https://www.kali.org/)
2. Metasploitable 2. [Visite o site](https://sourceforge.net/projects/metasploitable/)
#### Acesso Padrão 
| Sistema | Usuário | Senha|
| :--- | :--- | :--- |
| Kali Linux | kali | kali|
| Metasploitable 2 | msfadmin | msfadmin|


### 2.2 Topologia e Configuração de Rede

Após instalação do Kali Linux e do Metasploitable 2, configurou-se a rede de ambos em: 
` Adaptador 1` `Rede > Ligado a: Placa de rede excluiva de hospedeiro (host-only)`

- **Modo de Rede:** `Rede Interna / Host-Only`
- **Sub-rede:** `[192.168.56.0/24]`
- **Kali Linux (Atacante):** `[192.168.56.101]`
- **Metasploitable 2 (Alvo):** `[192.168.56.102]`

> Para descobrir o ip utilizar o no terminal o comando: **ip a**

![ip a desmostração](src/images/ip-meta2.png)

### 2.3 Alcançando a Máquina Vulnerável no Metasploitable 2
Teste de conectividade e varredura inicial de portas e serviços ativos no alvo:

```bash
# Verificação de conectividade (ICMP)
ping -c 4 192.168.56.102

# Descoberta de portas e serviços (HTTP, SMB, SSH, FTP, etc.) 
nmap -sV -p 21,22,80,445,139 192.168.56.102
```

**Principais serviços identificados:**
| Porta / Protocolo | Serviço | Versão / Observação |
| :--- | :--- | :--- |
| `21/tcp` | FTP | `vsftpd 2.3.4` |
| `22/tcp` | SSH | `OpenSSH 4.7` |
| `80/tcp` | HTTP | `Apache httpd 2.2.8 ` |
| `139/tcp` e `445/tcp` | SMB (Samba) | `Samba smbd 3.X - 4.X` |

> 📸 **Evidências:** 

**Verificação de conectividade (ICMP)**

![Verificação conectividade](./src/images/v-conectividade.png)

**Scan utilizando nmap**

![Serviços identificados](./src/images/scan-servicos-abertos.png)

---