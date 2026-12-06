# DIO Cybersecurity — Medusa Lab

Projeto do desafio de Cybersecurity da DIO sobre segurança da autenticação em FTP, formulários web e SMB. Documentei as verificações feitas no meu laboratório com Kali Linux e Medusa.

## Ambiente

Montei o laboratório no Oracle VirtualBox com uma rede *host-only* (`192.168.56.0/24`).

| Componente | Função no laboratório |
| --- | --- |
| Kali Linux | Estação de testes. Usei a interface `eth0` com o endereço `192.168.56.103`. |
| Metasploitable 2 | Hospedou os serviços de estudo em `192.168.56.104`. |
| DVWA | Aplicação web hospedada no Metasploitable 2 para estudar a autenticação por formulário. |
| Ferramentas no Kali | Nmap 7.99 para verificar portas e Medusa 2.3 para os exercícios de autenticação. |

## Conectividade e reconhecimento

Verifiquei se o Kali conseguia alcançar o Metasploitable 2 e acessar as portas usadas no desafio.

### Etapas e evidências

| Etapa | Resultado observado | Evidência |
| --- | --- | --- |
| 1. Conectividade ICMP | Quatro respostas para quatro pacotes enviados, com 0% de perda. | [Captura do ping](images/fase-02-kali-conectividade.png) |
| 2. Consulta TCP | As quatro portas consultadas estavam abertas a partir do Kali. | [Captura do Nmap](images/fase-02-kali-nmap-portas.png) |

```bash
ping -c 4 192.168.56.104
nmap -n -Pn -sT -p 21,80,139,445 192.168.56.104
```

### Serviços identificados

| Portas TCP abertas | Serviço | Versão e fonte |
| --- | --- | --- |
| 21 | FTP | vsFTPd 2.3.4, informado na saudação do servidor. |
| 80 | HTTP | Apache 2.2.8 (Ubuntu), informado na [resposta HTTP](images/fase-02-kali-dvwa-http.png). |
| 139 e 445 | NetBIOS/SMB | Samba 3.0.20-Debian, informado pelo [binário `smbd`](images/fase-02-metasploitable-smb-versao-binario.png). |

## FTP

O FTP (*File Transfer Protocol*) é usado para transferir arquivos pela rede. Neste exercício, verifiquei a resposta do serviço, testei a autenticação no laboratório e confirmei o resultado com o cliente FTP.

### Etapas e evidências

| Etapa | Resultado observado | Evidência |
| --- | --- | --- |
| 1. Resposta do serviço | Usei `ftp -n 192.168.56.104` e recebi `220 (vsFTPd 2.3.4)`. Encerrei com `quit`, sem enviar credenciais. | [Saudação do servidor](images/fase-02-kali-ftp-banner.png) |
| 2. Preparação das listas | Preparei `users.txt` com quatro usuários e `pass.txt` com quatro senhas de estudo, uma entrada por linha. | Captura local das listas ([Captura local do FTP](../dio-cybersecurity-medusa-lab-evidencias-locais/ftp-wordlists-videoaula-preparacao-local.png)) |
| 3. Teste inicial com marcadores | O Medusa registrou seis entradas `ACCOUNT CHECK`, sem sucesso reportado. | Captura local da execução inicial ([Captura local do FTP](../dio-cybersecurity-medusa-lab-evidencias-locais/ftp-medusa-resultado-local.png)) |
| 4. Teste com as listas de estudo | O Medusa 2.3 reportou uma entrada `ACCOUNT FOUND` com `[SUCCESS]`. | Captura local do resultado ([Captura local do FTP](../dio-cybersecurity-medusa-lab-evidencias-locais/ftp-medusa-resultado-local-sucesso.png)) |

### Validação manual do acesso

Após o resultado do Medusa, validei o acesso com o cliente FTP no Kali.
O servidor respondeu `230 Login successful` e apresentou o prompt `ftp>`,
confirmando o login da conta de laboratório.

![Login manual aceito pelo servidor FTP](images/fase-02-kali-ftp-login-manual.png)

### Mitigações

Uma combinação de estudo foi aceita no teste de FTP. Em produção, as medidas abaixo reduzem o risco de adivinhação de senhas e limitam o impacto de um acesso indevido.

