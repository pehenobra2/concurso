# Roteiro de Estudos — Concurso BCB (Auditor/Analista — Área: Tecnologia da Informação)

> Base: editais Bacen 2024 e 2013 (Cebraspe). O conteúdo programático oficial do próximo edital ainda não foi publicado — esse roteiro usa a estrutura histórica como referência, que tende a se repetir com poucas variações. Quando o edital novo saí, vale conferir o Anexo de "Objetos de Avaliação" para ajustar detalhes finos.

**Pesos da prova objetiva específica (P2 — 70 itens):** Engenharia de Software (24) > Infraestrutura em TI (17) > Ciência de Dados (14) > Segurança da Informação (7) > Banco de Dados (4) = Gestão em TI (4).
**Conhecimentos básicos (P1 — 50 itens):** Português (25) > Lógica/Estatística (10) = Micro/Macroeconomia (10) > Direito Administrativo (5).

---

## 1. Língua Portuguesa
- Ortografia oficial
- Acentuação gráfica
- Classes de palavras e seu emprego (flexão, emprego no contexto)
- Emprego do sinal indicativo de crase
- Sintaxe da oração e do período
  - Concordância verbal e nominal
  - Regência verbal e nominal
  - Colocação pronominal (próclise, ênclise, mesóclise)
- Pontuação
- Reescrita de frases: substituição, deslocamento e reorganização de termos sem alterar o sentido
- Correção e equivalência de estruturas
- Coesão e coerência textual (conectivos, referenciação, progressão)
- Compreensão e interpretação de textos de gêneros variados (jornalístico, oficial, literário)
- Tipologia textual (narração, descrição, dissertação, injunção)
- Significação das palavras (sinonímia, antonímia, polissemia, denotação/conotação)
- Figuras de linguagem e vícios de linguagem

## 2. Noções de Lógica e Estatística
**Lógica**
- Estruturas lógicas e lógica de argumentação
- Proposições simples e compostas; conectivos lógicos
- Tabelas-verdade
- Equivalências, negações e implicações lógicas
- Diagramas lógicos (conjuntos)
- Análise combinatória (arranjos, combinações, permutações)
- Princípio fundamental da contagem
- Probabilidade básica (espaço amostral, eventos, probabilidade condicional)

**Estatística**
- Estatística descritiva: média, mediana, moda
- Medidas de dispersão: variância, desvio padrão, coeficiente de variação
- Distribuição de frequências, histogramas
- Noções de amostragem (amostragem simples, estratificada)
- Distribuições de probabilidade: normal, binomial
- Correlação e regressão linear simples
- Intervalos de confiança (noção introdutória)

## 3. Direito Administrativo
- Estado, governo e administração pública: conceitos e organização
- Princípios da administração pública (legalidade, impessoalidade, moralidade, publicidade, eficiência, e os correlatos da Lei 9.784/99)
- Organização administrativa: administração direta e indireta, autarquias (atenção: o próprio BCB é uma autarquia especial)
- Poderes administrativos (vinculado, discricionário, hierárquico, disciplinar, regulamentar, de polícia)
- Atos administrativos: conceito, atributos, classificação, extinção (revogação, anulação, convalidação)
- Processo administrativo federal (Lei nº 9.784/1999)
- Licitações e contratos administrativos (Lei nº 14.133/2021): princípios, modalidades, dispensa e inexigibilidade
- Regime jurídico dos servidores públicos federais (Lei nº 8.112/1990): provimento, vacância, direitos, deveres, regime disciplinar, processo administrativo disciplinar
- Responsabilidade civil do Estado
- Controle da administração pública (controle interno, externo, judicial)
- Lei de Acesso à Informação (Lei nº 12.527/2011)
- Lei Geral de Proteção de Dados (Lei nº 13.709/2018 — LGPD): conceitos gerais, agentes de tratamento, direitos do titular

## 4. Fundamentos de Microeconomia e Macroeconomia
**Microeconomia**
- Oferta e demanda; equilíbrio de mercado
- Elasticidades (preço, renda, cruzada)
- Teoria do consumidor (utilidade, curvas de indiferença)
- Teoria da firma e estruturas de custos
- Estruturas de mercado: concorrência perfeita, monopólio, oligopólio, concorrência monopolística
- Falhas de mercado (externalidades, bens públicos, assimetria de informação)

