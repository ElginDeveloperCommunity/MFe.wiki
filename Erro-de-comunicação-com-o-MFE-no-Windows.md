Caso seu MFE não responda a comunicação com o elgin tools, e apresente o erro de comunicação ou timeout como nos prints abaixo, será necessario verificar se a instalação esta correta!

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/3bb5cb0f-14d8-4383-91c4-79d5e9632def)

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/8066aec0-e512-42d8-9727-ff60f0fce089)

Esse erro pode acontecer pelo fato de seu equipamento estar com driver do SAT (aparece em DISPOSITIVOS DE BARRAMENTO SERIAL UNIVERSAL) ou porque está com o driver genérico do Windows (acaba gerando oscilação na comunicação)

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/4a765a36-8745-4466-bb38-3be0f7a2dfad)

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/6a733c64-465a-4e36-b04e-758e87646a02)

Para correção será necessário fazer os passos abaixo:

1 - Caso ele apareça como "Dispositivo Serial USB", faça os passos abaixo<br>
Abra o gerenciador de dispositivos, clique com o botão direito do mouse no dispositivos, e selecione "Atualizar Driver"<br>
![image](https://user-images.githubusercontent.com/19579349/230090072-6215c824-ee66-4065-b3f4-3cdab8a20dc3.png)

2 - Clique em "Procurar drivers no meu computador"<br>
![image](https://user-images.githubusercontent.com/19579349/230090845-a5142000-fca8-4e8e-a2ac-d3889e0278aa.png)

3 - Clique no campo destacado em vermelho abaixo<br>
![image](https://user-images.githubusercontent.com/19579349/230090909-f590f968-8001-456f-8dba-5d5f7f7027a8.png)

4 - Desmarque a caixinha destacada na imagem, selecione a opção "ELGIN SAT", e em seguida clique duas vezes em "Elgin SAT" no campo da direita<br>
![image](https://user-images.githubusercontent.com/19579349/230091018-dc957d83-2c44-444c-9cf8-c47d9a6b74ce.png)

5 - ATENÇÃO!!! Caso não apareça a opção de ELGIN SAT, será necessário realizar a instalação do driver. Para isso, [Clique Aqui!](https://github.com/ElginDeveloperCommunity/MFe/wiki/Instala%C3%A7%C3%A3o-do-Smart-MFE-Windows)

6 - Selecione a opção "Sim" para confirmar a instalação do driver<br>
![image](https://user-images.githubusercontent.com/19579349/230091087-42ebd4d8-8bc8-4fe4-baad-dd06fa2d734d.png)

7 - Após a instalação, clique em "Fechar"<br>
![image](https://user-images.githubusercontent.com/19579349/230091212-352b56ec-740f-4c11-845e-0497b2e5cdc5.png)

8 - Perceba que agora aparece como "Elgin SAT" e o número da porta COM em dispositivos e impressoras<br>
![image](https://user-images.githubusercontent.com/19579349/230091462-fe207a2c-e41d-403b-9212-0de63aec45ac.png)


9 - Se acontecer de realizar o processo acima, e o driver ficar com um alerta, significa que seu computador esta barrando o driver do MFE. Nesse caso você precisa desabilitar a imposição de assinatura de drivers do Windows. No Google existem vários "passo-a-passo" ensinando como realizar a configuração, entrando no modo de segurança do Windows (não dá para fazer por acesso remoto)

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/3cb5273e-e8b9-4546-8eae-c5e789d77dae)

Após realizar a configuração, refaça a instalação do MFE a partir do passo 1.

10 - Caso ele esteja subindo com o driver do SAT, será necessário realizar a instalação completa do MFE. Para isso, [Clique Aqui!](https://github.com/ElginDeveloperCommunity/MFe/wiki/Instala%C3%A7%C3%A3o-do-Smart-MFE-Windows)

11 - Caso ainda assim fique apresentando erro de comunicação, desconecte a USB do MFE, abra a tampa traseira (se o modelo tiver bateria) e desconecte a bateria do equipamento, forçando ele a desligar. Nesse mesmo tempo, reinicie o computador! Agora conecte novamente a bateria e o cabo USB no computador, verifique se o driver esta correto no gerenciador de dispositivos e o driver da SEFAZ "verdinho" proximo ao relogio do computador. Caso esteja tudo OK, faça um novo teste de comunicação com o ELGIN TOOLS

`FAQ criada por R.S em 21/07/2023`