Projeto prático desenvolvido no contexto do desafio da DIO, focado na compreensão de testes de autenticação, enumeração de serviços e medidas de prevenção em ambiente controlado.
Todos os testes descritos neste repositório foram realizados exclusivamente em laboratório local isolado no **Oracle VirtualBox**, utilizando rede interna/*host-only* entre máquinas virtuais de treino, sem qualquer interação com sistemas externos ou não autorizados.

## Ambiente de Laboratório
* **Máquina de auditoria / ataque:** Kali Linux (`192.168.56.102`)
* **Máquina alvo vulnerável:** Metasploitable 2 (`192.168.56.101`)
* **Rede:** Rede interna / *Host-Only* (`192.168.56.0/24`) com conectividade validada via `ping` (`0%` de perda de pacotes)

![Validação da rede](images/validacao-rede.png)

# 🔍 Etapa 1: Reconhecimento e Enumeração de Serviços
Para verificar o alcance do alvo e identificar portas e versões de serviços em execução, foi utilizado o **Nmap**:

```bash
ping -c 4 192.168.56.101
nmap -sV -p 21,22,23,80,445 192.168.56.101
```
Principais serviços identificados no alvo (`192.168.56.101`):
* **21/tcp (`ftp`):** `vsftpd 2.3.4`
* **22/tcp (`ssh`):** `OpenSSH 4.7p1 Debian 8ubuntu1`
* **23/tcp (`telnet`):** `Linux telnetd`
* **80/tcp (`http`):** `Apache httpd 2.2.8 ((Ubuntu) DAV/2)`
* **445/tcp (`netbios-ssn`):** `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)`

## Etapa 2: Teste de Autenticação / Força Bruta em FTP com Medusa
Foram criadas listas enxutas e direcionadas para validar o fluxo de autenticação com controle e clareza:
* `users.txt` (`msfadmin`, `user`, `ftp`)
* `passwords.txt` (`msfadmin`, `123456`, `password`)

![Resultado Nmap](images/nmap-enumeracao.png)

Comando executado no **Medusa**:

```bash
medusa -h 192.168.56.101 -U users.txt -P passwords.txt -M ftp -t 6
```
![Resultado Medusa](images/medusa-ftp.png)

## Etapa 3: Validação Manual do Acesso e Inspeção Inicial

Após a identificação da credencial válida, o acesso foi validado manualmente via cliente FTP:

```Bash
ftp 192.168.56.101
```
Durante a sessão autenticada como `msfadmin`:
* Login aceito (`230 Login successful.`).
* Com `pwd`, confirmou-se o diretório `/home/msfadmin`.
* Com `ls -la`, foram listados arquivos e diretórios do usuário (como `.profile`, `.rhosts`, `.ssh`, `.distcc`, `vulnerable` e o link simbólico `.bash_history -> /dev/null`).

![Inspeção FTP](images/ftp-inspecao.png)

### 🛡️ Medidas de Defesa e Mitigação — Serviço FTP

A partir da simulação de força bruta com o **Medusa** contra o serviço FTP (`21/tcp`, `vsftpd 2.3.4`) no alvo (`192.168.56.101`), destacam-se as seguintes medidas defensivas:

* **Substituição de FTP por protocolos seguros (SFTP / FTPS):** o FTP tradicional transmite credenciais e dados em texto claro, facilitando interceptação na rede. Em ambientes reais, deve ser substituído por **SFTP** (sobre SSH) ou **FTPS**, além de desativar serviços legados e vulneráveis quando não forem necessários.
* **Política de senhas fortes e bloqueio de contas padrão:** contas de sistema ou serviço com senhas triviais ou iguais ao nome de usuário (como `msfadmin:msfadmin`) facilitam ataques automatizados. Exija senhas longas/complexas, remova ou desative contas padrão não utilizadas e aplique o princípio do menor privilégio.
* **Limitação de taxa (*rate limiting*) e bloqueio de origem:** ferramentas de autenticação automatizada como o Medusa enviam múltiplas tentativas em sequência. Configure *rate limiting*, bloqueio temporário por tentativas falhas ou soluções como **Fail2Ban** para restringir IPs que geram repetidas falhas de autenticação.
* **Restrição de acesso por rede e *firewall*:** o serviço FTP não deve ficar exposto indiscriminadamente. Restrinja o acesso à porta `21/tcp` apenas a hosts e sub-redes autorizadas por meio de regras de *firewall* ou segmentação de rede.
* **Monitoramento de *logs* e detecção de anomalias:** acompanhe os *logs* de autenticação e do daemon FTP para identificar picos de falhas de login seguidos de acesso bem-sucedido (`230 Login successful.`), especialmente vindos de origens fora do padrão.

## Etapa 4: Simulação em Formulário Web / DVWA com Medusa

Foi realizada uma simulação de teste de autenticação em formulário web contra o **DVWA** hospedado no alvo (`http://192.168.56.101/dvwa/login.php`), a partir do Kali Linux (`192.168.56.102`).

### 1. Identificação do formulário de login
Antes do teste automatizado, o endpoint de autenticação foi inspecionado no navegador para confirmar a rota e os campos do formulário (`Username`, `Password` e botão `Login`).

![Tela de login do DVWA](images/login-dvwa.png)

### 2. Preparação das listas e execução do Medusa
Foram criadas listas locais enxutas (`users.txt` e `pass.txt`) e executado o módulo `http` do **Medusa** apontando para `/dvwa/login.php`:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  -m 'FAIL=Login failed' -t 6
  ```
  ## 3. Saída do terminal e análise de falso positivo

Na saída extensa da execução, o Medusa exibiu avisos de `Invalid method (PAGE., FORM., FAIL=Login failed.)` seguidos de vários registros `ACCOUNT FOUND ... [SUCCESS]` para combinações distintas (`msfadmin`, `admin`, `user`, `root`).

![Saída do Medusa no DVWA com falso positivo](images/medusa-dvwa-falso-positivo.png)

### Observações técnicas e validação

- Os avisos de método inválido indicam que os parâmetros do módulo HTTP não refletiram integralmente o fluxo real da aplicação (como cookie de sessão ativa e token anti-CSRF do DVWA), resultando em falsos positivos na classificação de sucesso.
- Diferente do FTP (validado manualmente com `230 Login successful.`), este resultado deve ser registrado como evidência de calibração e limitação de ferramenta em formulários web, não como confirmação de comprometimento real.

### 🛡️ Medidas de Defesa — Autenticação Web / Formulários

- **Proteção anti-automação:** rate limiting por IP/usuário, bloqueio temporário progressivo e CAPTCHA após falhas repetidas.
- **Sessão e anti-CSRF:** tokens CSRF validados no servidor, cookies com `HttpOnly`, `Secure` e `SameSite`, e controle estrito de redirecionamento/status HTTP.
- **Credenciais e MFA:** bloqueio de senhas padrão/fracas e autenticação multifator (MFA) em rotas administrativas.
- **Detecção e WAF:** monitoramento de picos de `POST /dvwa/login.php` e regras de WAF para tráfego automatizado.

## 🖧 Etapa 5: Enumeração SMB e Princípios de Password Spraying

Na cadeia de ataque documentada no laboratório (`192.168.56.102` → `192.168.56.101`), a enumeração via SMB precede o *password spraying* para mapear contas e partilhas antes de qualquer tentativa de autenticação.

### 1. Enumeração com `enum4linux`

Execução do reconhecimento SMB contra o alvo `METASPLOITABLE` (`192.168.56.101`, `Samba 3.0.20-Debian`), registrando a saída em arquivo para inspeção de *workgroup*, contas e partilhas:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

![Informações iniciais do alvo e workgroup via enum4linux](images/enum4-inicio.png)

A enumeração identificou o domínio/grupo `WORKGROUP` e o host `METASPLOITABLE`. Na listagem de contas, foram observados usuários locais/domínio como `tomcat55`, `sync`, `uucp`, `root`, `msfadmin`, `service`, `daemon`, `bin`, `proxy`, entre outros:

![Listagem de usuários SMB com enum4linux](images/enum4-list.png)

### 2. Criação das listas para password spraying

A partir das contas mapeadas/esperadas no ambiente e de senhas comuns/padrão, foram montadas listas enxutas para testar uma senha por rodada em múltiplas contas (diferente do brute force combinatório tradicional):

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

![Criação das listas de usuários e senhas para spray](images/user-list.png)

### 3. Ataque com Medusa

Simulação em rodadas espaçadas e de baixa concorrência (`-t 2`), aplicando cada senha contra o conjunto de usuários para reduzir o ruído e o risco de bloqueio imediato por conta:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Resultado do password spraying SMB com Medusa](images/ataque.png)

**Resultado:** foi confirmada a credencial válida `msfadmin:msfadmin`:

```text
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

### 4. Validação manual com `smbclient`

A credencial encontrada foi validada manualmente no serviço SMB, listando os compartilhamentos disponíveis:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Validação dos compartilhamentos SMB com smbclient](images/smb-resultado.png)

**Partilhas observadas:** `print$`, `tmp` (*oh noes!*), `opt`, `IPC$`, `ADMIN$` e `msfadmin` (*Home Directories*), no servidor `METASPLOITABLE` (`Samba 3.0.20-Debian`), grupo `WORKGROUP`.

> **Observação:** apenas credenciais efetivamente aceitas pelo serviço — e confirmadas manualmente — são registradas como comprometimento real; respostas ambíguas ou bloqueios entram como limitação/ruído da ferramenta.

### Medidas de Defesa e Mitigação — Serviço SMB

* **Restrição de SMB e sessões nulas:** desativar enumeração anônima, restringir `445/tcp` e `139/tcp` por firewall/segmentação e remover ou limitar partilhas como `tmp` e `IPC$`.
* **Atualização e remoção de protocolos legados:** desativar SMBv1 e atualizar o Samba/SMB (a versão `3.0.20-Debian` é antiga e possui vulnerabilidades conhecidas).
* **Detecção de password spraying:** correlacionar falhas de login distribuídas entre várias contas a partir da mesma origem ou em janela curta, em vez de alertar apenas por conta isolada.
* **Identidade e MFA:** eliminar senhas padrão/reutilizadas (como `msfadmin:msfadmin`), desativar contas de serviço sem login interativo e exigir MFA onde suportado.
* **Controle de privilégios nos compartilhamentos:** aplicar o princípio do menor privilégio e restringir o acesso a `ADMIN$` e diretórios home apenas a administradores autorizados.

---

## Considerações Finais e Aprendizados

* Compreensão prática de ataques de força bruta e *password spraying* em diferentes serviços (FTP, Web e SMB) utilizando o **Medusa** no Kali Linux.
* Importância da validação manual e do senso crítico na análise de saídas de ferramentas automatizadas (identificação de falsos positivos em formulários web com redirecionamento/sessão).
* Reconhecimento de que senhas padrão/fracas (`msfadmin:msfadmin`) e serviços legados expostos continuam sendo vetores críticos de comprometimento.
* Documentação estruturada de processos técnicos, evidências e propostas de mitigação voltadas à defesa.
