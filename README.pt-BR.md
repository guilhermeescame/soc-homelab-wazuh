# SOC Home Lab: Monitoramento de Segurança de Ponta a Ponta com Wazuh, Suricata e FortiGate

*Also available in English: [README.md](./README.md)*

Um pequeno Security Operations Center construído do zero em um host VMware ESXi dedicado. O laboratório junta telemetria de firewall, rede, identidade e endpoint em um único fluxo de monitoramento, e documenta cada decisão, limitação e resultado de teste ao longo do projeto.

**Status atual:** Capítulo 3 concluído — o laboratório detecta, responde e reporta. O andamento de cada marco está no [Roadmap](./ROADMAP.md).

## Por que construí este laboratório

Trabalhei com NOC e operações de cloud, então redes, monitoramento de infraestrutura, virtualização e troubleshooting sempre fizeram parte do meu dia a dia. Este laboratório é o meu jeito de levar essa experiência para a área de segurança: em vez de só estudar os conceitos de detecção, eu monto o pipeline de monitoramento e investigo o que sai dele.

Esse é meu primeiro projeto estruturado de SOC, então o escopo é pequeno de propósito. Nada novo entra enquanto o que já está rodando não estiver entendido, testado e documentado.

## O que o laboratório faz

O fluxo central, do começo ao fim:

1. O Kali Linux gera atividade de teste controlada a partir de uma rede isolada.
2. O FortiGate roteia, filtra e registra o tráfego entre a rede de Ataque e a rede SOC.
3. O Suricata escuta o segmento monitorado de forma passiva, enquanto os endpoints geram telemetria de sistema e de identidade.
4. O Wazuh centraliza tudo: é lá que acontecem a detecção, a investigação e a resposta.
5. Alertas de alta severidade disparam um bloqueio reversível no host atacado e uma notificação em um canal privado.
6. Cada cenário de teste termina com evidências revisadas e um relatório de investigação.

Esse fluxo foi validado por quatro cenários, um a cada fase do projeto. No Capítulo 1, uma descoberta de rede a partir do Kali ([UC-01](./investigations/UC-01/report.md)) e falhas de autenticação contra o Active Directory ([UC-02](./investigations/UC-02/report.md)). No Capítulo 2, um download cradle em PowerShell no endpoint Windows ([UC-03](./investigations/UC-03/report.md)). No Capítulo 3, o ciclo completo de detectar, bloquear, reverter e notificar ([UC-04](./investigations/UC-04/report.md)). Os limites e critérios de aceitação de cada capítulo estão nos documentos de escopo: [Capítulo 1](./docs/00-project-scope.md), [Capítulo 2](./docs/08-chapter-2-scope.md), [Capítulo 3](./docs/14-chapter-3-scope.md).

## O que este projeto demonstra

Habilidades que o laboratório colocou em prática, cada uma com documento e evidências:

- **Segmentação de rede e políticas de firewall** com uma limitação real: a licença de avaliação permite só três políticas, então cada uma precisou ser bem escolhida.
- **Implantação de SIEM e pipelines de telemetria** — registro de agentes, ingestão via syslog e coleta de arquivos, tudo convergindo em um único nó Wazuh.
- **Monitoramento passivo de rede** — onde posicionar o IDS, como montar a interface de captura e a configuração de switch virtual que torna o sniffing possível.
- **Engenharia de detecção** — a telemetria do endpoint foi estudada antes de qualquer regra existir. As regras customizadas do Wazuh foram construídas contra ataques controlados, ajustadas contra os falsos positivos que geraram e mapeadas ao MITRE ATT&CK.
- **Resposta automatizada** — enriquecimento de alertas que separa hosts conhecidos de desconhecidos, um bloqueio reversível disparado pelo alerta enriquecido, notificações saindo do SIEM e os riscos operacionais documentados antes de ligar a automação.
- **Validação baseada em evidências** — cada marco fecha com testes controlados, comparação entre o esperado e o observado e capturas de tela revisadas, não com um "está instalado".
- **Virtualização e operações de infraestrutura** — rede no ESXi, alocação de recursos e o que significa rodar um laboratório inteiro em uma única máquina física.

