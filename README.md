Desafio usando Kali Linux, metasploitable 2 e Medusa

Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático de cibersegurança, com o objetivo de estudar e simular ataques de força bruta (Brute Force) e Password Spraying em um ambiente controlado.

O laboratório utiliza o Kali Linux como máquina de auditoria e uma máquina virtual vulnerável como alvo, permitindo explorar diferentes serviços de autenticação e compreender a importância de implementar mecanismos de proteção contra tentativas indevidas de acesso.

Além da execução dos testes, o projeto contempla a configuração da infraestrutura virtualizada, reconhecimento de serviços, utilização de wordlists e documentação dos procedimentos realizados.

Todos os testes foram realizados em ambiente local e isolado, exclusivamente para fins educacionais.

Objetivos
Configurar um laboratório virtual utilizando VMware.
Compreender o funcionamento da ferramenta Medusa.
Identificar serviços disponíveis em uma máquina vulnerável.
Simular tentativas de autenticação em serviços FTP, HTTP e SMB.
Compreender o funcionamento de ataques de força bruta e Password Spraying.
Utilizar wordlists para testes controlados.
Identificar possíveis falhas nos mecanismos de autenticação.
Conhecer medidas de prevenção e mitigação.

Ambiente utilizado
Componente	Descrição
Máquina de auditoria	Kali Linux
Máquina alvo	Metasploitable 2 / DVWA
Virtualização	VMware
Ferramenta principal	Medusa 2.3
Reconhecimento	Nmap
Enumeração SMB	enum4linux
Serviços estudados	FTP, HTTP e SMB

Topologia do laboratório:

Kali Linux: máquina utilizada para executar as ferramentas de auditoria.
Metasploitable 2: máquina vulnerável utilizada como alvo.
DVWA: aplicação web vulnerável utilizada para estudar autenticação HTTP.
Rede virtual isolada: comunicação entre as máquinas sem exposição intencional dos testes à internet.
1. Configuração do ambiente

Foram criadas duas máquinas virtuais utilizando VMware:

Kali Linux: sistema operacional utilizado para os testes.
Metasploitable 2: sistema operacional vulnerável utilizado no laboratório.

As máquinas foram configuradas em uma rede virtual isolada para permitir a comunicação entre elas(Host-only).

Identificação do endereço IP

Para identificar o endereço IP da máquina:

bash
ifconfig

Verificação da conectividade

Para verificar se a máquina alvo está acessível:

bash
ping -c 3 192.168.119.129


O parâmetro -c 3 determina que sejam enviados três pacotes ICMP.

2. Reconhecimento de serviços com Nmap

Antes de realizar os testes de autenticação, foi utilizado o Nmap para identificar serviços e portas disponíveis na máquina alvo.

bash
nmap -sV -p 21,22,80,445,139 192.168.119.129

Portas analisadas
Porta	Serviço	Finalidade
21	FTP	Transferência de arquivos
22	SSH	Acesso remoto seguro
80	HTTP	Aplicações web
139	NetBIOS	Compartilhamento de recursos
445	SMB	Compartilhamento de arquivos e recursos

EXEMPLO RETORNO
PORT    STATE SERVICE     VERSION
21/tcp  open  ftp         vsftpd 2.3.4
22/tcp  open  ssh         OpenSSH 4.7p1 Debian 8ubuntu1 (protocol 2.0)
80/tcp  open  http        Apache httpd 2.2.8 ((Ubuntu) DAV/2)
139/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
445/tcp open  netbios-ssn Samba smbd 3.X - 4.X (workgroup: WORKGROUP)
MAC Address: 00:0C:29:48:8F:AF (VMware)
Service Info: OSs: Unix, Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 15.73 seconds

O parâmetro -sV permite identificar as versões dos serviços encontrados.

3. Criação das wordlists

Foram criados arquivos de texto contendo nomes de usuários e senhas para utilização nos testes.

Lista de usuários
bash
echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt


O comando cria um arquivo chamado users.txt, contendo os usuários informados, cada um em uma linha.

Lista de senhas

O arquivo pass.txt contém as senhas utilizadas nos experimentos.

As listas foram mantidas simples e pequenas, com finalidade exclusivamente didática.

4. Testes de autenticação FTP

O FTP foi um dos serviços utilizados para estudar a validação de credenciais.

Verificação manual do serviço
bash
ftp 192.168.119.129


Esse comando inicia uma conexão com o serviço FTP da máquina alvo.

Auditoria com Medusa

O Medusa é uma ferramenta de auditoria de autenticação que permite testar credenciais em diferentes serviços.

Para consultar os parâmetros disponíveis no módulo FTP:

bash
medusa -M ftp -q


O módulo FTP permite realizar testes controlados de autenticação utilizando as listas de usuários e senhas.

5. Testes de autenticação HTTP — DVWA

Nesta etapa foi utilizada a aplicação DVWA (Damn Vulnerable Web Application) para estudar mecanismos de autenticação em aplicações web.

O formulário de login utilizado possui os seguintes campos:

text
username
password
Login


O corpo do formulário, no formato URL-encoded, foi identificado como:

text
username=123&password=123&Login=Login

Análise do módulo HTTP do Medusa