- **Eliminar credenciais padrão e senhas reutilizadas.** Desabilitar contas de exemplo e exigir senhas longas e únicas para cada conta ativa.
- **Reduzir a exposição do serviço.** Desativar o FTP se ele for dispensável. Se a transferência de arquivos for necessária, preferir SFTP e restringir o acesso por firewall às redes ou origens autorizadas.
- **Limitar tentativas de autenticação.** Aplicar atrasos progressivos ou bloqueios temporários por conta e por origem. Evitar bloqueios permanentes automáticos, que podem ser usados para impedir o acesso de usuários legítimos.
- **Monitorar falhas e acessos bem-sucedidos.** Registrar horário, origem, conta e resultado sem gravar senhas. Alertar para falhas concentradas em uma conta, falhas distribuídas entre várias contas e sucessos após uma sequência de falhas.
- **Limitar o impacto de uma conta comprometida.** Conceder acesso somente aos diretórios e às operações necessários, com permissões de escrita apenas quando exigidas.

## Formulário web no DVWA

O DVWA (*Damn Vulnerable Web Application*) é uma aplicação de treinamento
em segurança web. No formulário de login, comparei a resposta do navegador
com os resultados do Medusa. Reutilizei as listas de estudo do FTP.

### Etapas e evidências

| Etapa | Resultado observado | Evidência |
| --- | --- | --- |
| 1. Disponibilidade do formulário | O endpoint `/dvwa/login.php` respondeu `200 OK`, e o Firefox carregou o formulário. O Apache registrou duas entradas `HEAD` com status `200`, compatíveis com as consultas do Kali. | [Resposta HTTP](images/fase-02-kali-dvwa-http.png) · [Formulário no Firefox](images/fase-02-kali-dvwa-formulario.png) |
| 2. Validação no navegador | O envio do formulário recebeu `302 Found`. A requisição seguinte retornou `200 OK`, e o DVWA exibiu `Login failed`. | Captura local do Firefox ([Captura local do DVWA](../dio-cybersecurity-medusa-lab-evidencias-locais/dvwa-firefox-login-rejeitado.png)) |
| 3. Teste com o módulo `http` | O Medusa 2.3 exibiu avisos `Invalid method` e marcou várias combinações como `[SUCCESS]`. | Preparação local ([Captura local do DVWA](../dio-cybersecurity-medusa-lab-evidencias-locais/dvwa-medusa-http-preparacao.png)) · Avisos e resultados locais ([Captura local do DVWA](../dio-cybersecurity-medusa-lab-evidencias-locais/dvwa-medusa-http-avisos.png)) · Segunda captura de avisos ([Captura local do DVWA](../dio-cybersecurity-medusa-lab-evidencias-locais/dvwa-medusa-http-opcoes-formulario.png)) |
| 4. Teste com o módulo `web-form` | Durante a execução, o Medusa reportou erros de código `302`. | Captura local do erro ([Captura local do DVWA](../dio-cybersecurity-medusa-lab-evidencias-locais/dvwa-medusa-web-form-erro-302.png)) |

![Formulário de login do DVWA acessado pelo Kali](images/fase-02-kali-dvwa-formulario.png)

### Analise de vulnerabilidade de formulários WEB

#### Análise e investigação de falsos positivos

Consultei a documentação, analisei o tráfego HTTP e inspecionei o código-fonte
do Medusa. A tentativa manual mostrou que o DVWA podia redirecionar para uma
página com status `200` e ainda assim exibir `Login failed`. Já as marcações
`[SUCCESS]` do módulo `http` ficaram sem validação de sessão autenticada e foram
tratadas como potenciais falsos positivos. O módulo `web-form` reportou erros
`302` nesse ambiente.

**Resultado.** O teste automatizado ficou inconclusivo. Para confirmar uma
autenticação, é preciso verificar o estado da sessão ou a resposta da aplicação
após o envio do formulário.

### Mitigações

- **Proteger a comunicação.** Usar HTTPS no formulário de login e nas páginas autenticadas.
- **Limitar tentativas.** Aplicar atrasos progressivos e limites por conta e por origem para reduzir a adivinhação de senhas.
- **Reforçar a autenticação.** Eliminar credenciais padrão e oferecer autenticação multifator onde a aplicação permitir.
- **Monitorar resultados de autenticação.** Registrar sucessos e falhas na aplicação sem gravar senhas. Correlacionar esses eventos com o tráfego HTTP para investigar padrões de tentativas.

## Ataque em cadeia

O exercício estuda como nomes de contas expostos pelo SMB podem servir de
entrada para um cenário de password spraying no Metasploitable 2.

**SMB (Server Message Block)** é um protocolo de rede usado para compartilhar
arquivos, pastas e impressoras. Neste laboratório, o Samba atendia nas portas
`139/TCP` e `445/TCP`, ambas acessíveis a partir do Kali.

