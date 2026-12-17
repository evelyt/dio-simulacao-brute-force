# Relatório de Laboratório: Simulação de Ataque de Brute Force e Password Spraying com Medusa no Kali Linux

> **Aviso de Uso Ético:** Este laboratório foi realizado exclusivamente em ambiente controlado e isolado (máquinas virtuais locais), com finalidade estritamente educacional e defensiva. Não reproduza técnicas de força bruta em sistemas sem autorização prévia e formal.

---

## 📋 Metadados do Laboratório

| Campo | Descrição |
| :--- | :--- |
| **Autor(a)** | `Evely Tereza` |
| **Data inicial** | `15/12/2026` |
| **Data final** | `16/12/2026` |
| **Ambiente / Plataforma** | `VirtualBox` |
| **Máquina Atacante** | Kali Linux |
| **Máquina Alvo** | Metasploitable 2 |
| **Ferramentas Utilizadas** | `Medusa`, `Nmap`, `enum4linux` |

---
<a id="secao-1"></a>
## 🎯 1. Objetivo

Documentar a preparação do ambiente, a criação de arqwuivos de usuarios e senhas, a criação de wordlist, a execução controlada de ataques de **Força Bruta** em formulários de login web, **Password Spraying** com Medusa e validação de acesso via `smbclient`, finalizando com recomendações de mitigação.

---
<a id="secao-2"></a>
## 🖥️ 2. Ambiente com Kali Linux e Metasploitable 2

<a id="secao-2-1"></a>
### 2.1 Instalação 
 
#### Para Download

