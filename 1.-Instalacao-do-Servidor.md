# Instalação do Servidor
## O que é Ubuntu Server ? 

![Wallpaper Ubuntu](https://user-images.githubusercontent.com/95051352/235365881-4d34cb87-8276-42be-b752-a139933ce9d8.jpeg)

O Ubuntu Server é uma variante do sistema operacional Ubuntu direcionada especificamente para fins de servidor e infraestrutura de rede. Sua reputação é reconhecida pela facilidade de uso, estabilidade e segurança, o que o torna uma escolha amplamente utilizada para hospedar sites, servidores de arquivos, servidores de e-mail, servidores de banco de dados e outras funcionalidades.

Um dos principais pontos fortes do Ubuntu Server é sua visão de código aberto. Todo o sistema é construído a partir de software livre, permitindo que os usuários o personalizem e o modifiquem conforme suas necessidades. Além disso, a distribuição é atualizada frequentemente com patches de segurança e atualizações de software, garantindo a segurança e estabilidade do sistema.

***
## Download do arquivo `.iso`

Acesse o [site oficial](https://ubuntu.com/download/server) do Ubuntu Server e faça o download do arquivo `.iso` em seu computador.

![2](https://user-images.githubusercontent.com/95051352/235366098-cd8f7c35-2f34-4d2e-92fd-c383bd7a161b.png)

***
## Criando Uma Máquina Virtual
O primeiro passo é criar e configurar nossa máquina  virtual no VirtualBox

![2](https://user-images.githubusercontent.com/95051352/235366248-1488d050-2ea5-4293-bb5a-6fae451bf5e3.png)

Clique em novo para criar sua máquina 

***
![3](https://user-images.githubusercontent.com/95051352/235366331-ae6c47bf-cde9-4f94-8849-5b7fa51f3ef3.png)

Nesta etapa, você precisará selecionar um nome para a sua máquina, escolher o diretório onde ela será armazenada e apontar o arquivo `.iso`, que foi baixado do site oficial e está localizado na sua pasta de Downloads (a menos que você já o tenha movido para outro local).

***
![ser](https://user-images.githubusercontent.com/95051352/235366521-92a03813-cef9-4aa0-8168-097c20136397.png)

As opções de usuário e senha vêm preenchidas por padrão. Escolha um nome para seu servidor e clique em "Próximo".

***
![4](https://user-images.githubusercontent.com/95051352/235366561-655d5472-94dc-4ca8-adfd-d66716b6883d.png)

Aqui, na etapa atual, você encontrará as informações referentes ao hardware de sua máquina virtual, e precisará configurá-las de acordo com as limitações de seu próprio computador. No meu caso, por exemplo, estou utilizando 2 GB de memória e 2 núcleos de processador. Uma vez feitas as configurações, clique no botão "Próximo" para prosseguir.

***
![5](https://user-images.githubusercontent.com/95051352/235366599-dedf34ed-11c1-4e76-892f-dbbd44451fce.png)

Aqui você seleciona o tamanho do disco da sua máquina virtual, mais uma vez, você pode escolher de acordo com as limitações do seu computador, estou usando "até" 25 GB.

***
![6](https://user-images.githubusercontent.com/95051352/235366619-52d5a1d8-92c6-46a7-b648-aad35fff7270.png)

Este é o resumo da máquina virtual que acabamos de criar. Clique em "Finalizar".

***
## Instalação do Ubuntu Server 22.04
![7](https://user-images.githubusercontent.com/95051352/235366662-9f3bac5b-3002-4b2f-a106-73dd6ec34bd8.PNG)

O primeiro procedimento consiste em selecionar o idioma desejado. Para isso, utilize as setas de navegação (para cima e para baixo) e escolha a opção desejada. Em seguida, pressione a tecla "Enter" para selecionar o idioma escolhido e continuar com a instalação.

***
![8](https://user-images.githubusercontent.com/95051352/235366701-254179f7-be2b-46f7-ac1b-84116b0a8b81.PNG)


Nesta etapa, o instalador está questionando se você deseja instalar a versão mais atualizada do Ubuntu Server (23.04.2), que já está disponível. No entanto, vamos continuar com a versão 22.04.2, que é LTS. Para isso, clique no botão "Continue without updating", que significa "Continuar sem atualizar".

***
![9](https://user-images.githubusercontent.com/95051352/235366734-2bc7c851-af6f-45f7-9cdf-53934ff85c4a.PNG)

Escolha o idioma do teclado, clique "Concluído" para prosseguir.

***
![10](https://user-images.githubusercontent.com/95051352/235366749-8f2277d7-ea49-4ee4-9cb4-168be4b29562.PNG)

Aqui temos o tipo de instalação, escolha a "minimized" (minimizada).

***
![11](https://user-images.githubusercontent.com/95051352/235366807-33ec6155-dfbb-4abb-b8da-42f41ebcaf30.PNG)

Nesta fase, temos as informações referentes à rede. Como estou conectado à internet, as informações foram automaticamente preenchidas. No entanto, se você estiver com a internet desativada, clique em "Continuar sem rede".

*** 
![12](https://user-images.githubusercontent.com/95051352/235366820-a5b8353e-b111-4ec5-80a2-0a6ac014ec3c.PNG)

Como não estamos realizando configurações de proxy no momento, podemos pular esta etapa. Para fazer isso, clique no botão "Concluído".

***
![exe](https://user-images.githubusercontent.com/95051352/235367722-274b8556-f434-447a-9d35-a20ffdf93a5a.png)

Também não faremos alterações aqui, "Concluído".

***
![13](https://user-images.githubusercontent.com/95051352/235366871-87400b48-8736-451b-bfa4-1d87379c424b.PNG)

Mais uma vez, clique em "Concluído".

***
![14](https://user-images.githubusercontent.com/95051352/235366879-b95199b3-959b-418f-b865-d4918686a2b7.PNG)

Nesta fase, estamos nas configurações de disco, mas não precisamos fazer nenhuma alteração. Basta clicar no botão "Concluído" para continuar.

*** 
![15](https://user-images.githubusercontent.com/95051352/235366891-5b432588-3b65-46b2-b684-9d56d45ff026.PNG)

Aqui você é perguntado se está certo das suas configurações e deseja continuar, clique em "Continue".

*** 
![16](https://user-images.githubusercontent.com/95051352/235366935-56595305-deb5-46e6-b79b-b08a577d7658.PNG)

Agora, é necessário preencher os campos com suas informações pessoais, tais como nome, nome do servidor, nome de usuário (login) e senha.

***
![17](https://user-images.githubusercontent.com/95051352/235366955-60d4507b-6e52-42ee-9271-dc3116de6ad0.PNG)

Nesta etapa, será apresentada a opção de fazer o upgrade para o Ubuntu Pro, porém, por enquanto, continuaremos com a versão normal. Portanto, mantenha selecionada a opção "skip for now" e clique em "Continue".

*** 
![18](https://user-images.githubusercontent.com/95051352/235366977-16b77e27-36b5-4f76-83f1-82448db87975.PNG)

Nesta etapa, o instalador pergunta se você deseja instalar o serviço SSH, mas como vamos instalá-lo mais tarde, deixe esta opção desmarcada e clique em "Concluído".

***
![19](https://user-images.githubusercontent.com/95051352/235367010-e111b1e5-9a53-427b-9989-13dc059cf790.PNG)

Nesta etapa, o instalador exibe uma lista de pacotes populares do Ubuntu e pergunta se você deseja instalá-los. Como não temos planos de utilizar nenhum desses pacotes no momento, basta clicar em "Concluído" para prosseguir com a instalação.

*** 
![20](https://user-images.githubusercontent.com/95051352/235367042-fa4d9086-ade2-4a51-b8f3-1a77e02bd017.PNG)

Nesse momento a instalação está em andamento, aguarde...

***
![21](https://user-images.githubusercontent.com/95051352/235367315-957e0778-ae78-4b49-a768-5febbc43eb29.PNG)

Instalação concluída!
> Como eu estou conectado à internet, atualizações estão sendo feitas automaticamente, clique em "Cancel update and reboot" para cancelá-las e reiniciar o servidor.