**Macroeconomia**
- Contas nacionais: PIB, PNB, renda nacional
- Inflação e índices de preços (IPCA, INPC, IGP-M)
- Política monetária: instrumentos (taxa Selic, depósitos compulsórios, open market)
- Política fiscal: gastos públicos, dívida pública, resultado primário
- Mercado de trabalho, desemprego, curva de Phillips (noção)
- Câmbio, balanço de pagamentos, regimes cambiais
- Sistema Financeiro Nacional (SFN): estrutura e órgãos reguladores
- Papel e funções do Banco Central, regime de metas de inflação, Copom
- Sistema de Pagamentos Brasileiro (SPB) — noções

## 5. Engenharia de Software *(maior peso — foco prioritário)*
**Processos de desenvolvimento**
- Modelos de processo: cascata, iterativo-incremental, espiral, prototipação, RAD
- Metodologias ágeis: Scrum (papéis, eventos, artefatos), Kanban, XP, Lean
- Manifesto Ágil: valores e princípios
- Métodos híbridos (Scrumban, SAFe — noções)

**Engenharia de requisitos**
- Elicitação, análise, especificação, validação e gestão de requisitos
- Requisitos funcionais x não funcionais
- Técnicas: entrevistas, workshops, prototipação
- Casos de uso (especificação textual e diagramas)
- Histórias de usuário e critérios de aceite

**Modelagem e projeto**
- UML: diagramas de classes, casos de uso, sequência, atividades, componentes, implantação, estados
- Programação orientada a objetos: classes, herança, polimorfismo, encapsulamento, abstração, interfaces
- Princípios SOLID
- Padrões de projeto (GoF): criação (Factory, Singleton, Builder), estruturais (Adapter, Decorator, Facade), comportamentais (Observer, Strategy, Command)
- Refatoração de código e code smells
- Programação estruturada x orientada a objetos x funcional (conceitos comparativos)

**Arquitetura de software**
- Estilos arquiteturais: camadas (layered), cliente-servidor, MVC, MVVM, MVP
- Monolito x microsserviços: vantagens, desvantagens, trade-offs
- Arquitetura orientada a serviços (SOA) e arquitetura orientada a eventos
- APIs: REST (verbos HTTP, status codes, princípios RESTful), SOAP, GraphQL (noções)
- Mensageria (filas, pub/sub) — RabbitMQ, Kafka (conceitos)
- Conceitos de escalabilidade horizontal/vertical

**Qualidade de software**
- Tipos de teste: unitário, integração, sistema, aceitação, regressão
- Técnicas de teste: caixa branca, caixa preta, caixa cinza
- TDD (Test-Driven Development) e BDD (Behavior-Driven Development)
- Métricas de software (complexidade ciclomática, cobertura de testes)
- Modelos de maturidade e qualidade: MPS.BR, CMMI
- Normas ISO/IEC 25010 (qualidade de produto) e ISO/IEC 12207 (processos de ciclo de vida)

**Gerência de configuração e entrega**
- Controle de versão distribuído: Git (branches, merge, rebase, conflitos, Gitflow, trunk-based)
- Integração contínua e entrega contínua (CI/CD): conceitos e ferramentas (Jenkins, GitHub Actions, GitLab CI — noções)
- Containers: Docker (imagens, containers, Dockerfile)
- Orquestração de containers: Kubernetes (conceitos básicos — pods, deployments, services)
- Cultura e práticas DevOps

## 6. Infraestrutura em TI
**Redes de computadores**
- Modelo OSI e modelo TCP/IP (camadas e funções)
- Protocolos: HTTP/HTTPS, FTP, DNS, DHCP, SMTP/POP/IMAP, SSH, Telnet
- Endereçamento IP, máscaras de sub-rede, CIDR, IPv4 e IPv6
- Roteamento e switching (conceitos, VLANs)
- Firewall, proxy, VPN
- Segurança de borda e DMZ

**Sistemas operacionais**
- Conceitos fundamentais: processos, threads, escalonamento, memória virtual, deadlock
- Sistemas Linux: estrutura de diretórios, permissões, gerenciamento de pacotes, shell scripting básico
- Windows Server: noções de administração e Active Directory

**Virtualização e Cloud Computing**
- Hypervisors (tipo 1 e 2), máquinas virtuais
- Modelos de serviço em nuvem: IaaS, PaaS, SaaS
- Modelos de implantação: nuvem pública, privada, híbrida
- Noções gerais sobre AWS, Azure e Google Cloud (serviços mais comuns)