## Arquitetura

O laboratório roda em um host VMware ESXi 6.7 dedicado: Intel Xeon E5-2680 v4 de 14 núcleos, 64 GB de RAM, SSD e uma única interface de rede física.

Só o switch virtual externo tem uplink físico. As redes SOC e de Ataque existem apenas dentro do host, e o FortiGate é o único caminho roteado entre elas.

Tudo o que aparece no diagrama está implantado e validado. As setas contínuas mostram a telemetria chegando ao Wazuh; as tracejadas mostram a resposta e a notificação adicionadas no Capítulo 3.

```mermaid
flowchart LR
    PHYSICAL["Rede física e Internet"]
    DISCORD["Discord<br/>canal privado"]

    subgraph ESXI["Host VMware ESXi 6.7 dedicado"]
        WAN["WAN Soc<br/>vSwitch0 com uplink"]
        FG["FortiGate 7.4.12"]
        SOCNET["Rede SOC<br/>vSwitch-Lab"]
        ATTACKNET["Rede de Ataque<br/>vSwitch-Attack"]

        KALI["Kali Linux"]
        WAZUH["Wazuh All-in-One"]
        SURICATA["Suricata IDS"]
        AD["Active Directory"]
        WIN10["Windows 10"]
        DEBIAN["Debian Desktop"]

        WAN -->|"port1"| FG
        KALI --- ATTACKNET
        ATTACKNET -->|"port3"| FG
        FG -->|"port2"| SOCNET
        SOCNET --- WAZUH
        SOCNET --- SURICATA
        SOCNET --- AD
        SOCNET --- WIN10
        SOCNET --- DEBIAN
    end

    PHYSICAL --> WAN
    FG -->|"Syslog"| WAZUH
    AD -->|"Agente Wazuh"| WAZUH
    WIN10 -->|"Agente Wazuh"| WAZUH
    DEBIAN -->|"Agente Wazuh"| WAZUH
    SURICATA -->|"eve.json via Agente Wazuh"| WAZUH

    WAZUH -.->|"Active Response<br/>bloqueio de firewall"| AD
    WAZUH -.->|"Alertas nível 12+"| DISCORD
```

## Escolhas de tecnologia

| Tecnologia | Papel no laboratório |
|---|---|
| VMware ESXi 6.7 | Hipervisor dedicado. Mantém as redes internas isoladas no nível do switch virtual. |
| FortiGate 7.4.12 (Evaluation) | Roteamento, segmentação e aplicação de políticas entre as redes. A licença de avaliação limita o laboratório a três políticas de firewall — uma limitação real que o projeto precisou contornar. |
| Wazuh all-in-one (Ubuntu Server 24.04) | O SIEM central. Recebe a telemetria dos agentes, do syslog e do Suricata; é o único lugar onde os eventos são analisados. |
| Suricata (Ubuntu Server 24.04) | IDS de rede passivo no segmento monitorado, exportando eventos estruturados pelo `eve.json`. |
| Sysmon (Windows 10) | Telemetria de endpoint no nível de processo — linhas de comando, hashes e cadeia de processos-pai alimentando o trabalho de detecção. |
| Active Directory + Windows 10 | Identidade, autenticação e telemetria de endpoint Windows. |
| Debian Desktop | Visibilidade de endpoint Linux. |
| Kali Linux | Fonte do tráfego de teste controlado, confinado à Rede de Ataque isolada. |
| Discord (webhook) | Canal de notificação para alertas de alta severidade, acionado por uma integração customizada no manager. |

## Decisões que valem uma explicação

Algumas escolhas concentram boa parte do raciocínio do laboratório:

