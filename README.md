# miniguia-estudos-notebooklm
Projeto prático sobre Cibersegurança e IA, desenvolvido para o curso da Riachuelo na DIO.

## 1_ Contexto e Objetivos:
O assunto de interesse foi redes de computadores, com o objetivo de aprimorar o aprendizado de uma das bases da cibersegurança.

## 2_ Curadoria de Fontes
Para alimentar o NotebookLM, selecionei as seguintes fontes (links):
*   [Alura: O que é uma Rede de Computadores?](https://www.alura.com.br/artigos/rede-de-computadores)
*   [OpServices: Principais Protocolos de Rede](https://www.opservices.com.br/protocolos-de-rede/)
*   [Wikipedia: Segurança de Rede](https://pt.wikipedia.org/wiki/Seguran%C3%A7a_de_rede)
*   [Revista DiFatto: IA na Detecção de Ameaças em Redes](https://revistadifatto.com.br/artigos/aplicacao-de-aplicacao-de-inteligencia-artificial-na-deteccao-de-ameacas-em-redes-de-computadores/)
*   [UFRN: Apostila sobre Redes de Computadores (PDF)](https://dca.ufrn.br/~affonso/DCA0447/aulas/rai_cap2_part1.pdf)

## 3_ Engenharia de Prompts e "Cicatrizes"
Prompt Inicial:
> "O que é o protocolo TCP?"
*   **Resultado:** O TCP (Transmission Control Protocol ou Protocolo de Controle de Transmissão) é um dos protocolos fundamentais para o funcionamento da internet, sendo responsável por realizar a transmissão de dados na rede.

Prompt Estratégico:
> "Explique o processo de DoS e como mitigar isso."
*   **Resultado:** O Ataque de Negação de Serviço (DoS) é uma ameaça cibernética cujo objetivo principal é esgotar os recursos de uma rede ou sistema de computadores, visando interromper o seu funcionamento normal e causar a negação de serviços para os usuários legítimos.
                    De acordo com as fontes atuais, a mitigação baseia-se na implementação de camadas de segurança capazes de identificar e filtrar o tráfego anômalo antes que ele derrube a rede.

### Dificuldades encontradas:
*   No início, a IA confundiu camadas do modelo OSI com o modelo TCP/IP. Precisei especificar no prompt: "Baseie sua resposta exclusivamente no modelo de 4 camadas do TCP/IP".

## 4_ Miniguia de Estudo 

### Resumo Estruturado: Redes de computadores
Uma rede de computadores é um conjunto de dispositivos, como computadores autônomos e outros equipamentos, interconectados por meio de um sistema de comunicação com o objetivo de trocar dados. Essa interconexão ocorre através de meios de transmissão físicos (como cabos de cobre e de fibra óptica) ou meios não guiados/sem fio (como Wi-Fi, ondas de rádio e micro-ondas).

### Glossário:
*   **TCP:** Protocolo da camada de transporte responsável por organizar e transportar pacotes de dados, garantindo uma comunicação confiável e a entrega íntegra das informações entre computadores na rede.
*   **Porta (Port):** Ponto final de comunicação (Ex: 80 para HTTP, 443 para HTTPS).
*   **DoS:** Ataque cibernético que visa sobrecarregar e esgotar os recursos de um sistema ou rede com o objetivo de travar e indisponibilizar seus serviços aos usuários legítimos.

### Prompts Reutilizáveis para Revisão:
*   "Resuma os principais ataques de rede na camada 3 (Rede) em formato de tabela."
*   "Crie um quiz de 5 perguntas sobre endereçamento IP e sub-redes."