**Armazenamento, backup e disponibilidade**
- RAID (níveis 0, 1, 5, 10)
- SAN x NAS
- Estratégias de backup (completo, incremental, diferencial) e recuperação de desastres (DRP)
- Alta disponibilidade: balanceamento de carga, clusterização, failover

## 7. Banco de Dados
- Modelo relacional e modelagem entidade-relacionamento (ER)
- Normalização e formas normais (1FN, 2FN, 3FN, BCNF)
- SQL: DDL, DML, DQL, DCL — comandos, joins, subqueries, funções de agregação
- Transações e propriedades ACID
- Índices e otimização de consultas (plano de execução, noções)
- Banco de dados NoSQL: modelos de documentos, chave-valor, colunar, grafos (exemplos: MongoDB, Redis, Cassandra)
- Data warehouse: conceitos, modelagem dimensional (esquema estrela/floco de neve)
- OLTP x OLAP, noções de Business Intelligence

## 8. Segurança da Informação
- Princípios: confidencialidade, integridade, disponibilidade, autenticidade, não repúdio
- Criptografia simétrica e assimétrica; funções de hash; assinatura digital; certificado digital; infraestrutura de chaves públicas (ICP-Brasil/PKI)
- Autenticação e controle de acesso: MFA, SSO, RBAC
- Principais ameaças: malware, phishing, ransomware, ataques DDoS, SQL injection, XSS, engenharia social
- Normas e boas práticas: ISO/IEC 27001 e 27002 (gestão de segurança da informação)
- LGPD aplicada à segurança da informação
- Gestão de incidentes de segurança e resposta a incidentes
- Segurança em redes: firewalls, IDS/IPS, segmentação de rede

## 9. Ciência de Dados
- Big Data: conceitos e os 5 Vs (volume, velocidade, variedade, veracidade, valor)
- Ecossistema Big Data: Hadoop, Spark (conceitos gerais, não é preciso codar)
- Machine Learning: aprendizado supervisionado, não supervisionado e por reforço (conceitos)
- Algoritmos comuns: regressão linear/logística, árvores de decisão, k-means, k-NN
- Avaliação de modelos: overfitting, underfitting, métricas básicas (acurácia, precisão, recall)
- Pipelines de dados e ETL (extração, transformação, carga)
- Visualização de dados e storytelling com dados
- Python para análise de dados: noções de pandas e numpy

## 10. Gestão em TI
- ITIL: ciclo de vida de serviços, gestão de incidentes, problemas e mudanças
- COBIT: governança e gestão de TI
- Gestão de projetos: PMBOK (grupos de processos, áreas de conhecimento), aplicação de métodos ágeis à gestão
- Indicadores e métricas de TI (KPIs, SLAs)
- Gestão de riscos em TI
- Compliance, governança corporativa e alinhamento estratégico de TI ao negócio

## 11. Provas Discursivas
- **P3 (atualidades):** acompanhar notícias de economia, política monetária, tecnologia e geopolítica; praticar dissertação argumentativa em até 40 linhas.
- **P4 (situação-problema da área específica):** praticar redação técnica sobre temas de TI (ex.: decisão entre monolito e microsserviços, adoção de uma metodologia ágil, plano de resposta a um incidente de segurança) em até 80 linhas — treine estruturar problema, análise técnica e solução justificada.

## 12. Etapas que não são "matéria" mas pesam na aprovação
- Avaliação de títulos: pós-graduação (especialização, mestrado, doutorado) pontua — se já estiver cursando ou puder concluir antes da inscrição, vale a pena.
- Sindicância de vida pregressa: documentação (antecedentes criminais, FIC) — organize com antecedência.
- Programa de Capacitação (Procap): etapa eliminatória após a aprovação, já como parte do processo de formação.

---

### Como usar este roteiro
1. Comece pelo que é mais novo pra você: Direito Administrativo e Português formal.
2. Em paralelo, formalize o que você já sabe na prática (Engenharia de Software, BD) revisando terminologia "de prova" — Cebraspe cobra definição precisa, não só prática.
3. Deixe Economia para depois de cobrir o básico de TI, já que pesa menos pra você (área TI) do que pra quem vai prestar Economia.
4. Resolva provas anteriores do Bacen (2024 e 2013) por matéria, cronometrando.
