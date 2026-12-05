# DIO Cybersecurity — Medusa Lab

Projeto do desafio de Cybersecurity da DIO sobre segurança da autenticação em FTP, formulários web e SMB. Acompanhei as demonstrações com o Kali Linux e o Medusa e documentei as verificações que reproduzi no meu laboratório.

## Ambiente

Usei o Oracle VirtualBox com Kali Linux e Metasploitable 2 em uma rede *host-only* (`192.168.56.0/24`). O Kali usou `192.168.56.103` na `eth0` para alcançar o Metasploitable 2 em `192.168.56.104`. O DVWA estava hospedado no Metasploitable 2. No Kali, confirmei o Nmap 7.99 e o Medusa 2.3.

## Conectividade e reconhecimento

O `ping` retornou quatro respostas, com **0% de perda**. Em seguida, conferi com o Nmap se as quatro portas do desafio estavam acessíveis a partir do Kali.

```bash
ping -c 4 192.168.56.104
nmap -n -Pn -sT -p 21,80,139,445 192.168.56.104
```

![Ping do Kali para o Metasploitable 2](images/fase-02-kali-conectividade.png)

![Portas abertas identificadas pelo Nmap](images/fase-02-kali-nmap-portas.png)

| Portas TCP abertas | Serviço | Versão e fonte |
| --- | --- | --- |
| 21 | FTP | vsFTPd 2.3.4, confirmado pela saudação do servidor |
| 80 | HTTP | Apache 2.2.8 (Ubuntu), informado na [resposta HTTP](images/fase-02-kali-dvwa-http.png) |
| 139 e 445 | NetBIOS/SMB | Samba 3.0.20-Debian, informado pelo [binário `smbd`](images/fase-02-metasploitable-smb-versao-binario.png) |

## FTP

Conectei ao serviço com `ftp -n 192.168.56.104`. O servidor respondeu `220 (vsFTPd 2.3.4)`. Encerrei a sessão com `quit` sem enviar credenciais nessa verificação.

![Saudação do servidor FTP](images/fase-02-kali-ftp-banner.png)

Na aula, acompanhei como o Medusa usa listas de usuários e senhas para testar combinações. Para reduzir o risco em produção, é possível desativar o FTP quando ele for dispensável, usar transporte protegido e monitorar falhas de autenticação.

## Formulário web no DVWA

O endpoint `/dvwa/login.php` respondeu `HTTP/1.1 200 OK`, e o Firefox carregou o formulário. O log de acesso do Apache continha duas entradas `HEAD` com status `200`, compatíveis com as duas consultas de disponibilidade feitas do Kali. Essas entradas registram acesso à página e não indicam sucesso ou falha de login.

![Formulário de login do DVWA acessado pelo Kali](images/fase-02-kali-dvwa-formulario.png)

Na aula, acompanhei como respostas de um formulário podem sinalizar falhas de autenticação. Em produção, HTTPS protege o tráfego, e a limitação de tentativas e o monitoramento de falhas ajudam a reduzir o risco de adivinhação de senhas.

## SMB e password spraying

Confirmei que o `smbd` estava em escuta nas portas `139/TCP` e `445/TCP` e que ambas responderam à consulta do Nmap. Essas evidências registram a disponibilidade do serviço.

Na aula, acompanhei o cenário que combina enumeração de usuários com *password spraying*. A força bruta pode concentrar muitas senhas em uma conta. O *password spraying* distribui poucas senhas entre várias contas. Além de restringir a exposição do SMB e evitar senhas comuns, a defesa pode correlacionar falhas entre contas e origens em uma mesma janela de tempo.

## Aprendizado

Uma porta aberta confirma que o serviço está acessível. A saudação do FTP, o formulário do DVWA e as versões identificadas ajudam a caracterizar os serviços. Para demonstrar um resultado de autenticação, seria necessário registrar a resposta do serviço ou um evento de autenticação correspondente.