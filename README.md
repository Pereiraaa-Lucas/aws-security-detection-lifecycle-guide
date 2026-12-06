# 🛡️ AWS Security — Ciclo de Vida de Segurança: Detecção

Guia de revisão técnica e gabarito comentado da verificação de conhecimento do módulo **Segurança — Ciclo de Vida de Segurança: Detecção** (*AWS Training and Certification*), com foco em vetores de infecção por malware, contramedidas preventivas, arquiteturas de Sistemas de Detecção de Intrusão (IDS) e detecção inteligente de ameaças com o **Amazon GuardDuty**.

---

## 📋 Visão Geral dos Tópicos Abordados

* **Vetores de Propagação de Malware:** Identificação dos principais canais de infecção em ambientes corporativos e de nuvem.
* **Contramedidas e Higiene Cibernética:** Varreduras periódicas e manutenção de bases de assinaturas de antivírus.
* **Sistemas de Detecção de Intrusão (IDS):** Diferenciação arquitetural entre **HIDS** (*Host-based*) e **NIDS** (*Network-based*).
* **Detecção Inteligente na AWS:** Fontes de telemetria analisadas pelo **Amazon GuardDuty** (*VPC Flow Logs*, *AWS CloudTrail* e *DNS Logs*).

---

## ✅ Gabarito Comentado (5/5 Acertos)

### Questão 1 — Quais métodos de infecção o malware usa? *(Múltipla escolha — DUAS respostas)*

| Alternativa | Classificação |
| :--- | :---: |
| Impressão digital | ❌ Incorreta |
| Spam | ❌ Incorreta |
| **Dispositivo removível** | ✅ **Correta** |
| **Site não confiável** | ✅ **Correta** |
| Cartão de acesso ao prédio | ❌ Incorreta |

> **Justificativa Técnica:** Softwares maliciosos propagam-se frequentemente por meio de dispositivos removíveis infectados (como unidades flash USB conectadas aos sistemas) e pelo acesso a sites não confiáveis ou comprometidos que realizam downloads automáticos (*drive-by downloads*). Impressão digital e cartão de acesso ao prédio são controles físicos/biométricos de autenticação, enquanto spam refere-se a mensagens não solicitadas.

---

### Questão 2 — Qual das opções é uma contramedida de malware? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| **Fazer uma varredura regular dos sistemas.** | ✅ **Correta** |
| Dimensionar servidores virtuais. | ❌ Incorreta |
| Registrar acesso do usuário. | ❌ Incorreta |
| Monitorar roteadores. | ❌ Incorreta |

> **Justificativa Técnica:** Fazer uma varredura regular dos sistemas com soluções antimalware/antivírus permite detectar, isolar em quarentena e remover códigos maliciosos antes que comprometam os dados ou a operação. Dimensionamento de servidores trata de capacidade, enquanto registro de acessos e monitoramento de roteadores atuam em auditoria e telemetria de rede.

---

### Questão 3 — Qual opção é uma prática recomendada ao usar um software de antivírus? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Relatar achados da varredura ao fornecedor do antivírus de forma consistente. | ❌ Incorreta |
| Trocar de programas de antivírus frequentemente. | ❌ Incorreta |
| **Atualizar os arquivos de definição de vírus com frequência.** | ✅ **Correta** |
| Verificar apenas a memória do computador. | ❌ Incorreta |

> **Justificativa Técnica:** Como novas variantes de malware surgem diariamente, manter os arquivos de definição de vírus (assinaturas) atualizados com frequência é essencial para que o motor do antivírus identifique ameaças recém-descobertas em discos, arquivos e memória.

---

### Questão 4 — Onde o sistema de detecção de intrusão pode ser instalado? *(Múltipla escolha — DUAS respostas)*

| Alternativa | Classificação |
| :--- | :---: |
| Em um roteador | ❌ Incorreta |
| **Em um servidor** | ✅ **Correta** |
| Em uma placa de interface de rede | ❌ Incorreta |
| Em um firewall | ❌ Incorreta |
| **Em uma rede** | ✅ **Correta** |

> **Justificativa Técnica:** Os Sistemas de Detecção de Intrusão (IDS) dividem-se em duas arquiteturas principais: **HIDS** (*Host-based IDS*), instalados diretamente em um servidor ou estação de trabalho para monitorar processos e arquivos locais, e **NIDS** (*Network-based IDS*), implantados em uma rede para inspecionar pacotes e fluxos de tráfego em busca de anomalias.

---

### Questão 5 — Qual das alternativas é a origem de dados usada pelo Amazon GuardDuty para analisar e detectar ameaças? *(Escolha única)*

| Alternativa | Classificação |
| :--- | :---: |
| Achados da varredura do antivírus | ❌ Incorreta |
| **Registros de fluxo da nuvem privada virtual (VPC)** | ✅ **Correta** |
| Alertas do firewall | ❌ Incorreta |
| Notificações por e-mail | ❌ Incorreta |

> **Justificativa Técnica:** O **Amazon GuardDuty** é um serviço de detecção contínua de ameaças que analisa fontes fundamentais de telemetria da AWS — especificamente os **Registros de fluxo da VPC (*VPC Flow Logs*)**, os eventos do **AWS CloudTrail** e os registros de consultas de **DNS** — utilizando aprendizado de máquina e inteligência de ameaças para identificar atividades suspeitas ou não autorizadas.

---

## 🔗 Relação com Laboratórios Práticos

Este módulo teórico fundamenta a implementação prática de defesa de perímetro na AWS, complementando o laboratório **[Proteção contra Malware usando o AWS Network Firewall](../aws-network-firewall-malware-protection)** (filtragem *stateful* com regras Suricata IPS).
```[cite: 40, 41]

---

### 4. Passos Rápidos para Publicar no GitHub

1. Acesse [github.com/new](https://github.com/new), crie o repositório público **`aws-security-detection-lifecycle-guide`**, marque **Add a README file** e clique em **Create repository**.
2. Edite o `README.md`, cole o código Markdown da **Seção 3** acima e clique em **Commit changes**.
3. Clique em **Add file > Upload files**, crie/envie o seu arquivo PDF para a pasta `docs/` e salve o commit.
4. No painel direito (**About**), clique na engrenagem e adicione a descrição e os tópicos da **Seção 1**.
