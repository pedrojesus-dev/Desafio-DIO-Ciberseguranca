# Desafio-DIO-Ciberseguran-a
Projeto pratico de cibersegurança utilizando kali linux e medusa para ataques simulados no metasploitable 2

# 1. FTP

### 1.1. Configuração e conectividade

Primeiramente, configurei duas máquinas virtuais no VirtualBox: Kali Linux e Metasploitable 2.

Após configurar a rede interna, verifiquei os endereços IP das máquinas utilizando:

- `ip a` — no Kali Linux.
- `ifconfig` — no Metasploitable 2.

Os endereços identificados foram:

- Kali Linux: `192.168.56.103`
- Metasploitable 2: `192.168.56.102`

Em seguida, utilizei o comando `ping` para verificar a comunicação entre as duas máquinas.

Os testes foram concluídos com sucesso, sem perda de pacotes.

### 1.2. Identificação do serviço FTP

Com a comunicação estabelecida, utilizei o Nmap para verificar as portas abertas e os serviços disponíveis na máquina Metasploitable 2.

Durante a verificação, encontrei a porta 21 (FTP) aberta, indicando que o serviço estava ativo e aceitando conexões.

### 1.3. Teste de autenticação FTP

Após identificar o serviço, utilizei o comando:

`ftp 192.168.56.102`

Esse comando estabeleceu uma conexão FTP com o Metasploitable 2.

O servidor solicitou um nome de usuário e uma senha. Para testar a autenticação, informei `a` nos dois campos.

O servidor recusou as credenciais e apresentou as mensagens:

- `530 Login incorrect`
- `Login failed`

Depois disso, utilizei `close` para encerrar a conexão e `quit` para sair do cliente FTP.

### 1.4. Preparação do Medusa

Instalei e verifiquei o funcionamento do Medusa.

Utilizei os seguintes comandos:

- `medusa -h` — para consultar as opções disponíveis.
- `medusa -d` — para consultar os módulos disponíveis na ferramenta.

Também preparei dois arquivos de texto para o experimento:

- `users.txt`: lista de usuários.
- `pass.txt`: lista de senhas.

Cada informação foi organizada em uma linha separada.

# 2. DVWA — Auditoria de autenticação Web

### 2.1. Teste de autenticação

Com as listas de usuários e senhas preparadas, realizei um teste de auditoria de autenticação na aplicação DVWA, utilizando o módulo HTTP do Medusa.

O teste permitiu identificar uma combinação de credenciais válida no ambiente de laboratório:

- Usuário: `admin`
- Senha: `password`

Após identificar as credenciais, realizei o login manualmente e confirmei que o acesso à aplicação DVWA foi possível.

### 2.2. Resultados e observações

Durante o experimento, foi possível:

- Identificar a página de autenticação do DVWA.
- Realizar testes de autenticação no ambiente controlado.
- Identificar uma combinação de credenciais válida.
- Confirmar o acesso à aplicação.

# 3. SMB

### 3.1. Teste de autenticação

No cenário SMB, realizei um teste de auditoria de autenticação utilizando o Medusa e as listas de usuários e senhas preparadas anteriormente.

Durante o experimento, a ferramenta apresentou diversas tentativas e identificou uma combinação de usuário e senha válida por meio da mensagem `FOUND`.

### 3.2. Verificação dos compartilhamentos

Após identificar as credenciais, utilizei o cliente `smbclient` para consultar os compartilhamentos SMB disponíveis no servidor.

O programa solicitou a senha do usuário informado. Após inserir as credenciais identificadas, foi possível verificar a resposta do servidor e os compartilhamentos disponíveis.

É importante destacar que listar os compartilhamentos não significa obter acesso completo ao sistema. Isso depende das permissões concedidas ao usuário.

# 4. Considerações finais

Os experimentos permitiram estudar diferentes cenários de autenticação em serviços FTP, aplicações Web e SMB.

Durante o projeto, foi possível:

- Configurar duas máquinas virtuais em uma rede isolada.
- Verificar a conectividade entre as máquinas.
- Identificar serviços e portas abertas utilizando o Nmap.
- Observar a resposta de um servidor FTP diante de credenciais inválidas.
- Conhecer e utilizar o Medusa em um ambiente de laboratório.
- Preparar listas de usuários e senhas para os experimentos.
- Estudar a autenticação em aplicações Web e serviços SMB.
- Compreender a importância de proteger serviços contra tentativas repetidas de autenticação.

Os testes reforçaram a importância de utilizar senhas fortes, limitar tentativas de login, monitorar atividades suspeitas e configurar corretamente as permissões de acesso.

# 5. Recomendações de mitigação

Com base nos experimentos realizados, é possível identificar algumas medidas que ajudam a prevenir ataques de força bruta e acessos não autorizados.

### 5.1. FTP

- Preferir SFTP ou FTPS em vez de FTP sem criptografia.
- Utilizar senhas fortes e exclusivas para cada conta.
- Limitar tentativas consecutivas de autenticação.
- Monitorar tentativas de login suspeitas.
- Desativar o serviço FTP quando não for necessário.

### 5.2. Aplicações Web (DVWA)

- Implementar limites de tentativas de login.
- Utilizar atrasos progressivos após falhas consecutivas.
- Adotar autenticação multifator (MFA).
- Armazenar senhas utilizando algoritmos seguros de hash, como Argon2id ou bcrypt.
- Monitorar tentativas repetidas de autenticação e atividades suspeitas.

### 5.3. SMB

- Desativar versões inseguras ou obsoletas do protocolo, como SMBv1.
- Utilizar senhas fortes e exclusivas.
- Limitar tentativas consecutivas de autenticação.
- Restringir o acesso aos compartilhamentos conforme a necessidade de cada usuário.
- Evitar disponibilizar o serviço SMB para redes não confiáveis.
- Monitorar tentativas de acesso não autorizado.

### 5.4. Considerações gerais

Os experimentos demonstram que senhas simples ou previsíveis podem facilitar o acesso não autorizado quando os serviços não possuem mecanismos adequados de proteção.

Por isso, é importante combinar senhas fortes, controle de tentativas, permissões adequadas e monitoramento constante para aumentar a segurança dos sistemas.