- **A política da rede de Ataque para a SOC permite tudo, de propósito.** Este é um laboratório de detecção: o tráfego de ataque precisa cruzar a fronteira e ser visto, não bloqueado logo na entrada. O NAT fica desabilitado nesse caminho para que cada log registre o endereço de origem real. O [baseline de segmentação](./docs/02-fortigate-segmentation.md) explica o trade-off.
- **Três políticas de firewall é tudo o que a licença oferece, e as três estão em uso.** Quais caminhos receberam uma política própria e quais ficaram no deny implícito foi uma decisão de projeto, documentada no [mesmo baseline](./docs/02-fortigate-segmentation.md).
- **O IDS captura em uma interface sem endereço IP.** Um port group promíscuo e uma interface dedicada só para escuta separam a captura da gerência — o mais próximo que um laboratório virtual chega de uma porta SPAN. Os detalhes estão na [validação do sensor](./docs/05-suricata-sensor.md).
- **O Kali fica fora do monitoramento, de propósito.** A máquina de ataque não tem agente, então tudo o que aparece dela no SIEM é o que a defesa realmente conseguiu enxergar, nada mais. O raciocínio está no [onboarding de agentes](./docs/03-wazuh-agent-onboarding.md).

## Documentação

Cada marco gerou um documento, escrito enquanto o trabalho acontecia:

