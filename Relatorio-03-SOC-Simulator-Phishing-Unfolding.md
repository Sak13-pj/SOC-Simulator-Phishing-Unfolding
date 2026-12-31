# Relatório Técnico — SOC Simulator: Phishing Unfolding

**Organização:** Nexguard Security  
**Área:** Blue Team | Security Operations Center (SOC) | Investigação de Incidentes  
**Plataforma:** TryHackMe  
**Laboratório:** SOC Simulator — Phishing Unfolding  
**Data de conclusão/publicação informada:** 22/12/2026  
**Status:** Concluído

---

## 1. Visão geral

O cenário **Phishing Unfolding**, realizado no ambiente SOC Simulator do TryHackMe, apresenta uma simulação de investigação defensiva relacionada a uma atividade de phishing.

A proposta do cenário é aproximar o participante de tarefas associadas a um Centro de Operações de Segurança (*Security Operations Center — SOC*), incluindo acompanhamento de alertas, consulta a registros, análise de indicadores e documentação de um caso.

O ambiente é simulado. Os eventos e recursos apresentados servem para fins de treinamento e não devem ser interpretados como evidência de um incidente real.

## 2. Objetivo

Desenvolver familiaridade com o fluxo de investigação de um alerta de segurança em um cenário de phishing, compreendendo como informações de diferentes fontes podem apoiar a análise de atividade suspeita.

O cenário está relacionado a objetivos como:

- acompanhar alertas de segurança;
- investigar eventos e registros;
- examinar indicadores potencialmente maliciosos;
- compreender a relevância de eventos de PowerShell e consultas DNS;
- reconhecer o papel da documentação durante uma investigação.

## 3. Contexto do cenário

Phishing é uma técnica de engenharia social na qual um agente malicioso tenta induzir uma pessoa a executar uma ação, como abrir um link, fornecer credenciais ou baixar um arquivo.

Em um ambiente corporativo, uma tentativa de phishing pode ser acompanhada por outros eventos que merecem investigação. Por isso, uma análise defensiva não deve se limitar à mensagem inicial: é importante avaliar os registros disponíveis e verificar se existem sinais adicionais de atividade suspeita.

No cenário de treinamento **Phishing Unfolding**, a investigação está associada a eventos e indicadores que podem incluir:

- alertas gerados pelo ambiente;
- registros de execução de PowerShell;
- conexões de rede suspeitas, incluindo referências a reverse shell;
- requisições DNS que precisam ser examinadas;
- indicadores que podem ser consultados em fontes de inteligência de ameaças.

Esses elementos fazem parte do contexto do exercício. Este relatório não afirma que todos tenham sido identificados pelo participante em uma investigação real.

## 4. Componentes de uma investigação SOC

### 4.1 Triagem de alertas

A triagem é a avaliação inicial de um alerta para compreender sua natureza, prioridade e contexto. O analista procura determinar se há informações suficientes para iniciar ou aprofundar uma investigação.

### 4.2 Análise de logs

Logs registram eventos produzidos por sistemas, aplicações e dispositivos. A análise desses registros ajuda a reconstruir atividades e relacionar eventos que, isoladamente, poderiam parecer pouco relevantes.

A interpretação deve considerar contexto, origem, horário, usuário, sistema e comportamento observado, conforme os dados disponíveis.

### 4.3 Análise de PowerShell

PowerShell é uma ferramenta legítima de administração e automação do Windows. Em uma investigação de segurança, registros de sua execução podem ser relevantes quando apresentam comandos, parâmetros ou comportamentos inesperados.

A presença de PowerShell, por si só, não comprova atividade maliciosa. É necessário avaliar o contexto e as evidências disponíveis.

### 4.4 Investigação de DNS

O DNS traduz nomes de domínio em informações utilizadas para comunicação em rede. Consultas incomuns ou associadas a domínios suspeitos podem fornecer pistas durante uma investigação.

Uma consulta isolada não comprova comprometimento. A análise deve considerar reputação, contexto e correlação com outros eventos.

### 4.5 Reverse shell

Uma reverse shell é uma forma de conexão na qual um sistema inicia uma comunicação de retorno que pode permitir a um agente remoto interagir com um ambiente comprometido.

Em um contexto SOC, uma conexão desse tipo pode ser um indicador relevante, mas sua classificação exige análise dos registros e do contexto técnico.

### 4.6 Threat Intelligence

A inteligência de ameaças pode ajudar a contextualizar indicadores, como domínios, endereços IP, URLs ou hashes. O resultado de uma consulta deve ser interpretado com cautela, considerando a fonte, a atualidade e a confiabilidade da informação.

### 4.7 Documentação do caso

Registrar observações, evidências, hipóteses e decisões é parte importante do trabalho de investigação. Uma documentação clara facilita revisões, comunicação entre analistas e continuidade do tratamento do alerta.

## 5. Fluxo geral de investigação

Um fluxo defensivo de referência para um alerta relacionado a phishing pode ser organizado assim:

1. **Receber o alerta:** identificar o evento que iniciou a investigação.
2. **Fazer a triagem:** avaliar prioridade, contexto e informações disponíveis.
3. **Consultar registros:** procurar eventos relacionados em fontes de log.
4. **Correlacionar evidências:** verificar se há relação entre atividade do usuário, processos, rede e outros eventos.
5. **Examinar indicadores:** consultar fontes de inteligência quando houver indicadores disponíveis.
6. **Registrar a análise:** documentar fatos observados, hipóteses e pontos ainda não confirmados.
7. **Encaminhar ou encerrar:** seguir o procedimento aplicável ao ambiente e à classificação obtida.

Esse fluxo é uma referência geral de investigação SOC, não uma reprodução passo a passo das ações executadas pelo participante no simulador.

## 6. Competências relacionadas

- Fundamentos de operações SOC.
- Triagem e avaliação de alertas.
- Interpretação de logs.
- Noções de investigação de phishing.
- Reconhecimento de indicadores de atividade suspeita.
- Fundamentos de análise de PowerShell e DNS.
- Noções de Threat Intelligence.
- Documentação de investigações de segurança.

## 7. Resultado e evidências

A conclusão da atividade **Phishing Unfolding**, no TryHackMe SOC Simulator, foi divulgada pelo participante em publicação no LinkedIn em **22/12/2026**.

**Escopo da evidência disponível:** a captura da publicação confirma que o participante compartilhou a conclusão do cenário. Não foram fornecidos neste relatório os registros analisados, os alertas individuais, os indicadores consultados ou as decisões tomadas no simulador. Assim, não são atribuídos resultados específicos, classificações de incidentes ou conclusões técnicas que não estejam documentados.

## 8. Conclusão

O cenário **Phishing Unfolding** está relacionado a competências importantes para a atuação defensiva em um SOC. A investigação de phishing exige atenção aos alertas, análise contextual de logs, avaliação de indicadores e documentação cuidadosa.

O laboratório complementa os estudos de Blue Team ao apresentar um contexto de investigação em que diferentes fontes de informação podem ser consideradas em conjunto. Esses fundamentos servem como base para aprofundar conhecimentos em monitoramento, análise de eventos, Threat Intelligence e resposta a incidentes.

---

## Referências

- TryHackMe — [SOC Simulator](https://tryhackme.com/).
- Cenário divulgado: **Phishing Unfolding**.

**Nexguard Security**  
*Defesa estratégica. Segurança ofensiva.*
