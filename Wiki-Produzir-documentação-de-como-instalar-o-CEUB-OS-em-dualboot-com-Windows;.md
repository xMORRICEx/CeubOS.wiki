CeubOS é um sistema operacional GNU-Linux baseado no deabian 10, criado com o objetivo de libertar as pessoas de sistemas populares e apresentar algo novo e funcional para usuarios iniciantes, estudantes e publicos em geral. 
Pessoas que possuem dificuldades no sistema linux devem seguir estes passos para ter não só um sistema operacional mas sim ambos sistemas sendo ele o padrão do usuario e o CeubOS, facilitando o aprendizado sem a necessidade de abandonar o seu sistema principal, Para isso é necessario a criação de um sistema DualBoot.


~DualBoot? DualBoot também conhecido como Multi-Boot é um sistema que permite que o usuario tenha mais de um sistema operacional na mesma maquina permitindo que o usuario selecione o sistema operacional que deseja iniciar ao ligar o computador.



- Para a instalação do CeubOS será necessario um DVD ou Pendrive de 4gb ou mais.

_realize o download da ISO do CeubOS no link:_ https://sourceforge.net/projects/ceubos/files/build/



Após o Download do arquivo, é necessário a utilização de aplicativos seja para gravar a imagem no disco ou para criar o pendrive-Bootavel.

_Para nossa sorte existe um programa que funciona nos dois sistemas:_



**Linux|Windows:**
| Linux e Windows |  Download  |
| ------------- | ---------- |                 
| BalenaEtcher  | https://www.balena.io/etcher/ |



Para abrir o aplicativo no linux é so extrair os arquivos para algum local, após extrair só é necessário clicar duas vezes no BalenaEtcher.appimage;<br>No caso do windows apenas click em (next/install) e execute o atalho na área de trabalho.

<img src="https://github.com/xMORRICEx/CeubOS/blob/master/balena%20(3).png" width="500">

1. - Selecione a ISO da qual foi feito download.
2. - Selecione o Pendrive que deseja transformar em bootavel. recomendado que esteja formatado(FAT32/NTFS).
3. - clique em FLASH!!
4. - Aguarde concluir...

Após a conclusão, o computador deve ser desligado e iniciado no modo de bios, para fazer isso deve ligar o computador pressionando a tecla da bios no teclado, essa tecla varia de computador para computador.<br>
Geralmente na inicialização do computador é listado as teclas e suas funções.

<img src="https://github.com/xMORRICEx/CeubOS/blob/master/bios.png" width="500">

~BIOS: é a sigla para Basic Input/Output System.

Ao entras na BIOS será necessário desativar o secure boot, Verifique também se sua placa tem suporte a UEFI, caso tenha Habilite.
infelizmente a BIOS varia dependendo do fabricante, porém os passos são os mesmos.
**Siga o passo a passo das imagens.** 

**Desabilite o secure-boot**

<img src="https://github.com/xMORRICEx/CeubOS/blob/master/disable-secure-boot.jpg" width="500">

**Defina o Pendrive como first-boot-device**

<img src="https://github.com/xMORRICEx/CeubOS/blob/master/Change-First-Boot-Device-in-BIOS-to-Boot-From-CDDVD.png" width="500">

**Altere a BIOS para UEFI caso sua placa mãe seja compativel**

<img src="https://github.com/xMORRICEx/CeubOS/blob/master/uefi-vs-bios-thumbnail.png" width="500">

_**salve as alterações e reinicie o computador, ele irá abrir uma tela mostrando duas opções de boot**_

1. selecione a primeira opção (chamada CeubOS-Live);
2. selecione a linguagem do sistema;
3. aguarde a inicialização do sistema;


- siga o passo a passo das imagens:

**abrira o instalador do sistema.**

<img src="https://github.com/xMORRICEx/CeubOS/blob/master/abrindo%20o%20instalador%20do%20sistema.jpg" width="500" 
height="500">


<img src="https://github.com/xMORRICEx/CeubOS/blob/master/bem%20vindo.jpg" width="500" 
height="350">


**selecione a sua Região:**


<img src="https://github.com/xMORRICEx/CeubOS/blob/master/sele%C3%A7%C3%A3o%20de%20linguagem.jpg" width="500" 
height="350">


**selecione o layout do teclado:**


<img src="https://github.com/xMORRICEx/CeubOS/blob/master/sele%C3%A7%C3%A3o%20de%20teclado.jpg" width="500" 
height="350">


Nessa etapa podemos fazer de duas formas, selecionar a primeira opção para instalar o linux ao lado do sistema ou fazer a instalação de forma manual, para fazer manualmente basta marcar a ultima opção:


<img src="https://github.com/xMORRICEx/CeubOS/blob/master/sele%C3%A7%C3%A3o-particionamento-manual.jpg" width="500" 
height="350">


Deve ser criado duas partições uma ROOT configurada como "/" e outra para ser reconhecida pela BIOS para que o computador inicie o sistema, essa segunda partição chamamos de "/BOOT" em alguns casos "/BOOT.efi".