| Documento | O que cobre | Marco |
|---|---|---|
| [Escopo do Capítulo 1](./docs/00-project-scope.md) | Limites, fontes de telemetria, cenários de validação e critérios de aceitação — o contrato do capítulo | C1-01 |
| [Baseline de Infraestrutura](./docs/01-infrastructure-baseline.md) | Host ESXi, rede virtual, inventário de VMs, plano de IPs e caminhos de tráfego | C1-02 |
| [Baseline de Segmentação FortiGate](./docs/02-fortigate-segmentation.md) | Interfaces, políticas de firewall, matriz de tráfego esperada e os testes de allow/deny que a comprovam | C1-03 |
| [Onboarding de Agentes Wazuh](./docs/03-wazuh-agent-onboarding.md) | Implantação do manager, convenção de nomes dos agentes, registro e verificação | C1-04 |
| [Integração de Telemetria FortiGate](./docs/04-fortigate-telemetry.md) | O pipeline de syslog e o evento controlado que valida a decodificação de ponta a ponta | C1-05 |
| [Validação do Sensor Suricata](./docs/05-suricata-sensor.md) | Desenho da captura, configuração do sensor e a prova de captura passiva | C1-06 |
| [Integração Suricata e Wazuh](./docs/06-suricata-wazuh-integration.md) | A coleta do `eve.json` pelo agente do host e o alerta controlado que a valida | C1-07 |
| [UC-01: Descoberta de Rede](./investigations/UC-01/report.md) | Relatório de investigação — um scan controlado a partir do Kali, rastreado por FortiGate, Suricata e Wazuh | C1-08 |
| [UC-02: Falhas de Autenticação](./investigations/UC-02/report.md) | Relatório de investigação — um brute force SMB controlado contra o Active Directory, do evento Windows ao alerta no Wazuh | C1-09 |
| [Encerramento do Capítulo 1](./docs/07-chapter-1-closure.md) | Revisão dos critérios de sucesso, versões e limitações consolidadas e lições aprendidas | C1-10 |
| [Escopo do Capítulo 2](./docs/08-chapter-2-scope.md) | O que a engenharia de detecção precisa entregar, o fluxo que ela valida e o que fica de fora | C2-01 |
| [Implantação do Sysmon](./docs/09-sysmon-deployment.md) | Telemetria no nível de processo no endpoint Windows — escolha de configuração, coleta e a lacuna de alertas que ela expôs | C2-02 |
| [Baseline de Telemetria do Sysmon](./docs/10-sysmon-baseline.md) | Como o endpoint se comporta quando está tudo normal — distribuição de eventos, um atualizador barulhento e um indicador de injeção investigado | C2-03 |
| [UC-03: Execução Suspeita de PowerShell](./investigations/UC-03/report.md) | Relatório de investigação — um download cradle controlado em PowerShell, capturado no Sysmon e rastreado até o Wazuh, e a lacuna de alertas que ele expõe | C2-04 |
| [Regra de Detecção Customizada](./docs/11-custom-detection-rule.md) | A primeira regra Wazuh customizada — uma detecção de download cradle em PowerShell, por que foi reconstruída sobre Script Block Logging e como foi validada | C2-05 |
| [Ajuste de Regra](./docs/12-rule-tuning.md) | A regra diante do uso normal de PowerShell, o falso positivo que apareceu e o ajuste que mantém o cradle e descarta o ruído | C2-06 |
| [Encerramento do Capítulo 2](./docs/13-chapter-2-closure.md) | Revisão dos critérios de sucesso, mapeamento MITRE ATT&CK e suas lacunas, versões e limitações consolidadas e lições aprendidas | C2-07, C2-08 |
| [Escopo do Capítulo 3](./docs/14-chapter-3-scope.md) | O que resposta e automação precisam entregar, como as duas cadeias de detecção dividem papéis e o que fica de fora | C3-01 |
| [Enriquecimento com Lista CDB](./docs/15-cdb-enrichment.md) | Uma lista de hosts conhecidos e uma regra que dá peso diferente às falhas de autenticação conforme a origem — origens desconhecidas sobem de severidade, as conhecidas ficam em paz | C3-02 |
| [Active Response](./docs/16-active-response.md) | Um bloqueio via `netsh` no controlador de domínio que dispara na regra enriquecida, segura uma nova tentativa e se desfaz sozinho por timeout | C3-03 |
| [Notificações no Discord](./docs/17-discord-notifications.md) | Uma integração customizada que encaminha alertas de alta severidade para um canal do Discord, e os ajustes de TLS e Cloudflare que ela exigiu para funcionar | C3-04 |
| [Salvaguardas de Resposta](./docs/18-response-safeguards.md) | Os riscos operacionais da resposta automatizada e as proteções contra eles, escritos antes do teste de ciclo completo | C3-05 |
| [UC-04: Ciclo Completo de Resposta](./investigations/UC-04/report.md) | Relatório de investigação — o brute force do UC-02 repetido contra o pipeline endurecido, rastreado do alerta ao bloqueio, à reversão e à notificação | C3-06 |
| [Encerramento do Capítulo 3](./docs/19-chapter-3-closure.md) | Revisão dos critérios de sucesso, cobertura ATT&CK e seus limites, versões e limitações consolidadas e lições aprendidas | C3-07 |
| [Roadmap do Projeto](./ROADMAP.md) | Marcos, foco atual e status — o único lugar onde o status fica | — |

## Estrutura do repositório

```
.
├── README.md            ← versão em inglês
├── README.pt-BR.md      ← você está aqui
├── ROADMAP.md           ← status dos marcos
├── LICENSE              ← MIT
├── docs/
│   ├── NN-*.md          ← um documento por marco (ver tabela acima)
│   └── img/             ← evidências sanitizadas, uma pasta por documento
├── detection/
│   ├── local_rules.xml  ← regras Wazuh customizadas (100100 cradle, 100110 enriquecimento)
│   └── known-hosts      ← lista CDB dos hosts conhecidos do laboratório
├── integrations/
│   ├── custom-discord   ← wrapper de notificação Wazuh → Discord
│   └── custom-discord.py
└── investigations/      ← relatórios de investigação STAR, uma pasta por cenário
    ├── UC-01/           ← report.md + evidence/
    ├── UC-02/
    ├── UC-03/
    └── UC-04/
```

## O que cada capítulo entregou

