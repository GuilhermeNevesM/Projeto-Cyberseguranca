# Auditoria de Autenticação com Kali Linux e Medusa

## 1. Sobre o projeto

Projeto desenvolvido como parte do desafio da DIO, com o objetivo de estudar técnicas de auditoria de autenticação e compreender os riscos relacionados a tentativas indevidas de acesso.

Foram utilizados Kali Linux, Medusa, Metasploitable 2 e DVWA em um ambiente virtual controlado.

## 2. Ambiente utilizado

Sistema de testes: Kali Linux
Máquina vulnerável: Metasploitable2 
Aplicação web: DVWA
Ferramenta de auditoria: Medusa
Virtualização: VirtualBox
Rede: Host-only 

## 3. Cenários estudados

### 3.1 FTP

Foi realizada a identificação do serviço FTP no Metasploitable 2, incluindo a análise da versão disponibilizada pelo servidor.

O objetivo foi compreender os riscos relacionados à autenticação em serviços de transferência de arquivos.

### 3.2 DVWA — Formulário Web

Foi utilizado o DVWA para estudar o comportamento de autenticação em formulários web.

Durante os testes, foram observadas as respostas HTTP para tentativas de login, incluindo redirecionamentos e mensagens de falha.

Também foi analisado o comportamento do Medusa diante das respostas da aplicação, identificando limitações na interpretação dos resultados de autenticação.

### 3.3 SMB — Password Spraying

Foi analisado o serviço SMB do Metasploitable 2, disponível nas portas 139 e 445.

O servidor aceitou a consulta anônima e apresentou os seguintes compartilhamentos:

| Compartilhamento | Tipo |
|---|---|
| print$ | Disk |
| tmp | Disk |
| opt | Disk |
| IPC$ | IPC |
| ADMIN$ | IPC |

Também foi estudado o conceito de Password Spraying e seus riscos para ambientes que possuem políticas de autenticação inadequadas.

## 4. Resultados observados

- Identificação dos serviços FTP e SMB no Metasploitable 2.
- Identificação das portas 139 e 445.
- Consulta anônima aos compartilhamentos SMB permitida.
- Identificação de cinco compartilhamentos.
- Análise das respostas de autenticação do DVWA.
- Estudo das limitações do Medusa em formulários web.
- Compreensão dos conceitos de Brute Force e Password Spraying.

## 5. Evidências

As evidências do laboratório podem ser organizadas nesta estrutura:

```text
Projeto-Cyberseguranca/
├── README.md
├── images/
│   ├── dvwa.png
│   ├── ftp.png
│   ├── medusa.png
│   ├── nmap-smb.png
│   ├── smb-anonimo.png
└── └── smb-logado.png
```

A utilização do Kali Linux e do Medusa, em conjunto com ambientes vulneráveis, contribuiu para estudar técnicas de auditoria, interpretar respostas de autenticação e reconhecer possíveis falhas de configuração.

A atividade também reforçou a importância de medidas preventivas para proteger serviços e aplicações contra acessos não autorizados.

---

**Aviso:** Todos os estudos foram realizados para fins educacionais, em ambiente virtual controlado.
