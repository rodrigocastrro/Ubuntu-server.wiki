
## Utilitários e Configurações Iniciais 

![05_04-7-dicas-de-como-melhorar-a-performance-do-servidor-da-sua-empresa-2](https://user-images.githubusercontent.com/95051352/235369497-770b59f9-5cf7-41ed-8870-17c5242f4b81.jpg)

Chegou o momento de iniciar as configurações e a instalação de serviços em nosso Ubuntu Server, agora que temos a máquina virtual pronta e o sistema operacional instalado.


***
## Configuração na Placa de Rede da Máquina Virtual
Conforme mencionado na seção anterior deste guia, é importante que a máquina virtual esteja desligada para as configurações de rede que serão realizadas a seguir.

![1](https://user-images.githubusercontent.com/95051352/235369635-71ce5da8-9da0-4ad3-b740-76d4bfc0b671.PNG)

Ao abrir o VirtualBox, você verá a tela inicial e deverá selecionar a máquina virtual desejada e, em seguida, clicar em "Configurações".

***
![2](https://user-images.githubusercontent.com/95051352/235369743-90effb34-f61b-49e8-8959-187a7d7f4ba8.PNG)

Para configurar a rede da sua máquina virtual, acesse a aba "Rede" nas configurações do VirtualBox e escolha a opção "Placa de rede em modo Bridge" na seção "Conectado a:".

>Placa em Modo Bridge: esse modo é semelhante ao NAT, pois é como se existisse uma rede entre a máquina host e a máquina convidada. Porém, ao invés de a máquina host realizar NAT, ela atua como se fosse uma bridge (ponte) entre a rede da máquina host e a rede da máquina convidada. É como se a máquina convidada estivesse na mesma rede que a máquina host está.

Feito isso, clique em "Ok" para guardar as alterações feitas, depois basta iniciar a VM através do botão "Iniciar".

***
## Configurações Iniciais
![3](https://user-images.githubusercontent.com/95051352/235369844-68c68dd3-d03b-4431-88b5-62d779e5776c.PNG)

Nesta etapa, você fará o login no sistema utilizando as informações de usuário e senha que foram cadastradas durante a etapa anterior deste guia.

***
![4](https://user-images.githubusercontent.com/95051352/235369872-8735c369-fda4-40cf-96d4-1b7f2bcdcbd7.PNG)

Após realizar o login, é necessário acessar o modo root no terminal usando o comando "sudo su" (será solicitada sua senha novamente), conforme mostrado na imagem acima.

> É importante lembrar que o modo root em um terminal se refere a um nível de privilégio de usuário no sistema operacional Linux e Unix, que permite executar comandos com permissões de superusuário. Isso dá acesso completo ao sistema, permitindo executar tarefas de gerenciamento de sistema que requerem privilégios elevados, como instalar ou atualizar software, modificar configurações de rede ou editar arquivos de sistema.

***
![5](https://user-images.githubusercontent.com/95051352/235369924-7412ee6d-2695-49f8-90c1-39186161d571.PNG)

Para realizar as atualizações no servidor, o próximo passo é utilizar o comando `"apt update && apt upgrade"` no terminal. Esse comando irá atualizar a lista de pacotes disponíveis e instalar as atualizações disponíveis para o sistema operacional Ubuntu. É importante manter o sistema atualizado para garantir a segurança e o bom funcionamento do servidor.

***
![6](https://user-images.githubusercontent.com/95051352/235370015-4cf7f7d0-d35c-4a26-a52c-1fb50176186d.PNG)

Nesta etapa, você será informado sobre o espaço em disco que as atualizações requerem. Pressione a tecla "Y" e, em seguida, pressione "Enter" para confirmar e continuar.

***
![7](https://user-images.githubusercontent.com/95051352/235370044-c4a9b432-107b-402a-99bb-96740e84cc64.PNG)

Nesta etapa, vamos proceder com a instalação de pacotes essenciais no servidor utilizando o comando `apt install nano inetutils-ping net-tools iptables iptraf-ng man-db openssh-server zip.`

* O pacote `nano` consiste em um editor de texto simples e de fácil utilização disponível em sistemas operacionais baseados em Unix, como Linux e macOS, para editar arquivos de texto diretamente no terminal.

* O `inetutils-ping` é um comando disponível em sistemas operacionais Unix e Linux que possibilita testar a conectividade de rede entre um host local e um host remoto usando o protocolo ICMP (Internet Control Message Protocol), permitindo verificar a acessibilidade de um determinado host remoto e medir o tempo de resposta entre hosts.

* Já o pacote `net-tools` é um conjunto de ferramentas de rede comumente utilizadas em sistemas operacionais baseados em Unix, como Linux.

* O `iptables` é uma ferramenta de firewall disponível em sistemas operacionais baseados em Unix, como Linux, que possibilita configurar e gerenciar o firewall do sistema, permitindo que administradores de rede controlem o tráfego de rede que entra e sai do sistema.

* O `iptraf-ng` é uma ferramenta de monitoramento de rede disponível em sistemas operacionais baseados em Unix, como Linux, permitindo monitorar o tráfego de rede em tempo real e exibir informações detalhadas sobre as conexões de rede ativas, estatísticas de tráfego, portas abertas e protocolos usados.

* O `man-db` é um utilitário disponível em sistemas operacionais baseados em Unix, como Linux, que possibilita visualizar e pesquisar páginas de manual ("man pages") de forma eficiente. As páginas de manual fornecem informações detalhadas sobre como utilizar comandos, bibliotecas e outros recursos do sistema.

* O `openssh-server` é uma implementação livre do protocolo SSH (Secure Shell), permitindo conexões seguras de rede entre dois sistemas. O openssh-server é um componente do OpenSSH que é instalado em um servidor remoto para permitir que usuários remotos se conectem ao servidor com segurança através de uma conexão criptografada SSH.

* Por fim, o pacote `zip` é um utilitário disponível em sistemas operacionais baseados em Unix, como Linux, que possibilita compactar arquivos em um arquivo zip, um formato comumente utilizado para compactar vários arquivos em um único arquivo, reduzindo o tamanho total do arquivo.

***
![8](https://user-images.githubusercontent.com/95051352/235370176-e64c590a-9242-4cf5-a6b7-5fa26be68d50.PNG)

Vamos agora editar as configurações do serviço SSH acessando o arquivo de configuração através do comando `"nano /etc/ssh/sshd_config"`.

***
![9](https://user-images.githubusercontent.com/95051352/235370216-7da36917-0803-445a-aab4-75d16d34f417.PNG)

Neste momento vamos alterar a linha de código onde está escrito "#Port 22".

***
![10](https://user-images.githubusercontent.com/95051352/235370225-95f8ad86-a1bc-4909-83af-eb455f02f31e.PNG)
Após a alteração, use `Ctrl + O` para salvar e `Ctrl + X` para sair.

***
![11](https://user-images.githubusercontent.com/95051352/235370237-0909a2ac-bbf7-46fb-954d-af526dd2b0fe.PNG)

Reinicie o serviço, para isso utilize `/etc/init.d/ssh restart`. Depois verifique o status do SSH através do comando `/etc/init.d/ssh status`.

***
![12](https://user-images.githubusercontent.com/95051352/235370255-fd59ed16-e641-4ecb-a27b-a2360fd552ec.PNG)

Pronto, está tudo certo e o serviço está funcionando corretamente. Vamos para a próxima etapa.

***
[Página anterior <](https://github.com/rodrigocastrro/Ubuntu-server/wiki)





