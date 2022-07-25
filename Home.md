# ITips - Tijolinhos dourados - Um papo sobre logs

![Magico de OZ, estrada de tijolos dourados](http://3.bp.blogspot.com/-6Xm7MYrHRxc/UeBDj1WqR9I/AAAAAAAAD4s/sQJDL3hGXBg/s1600/Untitled-1.png)

## Observabilidade

### O que é
Observabilidade é a capacidade de ver sobre diversos contextos, todo o funcionamento de uma aplicação, sendo ela um monólito ou serviços distribuídos.
A ideia por trás da observabilidade não é saber se o problema está ocorrendo, mas por que está acontecendo e como alguém pode resolvê-lo.
 

### Os 3 Pilares
 1. Logs   
 2. Métricas   
 3. Rastreamento de dados (tracing)

## Monitoramento

### O Que é
Monitoramento de forma simplista, é a coleta de dados de funcionamento de cada aplicação. Para que com essas métricas possam ser tomadas decisões.

***Não tem como ter resultados qualitativos, sem saber os dados quantitativos.***

Na **observabilidade** você consegue obter informações que ajudam no **monitoramento**. **Monitoramento** é o que você faz depois que um sistema é observável. Sem algum nível de **observabilidade**, o **monitoramento** se torna impossível. Um sistema observável permite que você navegue dos efeitos à causa em um sistema de produção.

## Melhores praticas com Serilog

### Log Level

|Id| Level | Descrição |
|--|--|--|
| 6 | None | Não são usados para gravar mensagens de log. Especifica que uma categoria de log não deve gravar nenhuma mensagem. |
| 5 | Critical | Logs que descrevem uma falha irrecuperável do aplicativo ou do sistema ou uma falha catastrófica que exige atenção imediata. |
| 4 | Error | Logs que realçam quando o fluxo de execução atual é interrompido devido a uma falha. Eles devem indicar uma falha na atividade atual, não uma falha em todo o aplicativo. |
| 3 | Warning | Logs que realçam um evento anormal ou inesperado no fluxo do aplicativo, mas não fazem com que a execução do aplicativo pare. |
| 2 | Information | Logs que rastreiam o fluxo geral do aplicativo. Esses logs devem ter valor de longo prazo. |
| 1 | Debug | Logs que são usados para investigação interativa durante o desenvolvimento. Esses logs devem conter principalmente informações úteis para depuração e não têm valor de longo prazo. |
| 0 | Trace | Logs que contêm as mensagens mais detalhadas. Essas mensagens podem conter dados confidenciais do aplicativo. Essas mensagens são desabilitadas por padrão e nunca devem ser habilitadas em um ambiente de produção. |

Ao configurar o log level mínimo em sua aplicação, ele sempre vai gravar os logs que estão acima dele. 
**Por exemplo:** 
Ao configurar como "Information", o sistema deve gravar os logs de Information, Warning, Error e Critical.
Caso defina como "Error", o sistema só vai logar os do tipo Error e Critical.

### Usar corretamente o Log Level
:x:

    Log.Information("Cadastro realizado com sucesso as 17:32, pelo endereço 'api/client'");
:heavy_check_mark:

    Log.Information("Cadastro realizado com sucesso");

Cada nível de log tem sua proposta, se sua intenção é ter um **trace** melhor da sua aplicação, ou ter insumos de **debug**, pode utilizar um desses tipos, pra logar mais informações. Mas não deve ser utilizado o tipo Information pra essa finalidade.

### ForContext
Umas das extenções do Serilog, que nos ajuda a adicionar campos extras aos nossos Logs.

    Log.ForContext("CorrelationId", correlationId)
       .Information("Requisição Recebida");


### SerilogTimings
Outro package que nos ajuda a melhorar bastante nossas métricas e observabilidade, é saber o tempo de cada uma de nossas requisições, para assim, conseguirmos identificar os gargalos de nossas aplicações:

    using (Operation.Time("Tempo de requisição de uma api: {url}", url))
    {
    	var response = await path.GetAsync();
    
    	if(response.StatusCode == 200)
    	{
    	   return Ok("Deu certo");
    	}
    } 
Podendo ser utilizado, nas chamadas de APIs internas e externas, querys de banco de dados, e em muitas requisições que o tempo de resposta seja uma métrica útil.

### Template Message
Não é aconselhável utilizar string interpolation em Logs, por razões de performance:

:x:

    Log.Information($"Usuário: {request.usuario} cadastrado com sucesso");

:heavy_check_mark:
 
    Log.Information("Usuário: {usuario} cadastrado com sucesso", request.usuario);

 ### Mais algumas dicas

 1. Utilize Log assíncrono 
 2. Não log informações sensíveis, dados pessoais de clientes. 
 3. Utilize as extensões Enrich, para as coisas que considera ser importante.
 4. Escreva logs para seus colegas
 5. Sempre identifique o arquivo
    

## Referências

- https://medium.com/@leonardo.guilen/asp-net-core-3-1-criando-log-estruturado-com-seq-serilog-e-docker-7eee4d74efd1
- https://www.meziantou.net/monitoring-a-dotnet-application-using-opentelemetry.htm
- https://henriquemauri.net/jaeger-e-opentelemetry-no-net-6-0/
- https://www.interop.com.br/blog/observabilidade/
- https://docs.microsoft.com/pt-br/dotnet/api/microsoft.extensions.logging.loglevel?view=dotnet-plat-ext-6.0
- https://dev.to/tnfigueiredo/logs-why-good-practices-and-recommendations-ojd