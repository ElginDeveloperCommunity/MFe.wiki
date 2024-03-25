## INSTALAÇÃO DO MFE

[Clique Aqui](https://github.com/ElginDeveloperCommunity/MFe/wiki/Instala%C3%A7%C3%A3o-do-Smart-MFE-Windows) e siga o passo a passo de instalação no Windows

[Clique Aqui](https://github.com/ElginDeveloperCommunity/MFe/wiki/Instalar-Smart-MFE-em-Linux) e siga o passo a passo de instalação no Linux

.

## ATIVAÇÃO E VINCULAÇÃO DE ASSINATURA
O primeiro passo é identificar se o equipamento realmente ja foi ou não ativado para uso. Caso ele esteja com a mensagem de MFE NÃO ATIVADA no display, ai precisa fazer o processo completo

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/2a4c8e07-72d5-4f37-a957-8531789d08c0)

Se aparecer a mensagem acima, precisa vincular o numero de série dele na SEFAZ. Quando o equipamento é de produção, quem faz a vinculação é o cliente ou a contabilidade, mas quando o equipamento é de homologação, é a fabricante que faz a vinculação na SEFAZ. Nesses casos, basta acionar um dos contatos abaixo no Whatsapp, informar o modelo e o numero de série e solicitar a vinculação do MFE.

Contatos: Felipe: (11) 99956-0200, Juliana: (11) 95580-0001), Richard: (11) 98762-2112) e Thais: (11) 99956-0200

.

**ATIVAÇÃO**

1 - Após o MFE estar vinculado na sefaz, abra o elgin tools, selecione MFE e marque como NÃO ATIVADO. Em seguida, selecione a opção PROXIMO

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/c3173283-66c3-43ca-91a3-5328080cb10c)

Se apresentar algum erro na comunicação, [Clique Aqui](https://github.com/ElginDeveloperCommunity/MFe/wiki/Erro-de-comunica%C3%A7%C3%A3o-com-o-MFE-no-Windows) e analise os passos dessa FAQ

2 - Após comunicar, o MFE irá subir algumas informações na tela, como status, se esta ou não conectado a rede, e se tem atualizações pendentes. A informação principal é o de rede, onde mostra se tem ou não um cabo de rede conectado a ele (não necessariamente indica que ele esta conectando com a SEFAZ, pois isso depende das portas de redes 80 e 443 TCP e 123 UDP estarem liberadas no firewall e no roteador

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/ccdf4355-e3d0-4143-9a75-4cefe58f2215)

3 - Caso a rede esteja liberada para comunicação, selecione a opção ATIVAÇÃO no menu INFERIOR, e em seguida preencha os dados para ativação. 

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/315474dc-9d7e-4505-bc37-76057182da53)

4 - Os dados para ativação e vinculação da assinatura de MFE de homologação estão abaixo

`CNPJ Contribuinte: 14200166000166`

`IE: 1234567890`

`IM: 9004029`

`CNPJ Software House : 10615281000140`

`Assinatura: CODIGO DE VINCULACAO AC DO MFE-CFE`

`Código de ativação: 123456789`


5 - Após clicar em ATIVAÇÃO, preencha os dados acima e clique em ATIVAR. Por padrão, usamos o código 123456789 para ativar o MFE

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/54516b7b-3e6d-401e-92dc-65ddc62bb228)

6 - Caso esteja tudo OK, seu equipamento retornará a mensagem de ATIVADO CORRETAMENTE. Nesse caso é só partir para a vinculação da assinatura. Caso a ativação apresente algum erro, acione um dos contatos passados anteriormente! 

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/0f77f77b-3827-4183-a7bb-55ab1e1f4f9a)

.


**VINCULAÇÃO DA ASSINATURA**

1 - Após ativar o seu equipamento, selecione no menu inferior a opção VINCULAÇÃO

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/a10f7748-47a9-4793-b9a8-3431d58f46b3)

2 - Preencha os dados de acordo com o que foi passado anteriormente e selecione SALVAR

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/8f783b1f-6f6b-4317-9da8-dd114ddcd472)

3 - Caso esteja tudo OK, seu equipamento retornará a mensagem de VINCULADO COM SUCESSO. Nesse caso é só partir para o passo de testes no equipamento. Caso a vinculação apresente algum erro, acione um dos contatos passados anteriormente! 
.

## TESTES NO MFE COM O ELGIN TOOLS

1 - Como acabou de ativar o seu MFE, feche o elgin tools e abra-o novamente para agora acessa-lo como ativado

2 - Para isso, selecione MFE, marque SIM sobre o questionamento de ativação e clique em PROXIMO

![image](https://github.com/ElginDeveloperCommunity/MFe/assets/19579349/a9425edd-33ed-4540-a478-323fa3e69875)

3 - Digite o código de ativação escolhido para o MFE e clique em ENTRAR. Caso não lembre o código, faça o reset acompanhando o passo a passo de [Trocar código de ativação](https://github.com/ElginDeveloperCommunity/MFe/wiki/Smart-MFE-%E2%80%90-Trocar-c%C3%B3digo-de-ativa%C3%A7%C3%A3o)

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/784c5aa9-8b78-4e08-a942-7e24b2d3d06b)

4 - Ok, agora vamos emitir uma VENDA TESTES com o MFE, utilizando um XML DE TESTES

5 - No elgin tools, selecione a opção Enviar Dados venda, e clique nos 3 pontinhos para importar o arquivo XML

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/d57d804a-fc4f-405e-adc7-ac4682836eab)

6 - Selecione o arquivo na pasta onde salvou, e clique em ENVIAR 

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/9e98453d-682a-4d50-bec4-079f4b7a5a07)

7 - Aqui ele emitiu com sucesso, apenas com um alerta sobre o layout de XML que não é o mais atual, porém não interfere na venda. isso significa que seu equipamento esta pronto para realizar vendas TESTES pelo PDV, basta fazer a integração usando a documentação do proximo topico.

![image](https://github.com/ElginDeveloperCommunity/SAT/assets/19579349/f1f44e5a-c3ce-4153-be6b-136c9f7d276b)

8 - Caso apresente algum erro, você pode extrair o log do MFE e analisar seguindo o passo a passo da FAQ [Extraindo log do SAT](https://github.com/ElginDeveloperCommunity/MFe/wiki/Extraindo-log-do-MFE)

## DOCUMENTAÇÃO
Abaixo temos a documentação do SAT (que também serve para MFE) para que possa usar as funções na integração com o seu PDV

* Documentação da dll: https://elgindevelopercommunity.github.io/group__g2.html#gad4a90343e6150d00b8f80a35e105ff4c
* Exemplos: https://github.com/ElginDeveloperCommunity/SAT/tree/master/Elgin/SMART%20SAT/Exemplo/C%23
* Pagina geral de MFE no github: https://github.com/ElginDeveloperCommunity/MFe/tree/master



`FAQ criada em 03/24 por R.S`
