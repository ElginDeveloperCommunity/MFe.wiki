A SEFAZ-CE autorizou os proprios fabricantes a desenvolverem sua propria dll para comunicação com os MFEs. Com isso, a elgin desenvolveu um novo driver para comunicação sem o driver da SEFAZ. Siga os passos abaixo para instalação do MFE com esse novo driver.

## INSTALAÇÃO

1 - Baixe e instale o driver "[mfeelgin-1.0.0-win32.exe](https://github.com/ElginDeveloperCommunity/MFe/tree/master/Elgin/SMART%20MFe/Drivers/Drivers%20novos)" como administrador

![image](https://github.com/user-attachments/assets/d9178eeb-53bb-4313-938c-e55a962779f5)

2 - Após finalizar a instalação, localize na pasta **C:\Program Files (x86)\mfeelgin 1.0.0** (ou **C:\Program Files\mfeelgin 1.0.0**), pasta **"lib"** o arquivo **mfe.dll**.

![image](https://github.com/user-attachments/assets/dc296a30-487d-4d33-8b34-bd7698d61038)

![image](https://github.com/user-attachments/assets/ed9d1b29-ac74-4865-b9d0-9236a3401b85)

3 - Copie essa dll, e substitua na pasta do [elgin tools](https://github.com/ElginDeveloperCommunity/MFe/blob/master/Elgin/SMART%20MFe/Ativador/AtivadorSmartMFEElgin_v1.1.12.exe) para fazer um teste de comunicação (_**e no seu sistema também**_)

![image](https://github.com/user-attachments/assets/c7654fff-334f-4c73-b98a-e980475f6154)

4 - Abra o elgin tools.exe, selecione **"MFE"** e clique em **"Próximo"**.

![image](https://github.com/user-attachments/assets/e288b91e-c704-46d5-bf2b-550d9d5b26ea)

5 - Digite o código de ativação e faça um teste de comunicação clicando em "ENTRAR"

![image](https://github.com/user-attachments/assets/ee94d308-b2ff-408e-9f10-d699450ce58f)

6 - Caso retorne as informações do MFE, seu equipamento está pronto para uso com o novo driver. Lembre-se de trocar a dll também na pasta do seu sistema de vendas. 

## POSSÍVEIS ERROS

0 - Verifique no visor do seu equipamento se o mesmo se encontra com a versão inferior a **04.00.05**. Versões inferiores a essa, **não funcionará** com o novo driver devido as configurações embutidas no equipamento para que funcionasse apenas com o driver da SEFAZ. Nesse caso, será necessário **atualizar o equipamento** para a versão mais atual disponivel para o seu modelo...

1 - Caso seu MFE continue não comunicando com o Elgin tools, confirme se no gerenciador de dispositivos verifique se o MFE aparece como **Smart MFE** lá nas opções de **"DISPOSITIVOS DE BARRAMENTO SERIAL UNIVERSAL"**. Caso não esteja como informado acima, Clica com o botão direito do mouse, seleciona "atualizar drivers". Em seguida, selecione "Procurar Software de driver no computador" e depois "Permitir que eu escolha em uma lista de drivers disponiveis em meu computador". Se não aparecer na primeira lista, desmarque a caixinha "Mostrar Hardware compativel" e procure por "Smart MFE" nas novas opções que apareceram. Após isso, basta clicar em AVANÇAR e finalizar a instalação. Se necessário, reinicie o computador.

2 - Caso o erro persista mesmo após o procedimento 1, faça um teste de instalação em um outro computador e verifique se o comportamento é o mesmo.

3 - Caso ainda persista, reinicie o equipamento, e verifique se no visor aparece a mensagem de VIOLADO em algum momento, ou se o led Power fica piscando após a reinicialização. Caso sim, seu equipamento pode estar violado. Nesse caso, acione a equipe de suporte.

![image](https://github.com/user-attachments/assets/9709f228-986a-4e94-ba88-f7624c68e20d)


`Faq criada em 17/09/24 por R.S`