Para consultar as opções disponíveis no módulo HTTP:

bash
medusa -M http -q


Durante os experimentos, foram analisadas as opções:

DIR: diretório ou caminho do recurso HTTP.
METHOD: método HTTP utilizado.
CUSTOM-HEADER: permite especificar cabeçalhos HTTP adicionais.
USER-AGENT: define o User-Agent da requisição.
AUTH: especifica o tipo de autenticação HTTP.

Observação técnica: a documentação do módulo HTTP do Medusa 2.3 consultada durante o laboratório não apresenta uma opção explícita para definir o corpo de um formulário POST. 
Por isso, as tentativas de utilizar parâmetros como FORM-DATA e FORM não devem ser consideradas configurações comprovadamente funcionais desse módulo.

Essa investigação foi importante para compreender que diferentes módulos e ferramentas possuem parâmetros e mecanismos de autenticação específicos.

6. Enumeração SMB

O SMB foi estudado para compreender a exposição de informações relacionadas ao compartilhamento de recursos e à identificação de usuários.

Para realizar a enumeração:

bash
enum4linux -a 192.168.119.129 | tee enum4_output.txt


O comando executa uma enumeração de informações SMB e salva a saída no arquivo enum4_output.txt.

O parâmetro -a solicita um conjunto amplo de verificações.

A saída pode auxiliar na identificação de informações como:

Nome do sistema.
Domínio ou grupo de trabalho.
Informações de compartilhamento.
Usuários identificáveis.
Configurações relacionadas ao serviço SMB.
7. Password Spraying

O Password Spraying é uma técnica de auditoria de autenticação na qual uma senha é avaliada em relação a diferentes contas, em vez de testar muitas senhas contra uma única conta.

A diferença fundamental é:

Técnica	Característica
Brute Force	Testa diversas senhas para uma conta ou conjunto de contas.
Password Spraying	Testa uma senha ou um pequeno conjunto de senhas em diversas contas.

O laboratório permitiu estudar essa diferença e observar como políticas de bloqueio e monitoramento podem influenciar a detecção dessas atividades.

8. Recomendações de segurança e mitigação

Os testes realizados demonstram a importância de implementar mecanismos de proteção nos serviços de autenticação.

Recomendações

1. Política de senhas

Exigir senhas fortes e exclusivas.
Evitar senhas padrão.
Bloquear credenciais conhecidas como comprometidas.

2. Proteção contra tentativas excessivas

Implementar limitação de tentativas de autenticação.
Aplicar bloqueios temporários ou mecanismos progressivos de espera.
Monitorar tentativas repetidas de login.

3. Autenticação multifator

Implementar MFA sempre que possível.
Exigir um segundo fator para acessos sensíveis.

4. Monitoramento

Registrar tentativas de autenticação.
Monitorar padrões incomuns de acesso.
Gerar alertas para atividades suspeitas.

5. Segurança de serviços

Desabilitar serviços desnecessários.
Restringir o acesso ao FTP e SMB.
Utilizar protocolos seguros.
Manter sistemas e aplicações atualizados.
9. Principais aprendizados

Durante a realização deste projeto, foi possível:

Configurar um ambiente virtualizado para estudos de segurança ofensiva.
Compreender a comunicação entre máquinas em uma rede isolada.
Utilizar o Nmap para reconhecimento de serviços.
Conhecer a estrutura e os módulos do Medusa.
Compreender a utilização de wordlists.
Estudar os mecanismos de autenticação FTP, HTTP e SMB.
Diferenciar ataques de força bruta e Password Spraying.
Investigar limitações de compatibilidade entre ferramentas e módulos.
Identificar medidas de mitigação contra ataques de autenticação.

Um dos principais aprendizados foi compreender que nem todos os módulos de uma ferramenta suportam os mesmos parâmetros. A análise da documentação e da implementação é fundamental para utilizar corretamente cada recurso.

10. Evidências do laboratório

<img width="1460" height="938" alt="image" src="https://github.com/user-attachments/assets/4530f168-a44e-4b14-b836-b37b6a8b1cb5" />
<img width="1904" height="910" alt="image" src="https://github.com/user-attachments/assets/6fcc6c57-9449-4a39-bcfa-f11fcd7067b7" />

Aviso legal

Este projeto possui finalidade exclusivamente educacional.
Todas as atividades foram desenvolvidas em ambiente virtual controlado, com máquinas configuradas para fins de estudo.
A utilização das ferramentas apresentadas deve ocorrer somente em sistemas próprios ou mediante autorização expressa dos responsáveis.
O autor não se responsabiliza pelo uso indevido das técnicas e ferramentas apresentadas.

Considerações finais

Este laboratório proporcionou uma experiência prática de segurança ofensiva, permitindo compreender como ferramentas de auditoria podem ser utilizadas para avaliar mecanismos de autenticação e identificar possíveis fragilidades em serviços de rede e aplicações web.
Mais do que executar comandos, o objetivo foi entender o funcionamento das ferramentas, interpretar seus resultados, investigar limitações técnicas e reconhecer a importância das medidas defensivas.
Projeto desenvolvido para fins de estudo e portfólio em Cibersegurança.