Os Capítulos 1 e 2 construíram a parte que enxerga. O primeiro montou e validou o pipeline de telemetria completo: cada endpoint reportando ao Wazuh como agente ativo, os logs do FortiGate chegando por syslog e o `eve.json` do Suricata entrando pelo agente do host. Duas investigações fecharam essa etapa, seguindo o rastro do atacante até o SIEM: a descoberta de rede no [UC-01](./investigations/UC-01/report.md) e o brute force de credenciais no [UC-02](./investigations/UC-02/report.md). O segundo transformou essa visibilidade em detecção: Sysmon no endpoint Windows ([implantação](./docs/09-sysmon-deployment.md), [baseline](./docs/10-sysmon-baseline.md)), um download cradle controlado capturado no [UC-03](./investigations/UC-03/report.md) e uma regra customizada que alerta quando ele aparece — [construída](./docs/11-custom-detection-rule.md), [ajustada contra falsos positivos](./docs/12-rule-tuning.md) e [mapeada ao ATT&CK](./docs/13-chapter-2-closure.md).

O Capítulo 3 construiu a parte que age. Primeiro veio o enriquecimento: uma lista de hosts conhecidos e uma regra que dá peso diferente às falhas de autenticação conforme a origem ([C3-02](./docs/15-cdb-enrichment.md)). Um brute force vindo de um endereço desconhecido vira alerta de alta severidade; uma senha errada digitada em um host do domínio continua sendo só isso. Depois veio a resposta: um Active Response pequeno e reversível ([C3-03](./docs/16-active-response.md)) que dispara nesse alerta, bloqueia a origem no controlador de domínio, segura uma nova tentativa e remove o bloqueio sozinho quando o tempo expira. Por fim, as notificações: uma integração customizada ([C3-04](./docs/17-discord-notifications.md)) que manda todo alerta de alta severidade para um canal do Discord. Antes de testar tudo isso funcionando junto, os riscos e as salvaguardas da automação foram documentados ([C3-05](./docs/18-response-safeguards.md)). O [UC-04](./investigations/UC-04/report.md) testou a cadeia inteira, e o [Encerramento do Capítulo 3](./docs/19-chapter-3-closure.md) revisa critérios, versões, limitações e lições.

## Onde o projeto termina e o que viria depois

Três capítulos levaram o laboratório de um hipervisor vazio a um pipeline que enxerga um ataque, alerta, contém e reporta. O projeto termina aqui, e é justo deixar os limites claros para quem for ler: a resposta cobre uma técnica em um único host, a contenção não passa do firewall do próprio controlador de domínio e a lista de hosts conhecidos é mantida manualmente.

Nenhum desses pontos é um defeito; são extensões naturais que ficaram para depois — bloqueio na borda pela API do FortiGate, um segundo agente respondendo, uma lista gerada a partir do inventário, agregação de notificações para aguentar um pico de alertas. Os encerramentos de cada capítulo ([1](./docs/07-chapter-1-closure.md), [2](./docs/13-chapter-2-closure.md), [3](./docs/19-chapter-3-closure.md)) registram essas limitações em detalhe.

## Segurança e limites éticos

Toda simulação de ataque acontece contra sistemas do próprio laboratório, dentro do ambiente isolado. Nada fica exposto à internet e nenhum malware real é usado. Só duas conexões saem do laboratório, e nenhuma delas é um ataque: as validações do sensor e dos endpoints acessam uma página inofensiva do `testmynids.org`, um serviço público criado exatamente para isso, e as notificações do Capítulo 3 publicam em um canal privado do Discord via webhook. Tudo o que vai a público — capturas de tela, configurações, eventos, amostras de log — passa por revisão antes para tirar credenciais, dados pessoais e detalhes desnecessários da infraestrutura.

## Contato

- [GitHub](https://github.com/guilhermeescame)
- [LinkedIn](https://www.linkedin.com/in/guilherme-barbirato-escame-053bb6293/)
