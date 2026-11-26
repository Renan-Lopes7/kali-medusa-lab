# Laboratório de Cibersegurança — Kali Linux e Medusa

## 1. Sobre o projeto

Projeto prático desenvolvido durante os estudos de Cibersegurança.

O objetivo foi construir um laboratório controlado utilizando Kali Linux, Medusa, Metasploitable2 e DVWA para estudar mecanismos de autenticação, auditoria de senhas e vulnerabilidades relacionadas a tentativas de login.

## 2. Objetivos

- Compreender o funcionamento de ataques de força bruta em ambientes controlados.
- Conhecer e utilizar a ferramenta Medusa.
- Identificar serviços de rede com Nmap.
- Criar listas de usuários e senhas para testes.
- Realizar auditoria de autenticação FTP.
- Analisar mecanismos de autenticação HTTP no DVWA.
- Conhecer medidas de prevenção contra ataques de força bruta.

## 3. Ferramentas utilizadas

- **Kali Linux:** sistema operacional utilizado nos testes.
- **Medusa:** ferramenta de auditoria de autenticação.
- **Nmap:** identificação de hosts, portas e serviços.
- **Metasploitable2:** máquina virtual vulnerável utilizada como alvo de laboratório.
- **DVWA:** aplicação web vulnerável utilizada para análise de autenticação.
- **Oracle VirtualBox:** ambiente de virtualização.

## 4. Ambiente de laboratório

As máquinas virtuais foram configuradas em uma rede Host-Only, mantendo os testes isolados da rede externa.

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.102 |
| Metasploitable2 | 192.168.56.101 |

A comunicação entre as máquinas foi validada utilizando o comando `ping`.

## 5. Reconhecimento com Nmap

Foi utilizado o comando:

```bash
nmap -sV 192.168.56.101
```

Foram identificados serviços como:

- FTP — porta 21
- SSH — porta 22
- HTTP — porta 80
- SMB — portas 139 e 445
- MySQL — porta 3306
- Apache Tomcat — porta 8180

A porta 21 foi posteriormente verificada de forma específica e identificada como aberta.

## 6. Criação das wordlists

Foram criados arquivos locais para os testes de autenticação:

- `users.txt`
- `passwords.txt`

As listas continham poucos usuários e senhas de teste, limitando a execução ao ambiente controlado.

## 7. Auditoria FTP com Medusa

Foi executado o seguinte comando:

```bash
medusa -h 192.168.56.101 -U ~/kali-medusa-lab/wordlist/users.txt -P ~/kali-medusa-lab/wordlist/passwords.txt -M ftp -t 2 -f -v 4
```

**Resultado obtido:**

O Medusa identificou uma combinação válida de autenticação no serviço FTP:

- Usuário: `msfadmin`
- Senha: `msfadmin`
- Serviço: FTP
- Porta: 21

O resultado confirmou a possibilidade de identificar credenciais fracas utilizando uma lista controlada de senhas.

## 8. Análise de autenticação HTTP — DVWA

Foi utilizada a aplicação DVWA para estudar o formulário de autenticação Brute Force.

Foram analisados os níveis:

- **LOW:** ausência de tratamento adicional das entradas no código analisado.
- **MEDIUM:** utilização de `mysql_real_escape_string()`.
- **HIGH:** utilização de `stripslashes()`, `mysql_real_escape_string()` e atraso de três segundos após uma tentativa inválida.

Também foram identificados:

- Método HTTP GET.
- Campos `username`, `password` e `Login`.
- Cookie de sessão `PHPSESSID`.
- Cookie de configuração `security`.

A análise do formulário e do código-fonte foi realizada, mas a auditoria automatizada HTTP com Medusa não foi concluída.

## 9. Segurança e prevenção

Algumas medidas importantes para reduzir riscos de ataques de força bruta:

- Implementar limitação de tentativas de autenticação.
- Utilizar atrasos progressivos após falhas.
- Implementar bloqueio temporário de contas quando apropriado.
- Utilizar autenticação multifator.
- Armazenar senhas com algoritmos seguros de hash, como Argon2id ou bcrypt.
- Utilizar consultas parametrizadas para evitar SQL Injection.
- Monitorar e registrar tentativas de autenticação.

## 10. Conclusão

O laboratório permitiu compreender, na prática, como identificar serviços de rede, preparar listas de credenciais e realizar auditorias de autenticação utilizando o Medusa.

O teste FTP demonstrou a identificação de credenciais válidas em um ambiente vulnerável. A análise do DVWA permitiu observar diferentes mecanismos de tratamento de entradas e atraso após falhas de autenticação.

A atividade reforçou a importância de senhas fortes, controles de tentativas e mecanismos adequados de proteção dos sistemas.

**Observação:** todos os testes foram realizados em ambiente virtual isolado e controlado, exclusivamente para fins educacionais.
