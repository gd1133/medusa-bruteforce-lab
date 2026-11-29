# medusa-bruteforce-lab
Laboratório prático de segurança ofensiva e defesa com Kali Linux, Medusa, Metasploitable 2 e DVWA em rede isolada no VirtualBox, incluindo testes de autenticação, enumeração e medidas de mitigação.
# Estudo e Simulação de Ataque de Brute Force com Medusa e Kali Linux

Relatório prático do desafio **Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux**, desenvolvido no contexto da trilha **Hacker do Bem** / **DIO**, com foco na compreensão técnica de ataques de força bruta, enumeração de serviços em rede/aplicação e medidas de defesa em ambiente controlado.

> **Aviso Ético e de Escopo:** Todas as simulações deste estudo foram executadas exclusivamente em máquinas virtuais locais isoladas (rede *Host-Only* no VirtualBox) para fins académicos e de treino. Nenhum teste foi realizado contra sistemas, IPs ou serviços externos sem autorização expressa.

---

## 1. Visão Geral do Estudo

Este laboratório teve como objetivo analisar como falhas de autenticação, palavras-passe fracas ou padrão e serviços expostos sem controlos adequados podem ser testados de forma controlada utilizando o **Kali Linux** e a ferramenta **Medusa**, aliando a prática ofensiva à leitura defensiva de riscos e mitigação.

Ao longo do estudo, buscou-se responder a três questões práticas:
1. Como preparar e isolar uma rede de laboratório no VirtualBox com segurança.
2. Como executar e calibrar testes de autenticação e enumeração sem perder o controlo do escopo e da análise de resposta.
3. Quais medidas técnicas e operacionais reduzem a exposição de contas e serviços a tentativas automatizadas.

---

## 2. Ambiente e Topologia do Laboratório

O ambiente foi montado localmente no **VirtualBox** utilizando uma rede interna isolada (*Host-Only*), garantindo comunicação entre as máquinas virtuais do laboratório sem exposição indevida na rede externa:

- **Máquina de Teste / Auditoria:** Kali Linux (`192.168.56.101` — exemplo de IP na sub-rede *Host-Only*)
- **Máquina(s) Alvo de Estudo:** Metasploitable 2 e aplicação web **DVWA** (`192.168.56.102` — exemplo de IP na sub-rede *Host-Only*)
- **Ferramentas Utilizadas:** `nmap`, `medusa`, `smbclient` e *wordlists* simples de estudo (`users.txt` e `pass.txt`)

![Diagrama do Laboratório](images/lab-topology.png)

---

## 3. Execução dos Testes e Observações Práticas

### 3.1 Validação de Conectividade e Reconhecimento
Antes de qualquer teste de autenticação, foi verificada a conectividade na rede *Host-Only* e o mapeamento de portas/serviços no alvo do laboratório:

```bash
ping -c 4 192.168.56.102
nmap -sV -p 21,22,80,139,445 192.168.56.102
