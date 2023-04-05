### DOWNLOAD
Para instalação será necessário baixar e instalar (na sequencia) os drivers abaixo:  
<br> 
1 - [Driver USB](https://github.com/ElginDeveloperCommunity/MFe/blob/master/Elgin/SMART%20MFe/Drivers/1.Elgin_MFE_Smart_v1.4.zip) do equipamento   
2 - [Driver MFE da SEFAZ-CE](https://github.com/ElginDeveloperCommunity/MFe/blob/master/Elgin/SMART%20MFe/Drivers/DriverMFE_Instalador-x86-01.05.18.exe)<br>
3 - [Ativador Elgin Tools](https://github.com/ElginDeveloperCommunity/MFe/blob/master/Elgin/SMART%20MFe/Ativador/AtivadorSmartMFEElgin_v1.1.12.exe)<br>

### **Instalação Driver USB**<br>
1. Após baixar o driver USB, extraia e abra o executavel "1.Elgin_MFE_Smart_v1.4" executando como administrador<br>
![image](https://user-images.githubusercontent.com/19579349/230087990-c7ea6336-4b08-4e18-a0f1-d4dd349302e1.png)
<br>
2. Após finalizar a instalação, o MFE precisa aparecer como "ELGIN SAT" no gerenciador de dispositivos<br>
![image](https://user-images.githubusercontent.com/19579349/230089576-7f65c4b7-c437-4bf4-ac6b-50b10678811f.png)

3. Caso ele apareca como "Dispositivo Serial USB", faça os passos abaixo<br>
Abra o gerenciador de dispositivos, clique com o botão direito do mouse no dispositivos, e selecione "Atualizar Driver"<br>
![image](https://user-images.githubusercontent.com/19579349/230090072-6215c824-ee66-4065-b3f4-3cdab8a20dc3.png)

4. Clique em "Procurar drivers no meu computador"<br>
![image](https://user-images.githubusercontent.com/19579349/230090845-a5142000-fca8-4e8e-a2ac-d3889e0278aa.png)

5. Clique no campo destacado em vermelho abaixo<br>
![image](https://user-images.githubusercontent.com/19579349/230090909-f590f968-8001-456f-8dba-5d5f7f7027a8.png)

6. Desmarque a caixinha destacada na imagem, selecione a opção "ELGIN SAT", e em seguida clique duas vezes em "Elgin SAT" no campo da direita<br>
![image](https://user-images.githubusercontent.com/19579349/230091018-dc957d83-2c44-444c-9cf8-c47d9a6b74ce.png)

7. Selecione a opção "Sim" para confirmar a instalação do driver<br>
![image](https://user-images.githubusercontent.com/19579349/230091087-42ebd4d8-8bc8-4fe4-baad-dd06fa2d734d.png)

8. Após a instalação, clique em "Fechar"<br>
![image](https://user-images.githubusercontent.com/19579349/230091212-352b56ec-740f-4c11-845e-0497b2e5cdc5.png)

9. Perceba que agora aparece como "Elgin SAT" e o número da porta COM em dispositivos e impressoras<br>
![image](https://user-images.githubusercontent.com/19579349/230091462-fe207a2c-e41d-403b-9212-0de63aec45ac.png)

### **Instalação Driver MFE Sefaz-CE**<br>
1. Execute o software "DriverMFE_Instalador-x86-01.05.18.exe" como administrador e faça a instalação<br>
![image](https://user-images.githubusercontent.com/19579349/230092798-28805385-22a5-4246-aa44-d8958785ec03.png)

2. Assim que terminar, ele deve aparecer ao lado do relógio do computador como "MFE Disponível"<br>
![image](https://user-images.githubusercontent.com/19579349/230093015-49687fd5-7348-4c99-b478-dc3450b417a7.png)

3. Caso aguarde uns 20 segundos e ele continua vermelho (sem comunicação), acesse o Disco C: do computador, e dê permissão na pasta "Comunicador"<br>
![image](https://user-images.githubusercontent.com/19579349/230093929-639930d9-09a8-4438-b6dc-3994a87a5c9f.png)

4. Em seguida, acesse o diretório "C:\Program Files(x86)" e procure pela pasta "SEFAZ-CE" e dê permissão a ela também<br>
![image](https://user-images.githubusercontent.com/19579349/230094471-531d1437-47d2-42f1-a69d-98db9d5d3a42.png)

5. Pronto! Agora é só reiniciar o MFE e o serviço do "Comunicador", que irá comunicar<br>

### **Instalação Elgin Tools**<br>
1. Após baixar o ativador elgin tools, execute-o como administrador e faça a instalação<br>
![image](https://user-images.githubusercontent.com/19579349/230095359-1ad3155b-f097-45ac-9370-8d7765f83f23.png)

2. Após instalar, abra o ativador, e selecione MFE. Caso o equipamento ainda NÃO tenha sido ativado, marque a caixa de NÃO. Se já foi ativado anteriormente, selecione SIM e em seguida clique em "Proximo"<br>
![image](https://user-images.githubusercontent.com/19579349/230096176-92e94c49-587d-48dd-9120-fe66bb69294c.png)

3. Se comunicar, a instalação foi um sucesso! Caso apresente algum erro, reveja os passos anteriores e refaça o processo<br>


_`Wiki criada em 05/04/23 por R.S`_
