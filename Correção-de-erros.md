# Correções de erros:

### Caso no momento da execução do programa apareça o erro: Fatal error detected: Failed to execute script main
![Erro](https://github.com/BrinoOficial/BrinoPy/blob/master/Imagens/ScriptMainError.png)

#### Esse tipo de erro ocorre quando o windows não é capaz de executar os arquivos do programa por falta de privilégios. Para solucionar este erro clique com o botão direito em cima do programa e execute como administrador


### Seleção incorreta de porta ou Arduino desconectado ("avrdude: ser_open(): cant open device ".COM9": O sistema não pode encontrar o arquivo especificado")
![Erro](https://raw.githubusercontent.com/BrinoOficial/BrinoPy/master/Imagens/PlacaErrada.jpeg)

#### Assim como o nome desse tópico sugere, isso pode acontecer pelo fato do Arduino estar desconectado ou, em alguns casos, a porta correta não estar selecionada corretamente. Para selecionar a porta vá na aba superior do programa e entre em ferramentas > Porta e selecione a posta disponível. Caso apareça mensagem "Não há portas disponíveis" tente os passos a seguir:

#### 1. Tente conectar o Arduino em outras portas USB de seu computador e tente novamente;

#### 2. Se o problema ainda persistir, tente reiniciar o computador;

#### 3. Se o problema ainda persistir, tente trocar o cabo USB usado;

#### 4. Se o problema ainda persistir, teste o Arduino em outro computador.

### Seleção incorreta de placa
![Erro](https://raw.githubusercontent.com/BrinoOficial/BrinoPy/master/Imagens/PortaErrada.jpeg)

#### Assim como o nome desse tópico sugere, isso acontece pela placa conectada não ser a escolhida no programa. Para solucionar esse problema vá na aba superior do programa e entre em ferramentas > Placa e selecione o modelo usado em seu projeto.

# Caso apareça algum dos seguintes erros na instalação do programa execute os seguintes passos:

### bash: ./install.sh: Permissão negada” digite no terminal “sudo chmod +x ./install.sh
![Erro](https://raw.githubusercontent.com/BrinoOficial/BrinoPy/master/Imagens/Erro.png)

### Caso durante a instalação apareça o erro:
     <code>bash: ./install.sh: Permissão negada” digite no terminal “sudo chmod +x ./install.sh
Siga os passos:
#### 1. Execute o comando na pasta "Brino":
     sudo chmod +x ./install.sh

#### 2. Execute o comando:
     ./install.sh
#### 3. Diverta-se!

### "Windows protegeu o computador" solicite para executar o programa mesmo assim
![Erro](https://raw.githubusercontent.com/BrinoOficial/BrinoPy/master/Imagens/Erro2.png)

### Caso durante a instalação apareça o erro:
     <code>O Windows protegeu o computador - O Windows Defender SmartScreen impediu a inicialização de um aplicativo não reconhecido. Se você executar esse aplicativo o computador poderá ficar vulnerável.
Siga os passos:
#### 1. Clique em "mais informações"

#### 2. Clique em "executar mesmo assim"

#### 3. Prossiga com os passos de instalação normal.


# Contato

Caso precise de ajuda pode entrar em contato com a gente!
Nossas opções de contato estão disponíveis em: [Contato](https://brino.cc/contato)

[Voltar para a página inicial](https://github.com/BrinoOficial/BrinoPy)