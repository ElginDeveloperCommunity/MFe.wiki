1. Acessar o site da SEFAZ, e baixar o driver comunicador compativel com a versão (32 ou 64)[Clique Aqui](https://cfe.sefaz.ce.gov.br/mfe/informacoes/downloads#/) para acesso ao site<br>
![image](https://user-images.githubusercontent.com/19579349/230102605-38e5cc05-cd24-42ee-b547-3ed80780a39a.png)

2. No computador, conectar o Smart MFE via USB, e aguarde o mesmo estabilizar os leds

3. Consultar no programa (instalar se não tiver) "HardInfo" se o MFE subiu em "USB Devices" conforme print abaixo<br>
![image](https://user-images.githubusercontent.com/19579349/230102934-53ccae1c-87bf-4b21-a2b7-09f6db1f9217.png)

4. Abra o terminal, digite "su root" e aperte ENTER. Em seguida, digite a senha de root do usuário para ter "permissão de administrador"<br>
![image](https://user-images.githubusercontent.com/19579349/230103281-073a2829-b60d-423a-8327-7d484f6b3de9.png)

5. Acesse o diretorio onde se encontra o driver para instalação digitando "cd + nome do diretório". Caso não saiba o nome dos diretórios que tem na pasta, digite "ls" e aperte ENTER<br>
![image](https://user-images.githubusercontent.com/19579349/230103724-95ab1487-bae3-446a-8b75-5e383d7c737f.png)

6. Se a última linha for parecida com a da imagem acima, digite "./" mais o nome do arquivo que quer instalar, e aperte ENTER. No nosso caso é o "./instala-driver.sh". Então ficará como na imagem abaixo<br>
![image](https://user-images.githubusercontent.com/19579349/230103896-79a6bc39-e1c2-4897-91eb-552f5ead1f9b.png)

7. Após a instalação, será necessário reiniciar o SO para que a instalação seja aplicada com sucesso<br>
![image](https://user-images.githubusercontent.com/19579349/230104057-93677bcb-3716-47ec-b46c-14e2c1772268.png)

8. Após reiniciar o computador, o driver comunicador deve subir VERDE conforme print abaixo. Pois assim significa que está comunicando com o equipamento e a SEFAZ e pronto para uso<br>
![image](https://user-images.githubusercontent.com/19579349/230104407-916a259f-06e5-4e88-8e79-45eb0c1c30bd.png)


Informação! 
Não temos um software de ativação/configuração compativel para SO Linux. A configuração normalmente é realizada diretamente pelo software de vendas.

`FAQ criada em 05/04/23 por R.S`