1. Kali Linux. [Visite o site](https://www.kali.org/)
2. Metasploitable 2. [Visite o site](https://sourceforge.net/projects/metasploitable/)
#### Acesso Padrão 
| Sistema | Usuário | Senha|
| :--- | :--- | :--- |
| Kali Linux | kali | kali|
| Metasploitable 2 | msfadmin | msfadmin|

<a id="secao-2-2"></a>
### 2.2 Topologia e Configuração de Rede

Após instalação do Kali Linux e do Metasploitable 2, configurou-se a rede de ambos em: 
` Adaptador 1` `Rede > Ligado a: Placa de rede excluiva de hospedeiro (host-only)`

- **Modo de Rede:** `Rede Interna / Host-Only`
- **Sub-rede:** `[192.168.56.0/24]`
- **Kali Linux (Atacante):** `[192.168.56.101]`
- **Metasploitable 2 (Alvo):** `[192.168.56.102]`

> Para descobrir o ip utilizar o no terminal o comando: **ip a**

![ip a desmostração](src/images/ip-meta2.png)

<a id="secao-2-3"></a>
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
<a id="secao-3"></a>
## 📄 3. Criando Arquivos de Usuários e Senhas Comuns e Ataque de força Bruta com Medusa

Neste modulo realizou-se a criação de arquivos de usuários e senhas comuns para 
tentativa de acesso ao serviço aberto FTP do Metasploitable 2.

<a id="secao-3-1"></a>
### 3.1 Criação dos arquivos de usuários e senhas comuns

Para criação desses arquivos utilizou-se o comando `echo` no terminal do Kali Linux.
Conforme demonstrado abaixo:

```bash
# Criação do arquivo de nomes de usuários
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt

# Criação do arquivo de senhas comuns
echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt
```

**Explicação dos parâmentros do comando:**
- `echo`: comando usado para imprimir/gerar um texto.
- `-e`: ativa a interpretação de caracteres especiais (como quebras de linha). 
- `'user\nmsfadmin\nadmin\nroot'` e `'123456\npassword\nqwerty\nmsfadmin'`: o texto gerado; cada \n representa uma quebra de linha (Enter).
- `>`: redireciona a saída para um arquivo em vez de mostrar no terminal (atenção: se users.txt já existir, ele apaga o conteúdo antigo e substitui pelo novo).  
- `users.txt` e `pass.txt`: nome do arquivo de destino onde a lista será salva.

> **Arquivo de usuários:** `[/home/kali/users.txt]` (`[4]` entradas)

> **Arquivo de senhas:** `[/home/kali/pass.txt]` (`[4]` entradas)

<a id="secao-3-2"></a>
### 3.2 Ataque de força bruta ao FTP do Metasploitable 2

Com os arquivos de usuários de senhas ja criados pode-se iniciar o ataque de força bruta com Medusa, com o comando abaixo:

```bash
# Comando para testar credenciais com Medusa
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6
```
**Explicação dos parâmentros do comando:**
- `medusa`: ferramenta usada para testar credenciais (força bruta/dicionário) em serviços de rede.
- `-h 192.168.56.102`: define o host (IP do alvo, no caso o Metasploitable 2).  
- `-U users.txt`: aponta para o arquivo com a lista de usuários que serão testados.
- `-P pass.txt`: aponta para o arquivo com a lista de senhas que serão testadas.
- `-M ftp`: escolhe o módulo (protocolo/serviço) alvo — aqui, o servidor FTP.
- `-t 6`: define 6 threads (6 conexões simultâneas) para testar as combinações mais rápido.

> 📸 **Evidências:** 

**Teste de credenciais com Medusa:**
![teste 1 medusa](./src/images/teste1-medusa-ftp.png)
Encontrado uma combinação de sucesso: 
![teste 1 sucesso](./src/images/teste1-comb-success.png)
**Validação do sucesso das credenciais encontradas:**
![teste 1 sucesso](./src/images/teste1-validacao-credenciais.png)

<a id="secao-4"></a>
## 🌐 4. Ataques de Força Bruta em Formulários de Login Web

<a id="secao-4-1"></a>
### 4.1 Alvo e Análise da Requisição Web

A aplicação web que foi utilizada no Metasploitable 2 foi a DVWA.
Os parâmetros foram inspecionados através do modo de desenvolvedor no navegador Firefox do Kali Linux.

Formulário de login com os seguintes dados **username: user** e **password: admin1**.

- **URL do formulário:** `http://192.168.56.102/dvwa/login.php`
- **Método HTTP:** `[POST / GET]`
- **Parâmetros identificados:** `username, password, Login`
- **Indicador de falha / sucesso:** `String "Login failed"`

<a id="secao-4-2"></a>
### 4.2 Criação de Wordlists

Para criação de wordlist, utilizou-se mesmo metodo da seção 3. 
[Ir para a seção 3.1](#secao-3-1)

<a id="secao-4-3"></a>
### 4.3 Utilizando o Medusa para Simular Combinações de Acesso

Com os arquivos de usuários de senhas ja criados pode-se iniciar o ataque de força bruta com Medusa, com o comando abaixo:

Modelo de comando: `medusa -h <IP_ALVO> -U <arqUsuarios> -P <arqSenhas> -M http -m PAGE:/<caminho> -m FORM:<parametros> -m DENY-SIGNAL:"<mensagem_de_erro>" -t 6`

```bash
# Comando executado com Medusa (módulo http / web-form)
medusa -h 192.168.56.102 -U users.txt -P pass.txt -M http -m PAGE:'/dvwa/login.php' -m FORM:'username=^USER^&password=^PASS^&Login=Login' -m 'FAIL=Login failed' -t 6
```

**Explicação dos parâmetros utilizados:**
- `medusa`: ferramenta de linha de comando para testes de força bruta/dicionário em serviços de rede.
- `-h 192.168.56.102`: define o IP do alvo (neste caso, a VM Metasploitable 2).
- `-U users.txt`: arquivo contendo a lista de usuários que serão testados.
- `-P pass.txt`: arquivo contendo a lista de senhas que serão testadas.
- `-M http`: seleciona o módulo HTTP *(no Medusa, esse módulo é voltado para autenticação HTTP padrão — Basic/Digest/NTLM — e não para formulários HTML)*.
- `-m PAGE:'/dvwa/login.php'`: opção de módulo informando o caminho da página de login do DVWA.
- `-m FORM:'username=^USER^&password=^PASS^&Login=Login'`: opção de módulo definindo os campos enviados no formulário (onde `^USER^` e `^PASS^` representariam o usuário e a senha testados).
- `-m 'FAIL=Login failed'`: opção de módulo informando o texto exibido na página quando o login falha.
- `-t 6`: define **6 threads** (6 tentativas simultâneas em paralelo).

> 📸 **Evidências testes automatizados:** 
Conforme dito em aula, a primeira combinação fornecida no terminal, seria as credenciais corretas, sendo assim foi necessario rodar o comando do Medusa 7 vezes e mesmo assim a mesma não se encontrou na primeira posição. 

**Teste 01: Failed** 
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-01-failed.png)

**Teste 02: Failed**
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-02-failed.png)

**Teste 03: Failed**
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-03-failed.png)

