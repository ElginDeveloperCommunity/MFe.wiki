Amigos Desenvolvedores Elgin Developers Community, 

Nossa preocupação com o Desenvolvedor é contínua e por isso nos reunimos com os responsáveis e trouxemos a vocês um compilado de esclarecimentos sobre a descontinuidade do Integrador Sefaz Ceará para o MFe. 
Elgin Developers Community em ação!

Notamos que desde o comunicado da descontinuidade do Integrador, tem surgido muitas dúvidas sobre o assunto, então, com a colaboração do Leandro e do Nivamberto, montamos esse "mapa" para ajudar à se localizar e planejar os seus próximos passos:

**1 - O Integrador vai ser descontinuado quando?**  
	R: O Integrador, juntamente com o Validador Fiscal (VPE), já foram descontinuados em 11/05. O comunicado oficial foi emitido pela SEFAZ e pode ser acessado nesse link: https://www.sefaz.ce.gov.br/2022/05/11/comunicado-desativacao-integrador-e-validador-fiscal/.

**2 - Mas se já foi descontinuado, o que acontecerá em Novembro?**  
	R: Para dar tempo suficiente aos desenvolvedores adequarem seus PDVs, os webservices de acesso ao Integrador e Validador Fiscal (VPE) continuarão disponíveis até Novembro, quando serão definitivamente desativados.
	
**3 - E o que eu preciso mudar no meu ambiente (máquina)?**  
	R: É necessária a atualização do DriverMFe para as versões mínimas 01.05.17 (Windows) e 02.05.17 (Linux), que permitem a comunicação direta entre o aplicativo comercial e o Módulo Fiscal Eletrônico e que não requerem o uso do Integrador Fiscal.
	
**4 - O que eu mudo no meu PDV/Aplicativo Comercial?**  
	R: Até o momento, já estavam disponíveis duas opções para emissão do CF-e: Comunicação Direta (usando a biblioteca) e via Integrador Fiscal. Neste caso, para emissão do CF-e, o PDV/Aplicativo Comercial deve ser adequado para comunicação com o MFe utilizando a biblioteca padrão da SEFAZ, disponível em https://cfe.sefaz.ce.gov.br/mfe/informacoes/downloads#/
	
**5 - Mas sem o Validador Fiscal (VPE), os dados de pagamento vão onde?**  
	R: No XML da venda, como muitos já fazem. É importante garantir que a nova versão do driver MFe esteja instalada (01.05.17 para Windows e 02.05.17 para Linux) ao utilizar como meio de pagamento as modalidades de débito e crédito. Além disso, algumas informações precisam estar obrigatoriamente no XML: 
	
	<pgto>: Tag do grupo de pagamentos.
	<MP>: Tag do grupo de meio de pagamento.
	<cMP>03</cMP>: Tag do código do meio de pagamento.
	<vMP>6.00</vMP>: Tag do valor do meio de pagamento utilizado.
    <cAdmC>003</cAdmC>: Tag do código da credenciadora de cartão de débito ou crédito.
	</MP>: Fechamento da tag do grupo de meio de pagamento.
	<pgto>: Fechamento da tag do grupo de pagamentos.
		
	Se tiver dúvidas sobre esses campos, basta consultar a ER 2.29.04 neste link: https://servicos.sefaz.ce.gov.br/internet/download/projetomfe/Especificacao_SAT_v_ER_2_29_04.pdf.
	
**6 - Faço a emissão de NFC-e também. E no meu caso?**  
	No caso da Emissão da NFC-e, a solicitação anteriormente era apenas via Integrador, mas agora já pode ser feita de forma direta, semelhante aos outros estados que utilizam a NFC-e. Os webservices para cada evento estão disponíveis em http://nfce.sefaz.ce.gov.br/pages/informacoes/web_services.jsf.
	É importante ressaltar que, ao contrario do que ocorre em SP, no CE é a NFCe que pode ser utilizada como contingência para o MFe.

**7 - O que eu devo para de fazer? Que tipo de informação eu devo para de enviar?**  
	O PDV/Aplicativo Comercial deve se adequar à não utilizar o Integrador na emissão do CFe e NFCe CE. Os dados de pagamentos também não devem ser mais informados ao Validador Fiscal (VPE), sendo informados diretamente no conteúdo da venda.
	
**8 - Devo começar à enviar alguma informação nova? Se sim, para quem?**  
	Não. O objetivo da alteração foi simplificar o processo e não adicionar mais nenhum passo extra.

Se tiver qualquer dúvida, entre em contato com a nossa equipe de suporte aos desenvolvedores.
<br></br>

Abraço,  
Elgin Developers Community