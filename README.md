# Laboratório de Cibersegurança — Kali Linux e Medusa

## Sobre o projeto

Este projeto foi desenvolvido como parte dos estudos de Cibersegurança na DIO (Digital Innovation One).

O objetivo é construir um laboratório prático utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA, para estudar vulnerabilidades relacionadas à autenticação e compreender técnicas de auditoria de senhas em ambientes controlados.

## Objetivos

- Compreender ataques de força bruta em diferentes serviços.
- Conhecer e utilizar a ferramenta Medusa.
- Realizar testes controlados em serviços FTP, HTTP e SMB.
- Identificar vulnerabilidades em mecanismos de autenticação.
- Estudar medidas de prevenção e mitigação.
- Documentar os procedimentos e resultados obtidos durante os testes.

## Ferramentas e tecnologias utilizadas

- **Kali Linux:** sistema operacional utilizado no laboratório de segurança.
- **Medusa:** ferramenta para testes de autenticação.
- **Metasploitable 2:** máquina virtual intencionalmente vulnerável.
- **DVWA:** aplicação web vulnerável para fins educacionais.
- **Oracle VirtualBox:** plataforma de virtualização.
- **Nmap:** ferramenta de descoberta e análise de serviços de rede.

## Ambiente de laboratório

O ambiente será configurado utilizando máquinas virtuais no Oracle VirtualBox.

A comunicação entre as máquinas será realizada por meio de uma rede Host-Only, permitindo a execução dos testes em um ambiente isolado e controlado.

## Cenários de estudo

1. **FTP:** estudo de auditoria de autenticação e tentativas controladas de senhas.
2. **HTTP (DVWA):** automação de tentativas de autenticação em formulário web.
3. **SMB:** estudo de password spraying e enumeração de usuários.
4. **Análise:** validação dos resultados e identificação de possíveis vulnerabilidades.
5. **Mitigação:** estudo de medidas para proteção contra ataques de força bruta.

## Medidas de segurança e prevenção

Durante o projeto, serão estudadas medidas de proteção, como:

- Utilização de senhas fortes.
- Implementação de limites de tentativas de autenticação.
- Bloqueio temporário após sucessivas tentativas inválidas.
- Monitoramento de logs de autenticação.
- Utilização de autenticação multifator (MFA).
- Restrição de acesso aos serviços de rede.

## Segurança e responsabilidade

Todos os testes serão realizados exclusivamente em máquinas virtuais próprias e ambientes de laboratório autorizados.

Nenhum teste será direcionado a sistemas, redes ou contas de terceiros.

## Status do projeto

**Em desenvolvimento.**

Os procedimentos, comandos utilizados, capturas de tela e resultados serão adicionados progressivamente conforme a execução das atividades.
