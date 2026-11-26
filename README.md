# 🔐 Laboratório de Cibersegurança — Kali Linux e Medusa

![Kali Linux](https://img.shields.io/badge/OS-Kali%20Linux-blue)
![Medusa](https://img.shields.io/badge/Tool-Medusa-red)
![Status](https://img.shields.io/badge/Status-Concluído%20em%20laboratório-success)

## 1. Sobre o projeto

Projeto prático desenvolvido durante os estudos de Cibersegurança na DIO (Digital Innovation One).

O objetivo foi construir um laboratório controlado utilizando Kali Linux, Medusa, Metasploitable2 e DVWA para estudar mecanismos de autenticação, auditoria de senhas e vulnerabilidades relacionadas a tentativas de login.

## 2. Objetivos

- Compreender o funcionamento de ataques de força bruta em ambientes controlados.
- Conhecer e utilizar a ferramenta Medusa.
- Identificar serviços de rede utilizando Nmap.
- Criar listas de usuários e senhas para testes.
- Realizar auditoria de autenticação FTP.
- Analisar mecanismos de autenticação HTTP no DVWA.
- Identificar vulnerabilidades e estudar medidas de prevenção.

## 3. Ferramentas e tecnologias utilizadas

| Ferramenta | Finalidade |
|---|---|
| Kali Linux | Sistema operacional de testes |
| Medusa | Auditoria de autenticação |
| Nmap | Reconhecimento de rede e serviços |
| Metasploitable2 | Máquina virtual vulnerável |
| DVWA | Aplicação web para estudos de segurança |
| VirtualBox | Ambiente de virtualização |
| FTP | Serviço utilizado na auditoria |

## 4. Ambiente de laboratório

As máquinas virtuais foram configuradas em uma rede Host-Only, mantendo os testes isolados da rede externa.

| Máquina | Endereço IP |
|---|---|
| Kali Linux | `192.168.56.102` |
| Metasploitable2 | `192.168.56.101` |

A comunicação entre as máquinas foi validada utilizando o comando `ping`.

## 5. Reconhecimento com Nmap

Foi utilizado o comando:

```bash
nmap -sV 192.168.56.101
```

Foram identificados os seguintes serviços:

| Porta | Serviço |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 80 | HTTP |
| 139/445 | SMB |
| 3306 | MySQL |
| 8180 | Apache Tomcat |

A porta 21 foi verificada separadamente e confirmada como aberta.

### Evidência — reconhecimento de rede

![Nmap Scan](images/nmap-scan.png)

## 6. Criação das wordlists

Foram criados dois arquivos para os testes:

- `users.txt`: lista de usuários.
- `passwords.txt`: lista de senhas.

As listas continham poucas combinações de teste, limitando a auditoria ao ambiente controlado.

### Evidência — wordlists

![Wordlists](images/07-wordlists-created.png)

## 7. Auditoria FTP com Medusa

O serviço FTP foi testado manualmente e posteriormente submetido a uma auditoria utilizando o Medusa.

Comando utilizado:

```bash
medusa -h 192.168.56.101 -U ~/kali-medusa-lab/wordlist/users.txt -P ~/kali-medusa-lab/wordlist/passwords.txt -M ftp -t 2 -f -v 4
```

### Resultado obtido

O Medusa identificou uma combinação válida:

| Informação | Resultado |
|---|---|
| Serviço | FTP |
| Porta | 21 |
| Usuário | `msfadmin` |
| Senha | `msfadmin` |
| Resultado | Autenticação identificada |

A credencial também foi validada por meio de uma conexão FTP manual.

### Evidência — módulos do Medusa

![Medusa Modules](images/06-medusa-modules.png)

### Evidência — enumeração FTP

![FTP Directory Enumeration](images/05-ftp-directory-enumeration.png)

### Evidência — auditoria FTP

![Medusa FTP Audit](images/08-medusa-ftp-audit.png)

## 8. Análise de autenticação HTTP — DVWA

Foi utilizada a aplicação Damn Vulnerable Web Application (DVWA), acessada pelo endereço local:

`http://192.168.56.101/dvwa`

A análise foi realizada na funcionalidade **Brute Force**, observando o comportamento dos níveis LOW, MEDIUM e HIGH.

### Nível LOW

O código analisado não apresentava tratamento adicional das entradas com funções de escape.

### Nível MEDIUM

Foi identificada a utilização de:

```php
mysql_real_escape_string()
```

Essa função realiza o tratamento de caracteres especiais antes da utilização dos dados na consulta SQL.

### Nível HIGH

Foram identificadas as funções:

```php
stripslashes()
mysql_real_escape_string()
sleep(3)
```

O `sleep(3)` introduz um atraso de aproximadamente três segundos após uma tentativa de autenticação inválida.

### Comparação dos níveis

| Nível | Proteções observadas |
|---|---|
| LOW | Sem tratamento adicional das entradas |
| MEDIUM | `mysql_real_escape_string()` |
| HIGH | `stripslashes()`, escape de caracteres e atraso após falha |

### Análise da requisição HTTP

Também foram identificados:

- Método HTTP: GET.
- Campos: `username`, `password` e `Login`.
- Cookie de sessão: `PHPSESSID`.
- Cookie de segurança: `security`.
- Mensagem de falha: `Username and/or password incorrect.`

A análise do formulário, da requisição e do código-fonte foi realizada. O teste automatizado HTTP com Medusa não foi concluído.

### Evidências — DVWA

![DVWA Brute Force Form](images/dvwa-brute-force-form.png)

![DVWA Request Headers](images/09-dvwa-bruteforce-request-headers.png)

![DVWA Source Code](images/10-dvwa-bruteforce-source.png)

## 9. Medidas de prevenção

Para reduzir os riscos relacionados a ataques de força bruta, recomenda-se:

- Implementar limitação de tentativas de autenticação.
- Utilizar atrasos progressivos após falhas.
- Implementar bloqueios temporários quando apropriado.
- Adotar autenticação multifator (MFA).
- Utilizar algoritmos seguros de hash de senhas, como Argon2id ou bcrypt.
- Utilizar consultas parametrizadas para evitar SQL Injection.
- Monitorar e registrar tentativas de autenticação.
- Manter sistemas e serviços atualizados.

## 10. Conclusão

O laboratório permitiu compreender, na prática, o processo de reconhecimento de serviços, preparação de wordlists e auditoria de autenticação utilizando o Medusa.

O teste FTP demonstrou a identificação de credenciais válidas em um ambiente vulnerável. A análise do DVWA permitiu observar diferentes mecanismos de tratamento de entradas e atraso após falhas de autenticação.

A atividade contribuiu para o desenvolvimento de conhecimentos práticos em Kali Linux, Nmap, Medusa, serviços de rede e segurança de aplicações web.

**Observação:** todos os testes foram realizados em ambiente virtual isolado e controlado, exclusivamente para fins educacionais.