**Teste 04: Failed**
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-04-failed.png)

**Teste 05: Failed**
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-05-failed.png)

**Teste 06: Failed**
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-06-failed.png)

**Teste 07: Failed**
![Medusa Web Brute Force](./src/images/secao-4-testes/teste2-medusa-web-07-failed.png)

> ✅**Conclusão dos testes automatizados:** *Em nenhuma das execuções a combinação de credenciais correta apareceu em primeiro lugar e sempre em uma posição maior do que 1, as vezes nem aparece nos resultados das combinações, Conforme Teste 07.*

📸 **Evidência Teste Manual:**

Acesso com as credenciais corretas:
![Acesso](./src/images/secao-4-testes/acesso-dvwa.png)

---

<a id="secao-5"></a>
## 🔗 5. Ataque em Cadeia: Enumeração SMB e Password Spraying

**Conceitos:**

- `SMB (Server Message Block)`: é um protocolo de rede usado principalmente para compatilhamento de arquivos, pastas, impressoras e recursos entre computadores em uma rede local.
É padrão do Windowns p.ex: `\\192.168.1.10\pasta`, mas pode ser usado no Linux e macOS por meio de implementações como o **Samba**
- `Password Spraying`: É uma técnica de ataque de autenticação em que se testam uma ou poucas senhas muito comuns contra uma grande quantidade de contas de usuário ao mesmo tempo.

<a id="secao-5-1"></a>
### 5.1 Simulando um Cenário Corporativo Mal Configurado

Fragilidades simuladas no cenário corporativo, neste modulo:
- Senhas padronizadas ou fracas compartilhadas entre colaboradores
- Serviço SMB exposto permitindo enumeração de usuários e listagem de compartilhamentos

<a id="secao-5-2"></a>
### 5.2 Enumeração SMB

Para realizar a eunumaração SMB utilizou-se a ferramenta `enum4linux`, no qual irá interagir com o serviço SMB.

```bash
# Enumeração de usuários e compartilhamentos SMB
enum4linux -a 192.168.56.102 | tee enum4_output.txt
```

**Explicação dos parâmentros do comando:**
- `enum4linux`: ferramenta usada para a enumeração 
- `-a`: ativa todas todas as técnicas possiveis de enumeração
- `192.168.56.102`: endereço IP do host alvo que será consultado.
- `|` (*pipe*): operador do terminal que redireciona a saída gerada pelo `enum4linux` diretamente como entrada para o próximo comando (`tee`).
- `tee`: comando que divide o fluxo de saída — ele mostra o resultado na tela do terminal e, ao mesmo tempo, salva uma cópia em arquivo (diferente do `>`, que salva no arquivo sem exibir nada na tela).
- `enum4_output.txt`: nome do arquivo de texto criado (ou sobrescrito) para armazenar o resultado completo da execução.

