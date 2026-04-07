# Agentes de IA com n8n para Atendimento Automatizado

Contexto:

Com o crescimento do uso de Inteligência Artificial em automações, ferramentas como o n8n permitem a criação de agentes capazes de simular atendimentos reais, organizar fluxos e integrar sistemas.
Este projeto foi desenvolvido com o objetivo de explorar a criação de agentes de atendimento automatizado utilizando IA dentro do n8n, simulando o cenário de uma campanha de uma clínica odontológica oferecendo aparelhos ortodonticos, onde a IA guia o lead até ele confirmar que quer fazer uma avaliação com o dentista, neste momento a IA encaminha o lead para atendimento humano onde é realizado o agendamento da consulta.

Objetivos:

* Aprender como funcionam agentes de IA dentro de um fluxo automatizado
* Criar um fluxo de atendimento no n8n
* Aprender Docker Desktop Local
* Portainer (Stacks, Containers)
* Aplicar conceitos de engenharia de prompt
* Integrar o atendimento com o banco de dados Supabase
* Documentar aprendizado, erros e melhorias
* Conectar WhatsApp com n8n atráves do Webhook usando Evolution API 

Curadoria de fontes
As seguintes fontes foram utilizadas como base para os estudos:
* https://docs.n8n.io/
* https://platform.openai.com/docs
* https://www.promptingguide.ai/
* https://supabase.com/docs
* https://doc.evolution-api.com/v2/api-reference/get-information
* https://www.youtube.com/watch?v=4GHRVjHXnUs&t=543s (Como escrever prompt para agente de IA no n8n WhatsApp)

Testes de Prompt:
Durante o desenvolvimento, foram realizados diversos testes com prompts para melhorar a qualidade das respostas da IA.
Na primeira tentativa(Problema)
Prompt:
Atenda um cliente interessado em consulta odontológica
Problema encontrado:
- Respostas genéricas
- Falta de direcionamento
- Não identificava intenção claramente

Outro teste de prompt (Melhoria)
Prompt:
Você é um atendente de clínica odontológica. Seu objetivo é recepcionar o paciente e identificar se ele deseja agendar uma consulta.
Melhoria:
- Mais contexto
- Respostas mais organizadas

Problema ainda existente:
Não encaminhava corretamente para humano
Na versão Final (Ajustada)
Prompt:
Você é um atendente virtual de uma clínica odontológica especializada em aparelhos ortodônticos.
Seu objetivo é:
- Recepcionar o paciente de forma cordial
- Identificar interesse em agendamento
- Caso haja interesse, encaminhar para atendimento humano
- Caso contrário, continuar tirando dúvidas
Se o paciente demonstrar interesse claro, acione a ferramenta "Atendimento_Humano".

Resultado:
* Atendimento mais natural
* Melhor identificação de intenção
* Fluxo funcionando corretamente

Problemas enfrentados com Postgres Chat Memory :
Mensagem:
Problem in node ‘AI Agent‘
Duplicate key 'fieldValues1_Field_Value' found with different description or type

Solução:
* No Postgres Chat Memory ao invés de:
{{ $('Global').item.json.telefone }} 
coloquei:
{{ $('Global').first().json.telefone }}
* Para garantir que estava pegando o telefone correto do lead


Estrutura do Fluxo (Resumo)
O fluxo criado no n8n segue a seguinte lógica:
* Recebe mensagem do usuário
* Envia para o agente de IA
* IA analisa intenção
* Se interessado → encaminha para humano
* Se não → continua atendimento automático tirando dúvidas sobre a campanha


# Miniguia Resumo

Agentes de IA podem ser utilizados para automatizar atendimentos, interpretar mensagens como texto, áudio e imagens e executar ações dentro de fluxos automatizados até mesmo realizar agendamento no Google Calendar( não foi utilizado neste projeto).
O n8n permite integrar IA com APIs, bancos de dados e ferramentas externas, criando soluções completas de automação.
A qualidade do agente depende diretamente da engenharia de prompts utilizada.


## Glossário
Agente de IA: Sistema que executa tarefas específicas com base em instruções (Chat Model usada OpenAI)
Prompt: Instrução enviada para a IA saber sua função, e direcionar o lead
Workflow: Fluxo automatizado de ações (nodes especificos para que cada ação possa acontecer)
n8n: Ferramenta de automação low-code
Webhook: Entrada de dados externa no fluxo (Evolution API conexão com WhatsApp)
Supabase: Banco de dados utilizado para armazenar informações sobre o lead como nome, telefone

## Qualificação de lead
Identifique se o cliente deseja agendar uma consulta. Se sim, sinalize interesse.


## Conclusão
Este projeto demonstrou como a combinação de IA + automação pode ser aplicada em cenários reais de atendimento.
Além disso, reforçou a importância da engenharia de prompts e da análise de erros durante o desenvolvimento para que menos erros aparecem durante a execussão dos fluxos e direcionamento do que a IA têm que fazer.
