# 📚 Relatório de Avaliação e Documentação: Ransomware e Keylogger Simulado

Este repositório serve como a documentação e entrega final para o desafio prático de cibersegurança e programação Python, focando na implementação e análise de dois tipos de malware para **fins estritamente educacionais**.

---

## ⚠️ AVISO LEGAL E Propósito Educacional

Este código foi desenvolvido e testado em um ambiente controlado para fins de **aprendizagem, experimentação e documentação**.

O objetivo central foi **compreender profundamente a mecânica de operação** do Ransomware e do Keylogger, e a partir desse entendimento, **desenvolver estratégias robustas de mitigação e defesa**. **O uso para qualquer atividade maliciosa ou ilegal é estritamente proibido.**

---

## 🎯 Objetivos de Aprendizagem Demonstrados

Ao concluir este desafio, demonstrei proficiência nos seguintes aspectos:

* **Compreensão de Malwares:** Análise e implementação da lógica por trás de ataques de **Ransomware** (criptografia simétrica com `Fernet`) e **Keylogger** (captura de entrada com `pynput`).
* **Programação Python:** Utilização eficaz de módulos como `os`, `smtplib`, `threading`, `pynput`, e `cryptography`.
* **Arquitetura de Ataque:** Simulação de um ciclo de vida de ataque, desde a infecção (execução do script) até a exfiltração de dados (envio de logs por e-mail).
* **Reflexão de Defesa (Blue Team):** Identificação de vulnerabilidades e proposta de medidas de segurança.

---

## 1. 🔑 Ransomware Simulado (Análise e Implementação)

O módulo de Ransomware foi implementado em dois scripts: `ransomware.py` (criptografia) e `decrypter.py` (descriptografia), utilizando o algoritmo **Fernet** da biblioteca `cryptography`.

### 1.1. Detalhes da Implementação

| Arquivo/Função | Módulos Principais | Função Primária |
| :--- | :--- | :--- |
| **`ransomware.py`** | `os`, `cryptography.fernet` | Gera a chave (`gerar_chave`), busca arquivos em `teste_files` (`encontrar_arquivos`), e criptografa os dados. |
| **`decrypter.py`** | `os`, `cryptography.fernet` | Carrega a chave (`carregar_chave`) e reverte a criptografia (`descriptografar_arquivos`). |
| `criar_mensagem_resgate()` | N/A | Cria o arquivo `LEIA_ISSO.txt` com a nota de resgate simulada. |

**Desafio Enfrentado (e Solução):**
A principal dificuldade foi garantir que o *ransomware* **não se criptografasse** (ou a chave) durante a execução. A solução foi implementar uma regra robusta na função `encontrar_arquivos`, que explicitamente ignora o próprio script (`ransomware.py`) e qualquer arquivo que termine com a extensão da chave (`.key`).

### 1.2. Demonstração de Execução
<img width="810" height="832" alt="ransoware" src="https://github.com/user-attachments/assets/2a37210c-bfd1-405a-a74e-f3489a2c8c95" />
<img width="693" height="935" alt="descriptografar" src="https://github.com/user-attachments/assets/50f45354-bb19-4d2e-be76-ab69068d77d5" />
<img width="670" height="484" alt="descrip" src="https://github.com/user-attachments/assets/401925fe-1267-4289-8c00-8c9a0785739b" />


``

---

## 2. ⌨️ Keylogger Simulado (Análise e Implementação)

O Keylogger foi implementado em `keylogger.py`, com o objetivo de capturar teclas de forma discreta e exfiltrar os dados via e-mail em intervalos agendados.

### 2.1. Detalhes da Implementação

| Seção do Código | Módulos Principais | Função Primária |
| :--- | :--- | :--- |
| **`on_press(key)`** | `pynput.keyboard` | Função de *callback* que captura cada evento de tecla. Trata teclas especiais (Enter, Space, Backspace) para manter o log limpo e legível. |
| **`enviar_email()`** | `smtplib`, `email.mime.text`, `threading.Timer` | Formata o log de teclas como MIMEText, autentica no servidor SMTP (`smtp.gmail.com:587`), envia a mensagem e limpa a variável global `log`. O `Timer(60, ...)` agenda o próximo envio. |
| **Listener** | `pynput.keyboard` | `with keyboard.Listener(...)` inicia o monitoramento do teclado em *background* e `listener.join()` mantém o programa ativo. |

**Desafio Enfrentado (e Solução):**
A maior complexidade foi o **tratamento da variável de log**. Por se tratar de um *listener* e um *timer* operando em *threads* separadas, a variável `log` precisou ser declarada como `global` em ambas as funções (`on_press` e `enviar_email`) para permitir a captura contínua e a limpeza após o envio, sem erros de concorrência.

### 2.2. Configuração de Exfiltração
* **Serviço:** SMTP do Gmail (Porta 587, TLS/STARTTLS).
* **Credenciais:** Utilização de `email_origem` e `senha_email` (observação: a senha deve ser uma "Senha de Aplicativo" para contas modernas do Google).
* **Furtividade:** O agendamento periódico com `Timer(60, ...)` simula a exfiltração em lote, visando evitar detecção imediata.

 ### 2.3. Demonstração de Execução

 <img width="609" height="868" alt="keylogger_email" src="https://github.com/user-attachments/assets/01d5be15-1228-425a-b81f-e965abbf8c82" />
<img width="588" height="628" alt="keylogger" src="https://github.com/user-attachments/assets/425929c3-d902-435a-92ff-564ddb5d6b0b" />


---

## 3. 🛡️ Reflexão e Estratégias de Defesa (Blue Team)

A partir da simulação, as seguintes estratégias de defesa tornam-se evidentes e críticas:

| Tipo de Ataque | Vetor de Detecção/Mitigação | Medidas de Defesa Propostas |
| :--- | :--- | :--- |
| **Ransomware** | **Comportamento de Arquivo:** Alta taxa de operações de leitura/escrita em múltiplos arquivos, renomeação em massa. | **EDR/Antivírus:** Soluções que detectam padrões de criptografia em *tempo real*. **Backup:** Implementação de backups 3-2-1. **Permissões:** Restrição de permissões de escrita em diretórios críticos. |
| **Keylogger** | **Comunicação de Rede:** Tráfego de saída incomum para servidores de e-mail (SMTP) ou webhooks. **Processos:** Detecção de *listeners* de teclado rodando como processos não essenciais. | **Firewall:** Bloqueio de conexões de saída suspeitas. **Monitoramento de Processos:** Auditoria de processos rodando em *background*. **Autenticação Multi-Fator (MFA):** Essencial, pois o keylogger rouba a senha. |

### Conclusão
Este projeto prático foi fundamental para solidificar o conhecimento sobre a dinâmica de Malwares, movendo-se da teoria para a implementação controlada. A principal lição aprendida é que a defesa eficaz exige uma compreensão aprofundada da lógica de ataque, especialmente em relação à persistência, furtividade e exfiltração de dados.

---
