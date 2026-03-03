Um servidor do Exchange foi comprometido com ransomware. Use o Splunk para investigar como os invasores comprometeram o servidor.

----------------
## Informações

Alguns funcionários da sua empresa relataram que não podem fazer login no Outlook. O administrador do sistema do Exchange também informou que ele não pode fazer login no Centro de Administração do Exchange. Após a triagem inicial, eles descobriram alguns arquivos de readme estranhos estabelecidos no servidor do Exchange.

Abaixo está uma cópia da nota de ransomware.
![](Imagens/1.png)

Abaixo estão as mensagens de erro que o administrador do Exchange e os funcionários veem quando tentam acessar qualquer coisa relacionada ao Exchange ou ao Outlook.  

**Painel de controle do câmbio:**  
![](Imagens/2.png)

**Acesso à Web do Outlook** :
![](Imagens/3.png)  

**Tarefa** : Você é designado para investigar esta situação. Use o Splunk para responder às perguntas abaixo sobre o ransomware Conti.

-------
## Responda as perguntas abaixo 

-  Você consegue identificar a localização do ransomware? 
  
  Ao navegar por todos os os campos do splunk e olhar o campo **CurrentDirectory**, percebemos que existe apenas 1 arquivo dentro do diretório **c:\Users\Administrator\Documents**, e ao investigarmos qual arquivo existe, percebemos que é um executável **cmd.exe** e não é normal ele se encontrar nesse diretório, sendo assim o malware se encontra em: **C:\Users\Administrator\Documents\cmd.exe**![](Imagens/4.png)
  
-  Qual é o Sysmon event ID para o evento de criação de arquivos relacionados? 
  
  É o código 11
 ![](Imagens/5.png)
  
- Você pode encontrar o hash MD5 do ransomware?
 
 É **290C7DFB01E50CEA9E19DA81A781AF2C**:
 ![](Imagens/6.png)
 
- Qual arquivo foi salvo em vários locais de pasta?  
  
  Foi o arquivo readme.txt:
  ![](Imagens/7.png)
  
- Qual foi o comando que o invasor usou para adicionar um novo usuário ao sistema comprometido?
  
  Foi o comando: net user /add securityninja hardToHack123$
  ![](Imagens/8.png)
  
- O atacante migrou o processo para uma melhor persistência. Qual é a imagem de processo migrado (executável) e qual é a imagem original do processo (executável) quando o invasor entrou no sistema?
  
  Filtrando por **index=* EventCode=8**, conseguimos obter os resultados: **C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe,C:\Windows\System32\wbem\unsecapp.exe**
  ![](Imagens/9.png)
  
- O atacante também recuperou os hashes do sistema. Qual é a imagem de processo usada para obter os hashes do sistema? 
  
  No mesmo filtro, conseguimos descobrir pela TargetImage: **C:\Windows\System32\lsass.exe**
  ![](Imagens/10.png)
  
- Qual é o shell da web que o exploit implantou no sistema? 
  
  Filtrando pelo IIS e método POST, conseguindo o resultado de alguns arquivos .aspx, removemos o default.aspx após avaliarmos que não teve mudanças no arquivos, e conseguimos achar um arquivo suspeito chamado: **i3gfPctK1c2x.aspx**
  ![](Imagens/11.png)
  
- Qual é a linha de comando que executou este shell da web?
  
  Filtramos então pela resposta anterior e observamos o **CommandLine** campo:
  **attrib.exe -r \\\\win-aoqkg2as2q7.bellybear.local\C$\Program Files\Microsoft\Exchange Server\V15\FrontEnd\HttpProxy\owa\auth\i3gfPctK1c2x.aspx**
  ![](Imagens/12.png)
  
- Que três CVEs essa exploração fez alavancagem? Forneça a resposta em ordem crescente.
  
  Foram as CVEs: **CVE-2018-13374, CVE-2018-13379, CVE-2020-0796.*

----------

## Conclusão 

O challenge **Conti**, da plataforma TryHackMe, simula um incidente real associado ao grupo de ransomware Conti, permitindo a reconstrução técnica completa da cadeia de ataque em ambiente corporativo Windows. O acesso inicial ocorreu por meio da exploração de vulnerabilidades críticas no SSL VPN da Fortinet (CVE-2018-13374 e CVE-2018-13379), caracterizando **Exploit Public-Facing Application (T1190)** e resultando na obtenção de credenciais válidas para acesso remoto.

Posteriormente, o atacante realizou movimentação lateral explorando a CVE-2020-0796 (SMBGhost) em sistemas Microsoft Windows, possibilitando execução remota de código e expansão do comprometimento, alinhado à técnica **Exploitation of Remote Services (T1210)**. Durante a fase de pós-exploração, foram observadas técnicas de **Process Injection (T1055)** para migração de processos, além de **OS Credential Dumping (T1003)** mediante acesso ao processo LSASS para extração de hashes. Também foi identificada a implantação de web shell `.aspx` em servidor IIS, caracterizando **Server Software Component Web Shell (T1505.003)** como mecanismo de persistência e controle remoto.

O laboratório evidencia um encadeamento coerente de técnicas conforme o framework MITRE ATT&CK, demonstrando como falhas expostas externamente podem evoluir para comprometimento total do domínio quando combinadas com movimentação lateral, dumping de credenciais e persistência em servidores críticos.

![](Imagens/13.png)