**Password spraying** consiste em testar uma ou poucas senhas contra várias
contas. A força bruta concentrada em uma conta produz um padrão diferente,
com muitas tentativas para o mesmo usuário.

### Etapas e evidências

| Etapa | O que a captura mostra |
| --- | --- |
| 1. Enumeração com `enum4linux` | O comando foi preparado para gravar a saída em `enum4_output.txt`. A captura termina antes da execução. Preparação da enumeração ([Captura local do SMB](../dio-cybersecurity-medusa-lab-evidencias-locais/smb-enumeracao-preparacao.png)) |
| 2. Leitura do arquivo | O comando `less enum4_output.txt` aparece digitado. O conteúdo do arquivo ainda não foi mostrado. [Preparação da leitura](images/smb-leitura-preparacao.png) |
| 3. Preparação das listas | Os comandos de criação mostram três entradas previstas para `smb_userss.txt` e quatro para `smb_pass.txt`. O terminal voltou ao prompt após os dois comandos, sem mostrar uma leitura dos arquivos. Preparação da lista de usuários ([Captura local do SMB](../dio-cybersecurity-medusa-lab-evidencias-locais/smb-lista-usuarios-preparacao.png)) · Preparação das duas listas ([Captura local do SMB](../dio-cybersecurity-medusa-lab-evidencias-locais/smb-listas-laboratorio.png)) |
| 4. Preparação e execução do teste SMB | O Medusa 2.3 registrou uma ocorrência de `ACCOUNT FOUND` e reportou `SUCCESS (ADMIN$ - Access Allowed)`. Preparação ([Captura local do SMB](../dio-cybersecurity-medusa-lab-evidencias-locais/smb-medusa-preparacao.png)) · Resultado ([Captura local do SMB](../dio-cybersecurity-medusa-lab-evidencias-locais/smb-medusa-resultado.png)) |

### Resultado do teste SMB

A saída do Medusa mostra verificações de combinações de usuário e senha e
uma combinação aceita. A ordem exibida agrupa várias senhas por usuário.
Por isso, a evidência confirma o teste de credenciais no SMB, enquanto a
distribuição típica de um password spraying não está demonstrada.

O print de preparação mostra `smb_userss.txt`, mas a execução mostra
`smb_users.txt`. O conteúdo do arquivo usado na execução e sua relação
com a saída da enumeração não foram verificados nas capturas disponíveis.

### Validação com smbclient

Após o resultado do Medusa, usei o `smbclient` no Kali com a conta do
laboratório. O cliente listou os compartilhamentos oferecidos pelo
servidor, entre eles `print$`, `tmp`, `opt`, `IPC$` e `ADMIN$`.
A captura comprova a listagem. Permissões de leitura e escrita dentro
dos compartilhamentos ficaram fora do teste.

![Listagem dos compartilhamentos SMB com smbclient](images/fase-02-kali-smb-listagem.png)

### Mitigações

- **Eliminar credenciais previsíveis.** Desabilitar contas de exemplo e contas sem uso. Adotar senhas longas e únicas e impedir o uso de senhas comuns ou já comprometidas.
- **Restringir a exposição do SMB.** Limitar as portas `445/TCP` e `139/TCP` às redes e aos clientes autorizados. Desabilitar sessões anônimas e acesso de convidado quando dispensáveis.
- **Aplicar menor privilégio.** Revisar as permissões dos compartilhamentos, limitar acesso administrativo e conceder escrita somente onde ela for necessária.
- **Modernizar o serviço.** Atualizar o Samba e desativar SMB1 nos ambientes compatíveis. A captura mostra reconexão com SMB1 para listar o grupo de trabalho.
- **Monitorar falhas distribuídas.** Correlacionar falhas de autenticação entre contas, origens e intervalos de tempo. Investigar sucessos após séries de falhas e aplicar bloqueios temporários com critérios que reduzam o impacto sobre usuários legítimos.

## Aprendizados

- **Reconhecimento.** O ping registrou a conectividade entre as VMs. O Nmap confirmou quais portas estavam acessíveis a partir do Kali.
- **FTP.** A resposta `230 Login successful` confirmou o acesso manual após o sucesso reportado pelo Medusa.
- **DVWA.** O estado da sessão e a mensagem da aplicação são as evidências necessárias para interpretar o resultado do login após um redirecionamento.
- **SMB.** A listagem mostrou os compartilhamentos oferecidos. O acesso ao conteúdo exigiria validação própria.

Os links de evidência apontam para imagens no repositório ou para o acervo local do laboratório. No GitHub, apenas as imagens incluídas no repositório ficam acessíveis.
