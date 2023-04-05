A ideia desse processo é utilizar o Smart MFE com o driver comunicador e o software de vendas via cabo de rede, sem a necessidade de utilizar um cabo USB conectado entre o computador e o MFE

Para realizar esse procedimento, é necessário que esteja com a versão 01.05.18 do driver comunicador (versão para comunicação direta). Caso não tenha essa versão, baixe a mesma [clicando Aqui!](https://github.com/ElginDeveloperCommunity/MFe/blob/master/Elgin/SMART%20MFe/Drivers/DriverMFE_Instalador-x86-01.05.18.exe)

Após a instalação da versão, por padrão ela vai configurada como SERIAL conforme print abaixo<br>
![image](https://user-images.githubusercontent.com/19579349/230099940-0e5c21e5-7dd0-44bb-bfdb-ac45ce58b44f.png)


Para mudar para comunicação via REDE, precisa acessar a pasta C:\Comunicador. Abrir o arquivo cco-ser e mudar os seguintes parametros: <br>
![image](https://user-images.githubusercontent.com/19579349/230100035-6d53aee5-ca4d-4465-97cb-052cc000eb7a.png)

Resumindo! Colocar o 1 (caso não tenha) na linha HABILITA_COM_REDE. Na linha NUM_SERIAL_MFE_REDE preencher com o número de série do equipamento (sem o digito verificador). Em CANAL_PREFERIDO = SERIAL deve-se comentar colocando um ";" e remover o ";" da linha CANAL_PREFERIDO = REDE.

Após essas mudanças, pode remover a USB do MFE (caso ele tenha bateria, ou pode deixar o mesmo conectado pois será usado apenas como alimentação) e reiniciar o serviço do "Comunicador". 

Após a mudança, o driver comunicador deve ficar VERDE e com o canal de comunicação via REDE conforme print<br>
![image](https://user-images.githubusercontent.com/19579349/230100769-3c34853b-afc1-48a6-a908-e7feaf63c039.png)

Atenção! Para esse procedimento funcionar, o MFE precisa estar conectado na mesma Sub-rede que o computador e sem bloqueios

`FAQ criada em 05/04/23 por R.S`