**Usuários identificados e salvos em `[enum4_output.txt]`:**
```bash
# Comando para abrir e visualizar o arquivo no terminal
less enum4_output.txt
```
**Lista dos usuários encontrados:**
<a id="secao-5-lista-users"></a>
```text
user:[games] rid:[0x3f2]
user:[nobody] rid:[0x1f5]
user:[bind] rid:[0x4ba]
user:[proxy] rid:[0x402]
user:[syslog] rid:[0x4b4]
user:[user] rid:[0xbba]
user:[www-data] rid:[0x42a]
user:[root] rid:[0x3e8]
user:[news] rid:[0x3fa]
user:[postgres] rid:[0x4c0]
user:[bin] rid:[0x3ec]
user:[mail] rid:[0x3f8]
user:[distccd] rid:[0x4c6]
user:[proftpd] rid:[0x4ca]
user:[dhcp] rid:[0x4b2]
user:[daemon] rid:[0x3ea]
user:[sshd] rid:[0x4b8]
user:[man] rid:[0x3f4]
user:[lp] rid:[0x3f6]
user:[mysql] rid:[0x4c2]
user:[gnats] rid:[0x43a]
user:[libuuid] rid:[0x4b0]
user:[backup] rid:[0x42c]
user:[msfadmin] rid:[0xbb8]
user:[telnetd] rid:[0x4c8]
user:[sys] rid:[0x3ee]
user:[klog] rid:[0x4b6]
user:[postfix] rid:[0x4bc]
user:[service] rid:[0xbbc]
user:[list] rid:[0x434]
user:[irc] rid:[0x436]
user:[ftp] rid:[0x4be]
user:[tomcat55] rid:[0x4c4]
user:[sync] rid:[0x3f0]
user:[uucp] rid:[0x3fc]
```
> 📸 **Evidências:**

**Teste enum4linux**

![Comando enum4linux](./src/images/teste03-enum4linux.png)

<a id="secao-5-3"></a>
### 5.3 Criando uma Lista de Usuários

