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