Mesmo metodo da seção 3.1. (*Mudança apenas dos usuários* ) [Acessar seção 3.1](#secao-3-1)

**Segue abaixo, comandos utilizado nessa etapa:**
```bash
# Criação do arquivo de nomes de usuários
echo -e 'user\nmsfadmin\nservice' > smb_users.txt

# Criação do arquivo de senhas comuns
echo -e '123456\npassword\nWelcome123\nmsfadmin' > senhas_spray.txt
```

> **Referência de usuarios usados(Geração pelo *enum4linux*):  [Lista de usuários](#secao-5-lista-users)**

<a id="secao-5-4"></a>
### 5.4 Execução de Password Spraying com Medusa

Diferente do brute force tradicional (muitas senhas para um usuário), no **Password Spraying** testa-se uma ou poucas senhas comuns contra vários usuários para evitar bloqueios de conta.

```bash
# Comando para testar credenciais com Medusa
medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
**Explicação dos parâmentros do comando:**
- `medusa`: ferramenta para testes de credenciais (força bruta/dicionário) em serviços de rede.
- `-h 192.168.56.102`: IP do host alvo.
- `-U smb_users.txt`: arquivo com a lista de usuários a serem testados.
- `-P senhas_spray.txt`: arquivo com a lista de senhas a serem testadas.
- `-M smbnt`: seleciona o módulo de autenticação **SMB/Samba** (SMB-NT/NetBIOS).
- `-t 2`: define **2 threads** (tentativas simultâneas) **por host**.
- `-T 50`: define o limite de até **50 hosts** testados em paralelo (como aqui foi passado apenas 1 IP com `-h`, só 1 host é testado).

**Resultado do Password Spraying:**
```text
2026-12-16 17:50:11 ACCOUNT CHECK: [smbnt] Host: 192.168.56.102 (1 of 1, 0 complete) User: msfadmin (2 of 3, 2 complete) Password: msfadmin (4 of 4 complete)
2026-12-16 17:50:11 ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

> 📸 **Evidência:**

![Password Spraying SMB](./src/images/secao-5-testes/teste4-medusa-smb-01-passed.png)

<a id="secao-5-5"></a>
### 5.5 Testando o Acesso Utilizando Smbclient

Com as credenciais válidas obtidas,foi validado o acesso aos compartilhamentos SMB usando o `smbclient`.

```bash
# Listagem de compartilhamentos disponíveis com o usuário comprometido
smbclient -L //192.168.56.102 -U msfadmin
```

> 📸 **Evidências:** 

**Teste com credenciais não válidas:** ✅ **Passed**

![Acesso via Smbclient](./src/images/secao-5-testes/teste-access-smb-02.png)

**Teste com credenciais válidas:** ✅ **Passed**

![Acesso via Smbclient](./src/images/secao-5-testes/teste-access-smb-03.png)

---

<a id="secao-6"></a>
## 📊 6. Consolidação de Resultados

| Vetor / Serviço | Técnica Aplicada | Credencial Encontrada | Impacto |
| :--- | :--- | :--- | :--- |
| Formulário Web (`80/tcp`) | Brute Force (`Medusa`) | `usuario: admin senha: password` | `Acesso ao painel do DVWA` |
| Serviço SMB (`445/tcp`) | Enumeração + Password Spraying (`Medusa` + `Smbclient`) | `usuario: msfadmin; senha: msfadmin` | `Acesso a compartilhamentos internos` |

---

<a id="secao-7"></a>
## 🛡️ 7. Recomendações de Mitigação e Defesas

- **Política de Senhas Fortes:** Exigir comprimento mínimo adequado, evitar senhas padrão/previsíveis e impedir reutilização entre sistemas.
- **Autenticação Multifator (MFA):** Reduz drasticamente o impacto de credenciais vazadas ou descobertas por força bruta/spraying.
- **Bloqueio de IPS apos múltiplas tentativas de login:** Bloqueio de IPS após múltiplas tentativas de login.
- **Proteção em Formulários Web:** Adicionar tokens anti-CSRF, CAPTCHA após falhas consecutivas e respostas genéricas de erro.
-  **Hardening de SMB:** Desabilitar versões legadas (SMBv1), restringir enumeração anônima (`restrict anonymous`), aplicar o Princípio do Menor Privilégio nos compartilhamentos.
- **Segmentação de rede:** Dividir a rede controlando o tráfego entre elas.
- **Monitoramento inteligente de Logs e comportamento:** Alertar sobre múltiplas falhas de autenticação vindas de um mesmo IP em curto intervalo ou tentativas distribuídas em múltiplas contas (padrão típico de Password Spraying).
- Auditorias regulares com ferramentas como Medusa utilizado nas práticas.

---

<a id="secao-8"></a>
## 📝 8. Conclusão

 
Observa-se que nenhum código e nem vulnerabilidade de software foi explorada nas práticas. O que de fato ocorreu foi a obtenção de informações acessíveis com a enumeração SMB, com isso o acesso ao SMB é possível baixar arquivos, subir payloads ou navegar pelo sistema. 

Nas práticas foi possível explorar testes de senhas fracas, no qual muitos usuários ainda utilizam as mesmas nos dias de hoje. E fizemos o uso de ferramentas simples e silenciosas como Medusa, em que é de fácil acesso e vem prontamente configurada para uso.

---
<a id="secao-9"></a>
## 📚 9. Referências

- Documentação oficial do Medusa / `man medusa`
- Documentação do Samba / `man smbclient`
- OWASP Authentication Cheat Sheet
- MITRE ATT&CK — [T1110: Brute Force](https://attack.mitre.org/techniques/T1110/) / [T1110.003: Password Spraying](https://attack.mitre.org/techniques/T1110/003/)

---
<a id="sobre-mim"></a>
## 👩‍💻 Desenvolvedora do relátorio

<img src="https://avatars.githubusercontent.com/u/86385188?v=4" width="150px" alt="foto"/>
</br>
<strong>Evely Tereza de Jesus Soares</strong>
</br>
<sup>Graduada em Engenharia da Computação (UNIFIPMOC)</sup>
</br>
<a href="https://github.com/evelyt"><img src="https://img.shields.io/static/v1?label&message=evelyt&color=181717&style=plastic&logo=github" alt="link de acesso ao meu GitHub" /></a>
<a href="https://www.instagram.com/tereza.evely/"><img src="https://img.shields.io/static/v1?label&message=tereza.evely&color=whitesmoke&style=plastic&logo=instagram" alt="link de acesso ao meu Instagram" /></a>
<a href="https://www.linkedin.com/in/evely-tereza-518a18215/"><img src="https://img.shields.io/static/v1?label&message=/in/evelytereza&color=0A66C2&style=plastic&logo=linkedin" alt="link de acesso ao meu LinkedIn" /></a>

