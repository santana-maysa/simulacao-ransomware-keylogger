# Simulação: Ransomware & Keylogger (Python) — Projeto de Aprendizado

**Aviso legal e ético:**  
Este repositório contém **documentação, pseudocódigo e simulações seguras** usadas somente para fins educacionais e de defesa. **Não há código executável que implemente malware real**. Todos os experimentos devem ser realizados em ambiente isolado (VM) com dados sintéticos e com total controle do responsável.

---

## Objetivo
Demonstrar e documentar o funcionamento conceitual de duas classes de ameaça (ransomware e keylogger), abordar a montagem de um laboratório seguro para estudos, e apresentar estratégias de defesa, detecção e mitigação.

## O que foi feito (resumo do projeto)
1. Revisão teórica de ransomware e keylogger com diagramas e pseudocódigo.
2. Montagem de um laboratório seguro (VM, snapshots, rede isolada) documentado em `lab_setup/`.
3. Simulação **não executável**: geração de eventos sintéticos e logs que representam o comportamento de interesse.
4. Análise das técnicas de detecção e mitigação, consolidada em `docs/defesa_e_mitigacao.md`.

# Reflexão sobre Defesa — Ransomware & Keylogger

## Introdução
Este documento apresenta um conjunto estruturado de medidas preventivas, de detecção e de resposta relacionadas a ransomware e keyloggers. O objetivo é transformar o entendimento técnico em controles práticos que reduzam risco, impacto e tempo de recuperação.

---

## Princípios gerais de segurança
1. **Princípio do menor privilégio:** contas e serviços devem ter apenas os privilégios estritamente necessários.  
2. **Defesa em profundidade:** múltiplas camadas (perímetro, rede, endpoint, aplicação, dados) reduzem probabilidade e impacto.  
3. **Isolamento de ativos críticos:** segmentação de rede e separação de ambientes (produção/teste/backups).  
4. **Zero trust:** não confiar implicitamente em endpoints ou usuários dentro do perímetro.

---

## Prevenção (controles proativos)
### Backups
- Backups regulares, **imutáveis** quando possível (WORM) e offline/air-gapped para proteger contra cifragem em massa.
- Planos de verificação e testes de restauração periódicos.

### Gestão de patches e hardening
- Atualizações automáticas ou com janela controlada para sistemas operacionais, aplicações e dependências.
- Reduzir software desnecessário em endpoints (menor superfície de ataque).

### Controle de acesso e autenticação
- Autenticação multifator (MFA) para acesso privilegiado.
- Revisão periódica de contas inativas e privilégios.

### Política de anexos e e-mails
- Filtragem de e-mail: sandboxing de anexos, bloqueio de macros e verificação de links.
- Treinamento em phishing e campanhas de conscientização regulares.

### Aplicação de segurança em endpoints
- EDR (Endpoint Detection and Response) com heurísticas para comportamento (p.ex., encriptação massiva, keylogging).
- HIPS (Host-based Intrusion Prevention Systems) e controle de execução de aplicações.

---

## Detecção (monitoramento e alertas)
### Logs e telemetria
- Centralizar logs em SIEM: logs de endpoint, logs de firewall, logs de identidade, logs de backup.
- Coletar eventos relevantes: criação/remoção de shadow copies, renomeações em massa, criação rápida de arquivos, novas autorun tasks.

### Indicadores de comportamento (Behavioral IOCs)
- Atividade de criptografia em lote (muitos arquivos abertos/gravação em curto período).
- Processos que chamam APIs de criptografia ou librarias de cifragem não usuais.
- Hooks de teclado ou módulos carregados no espaço de usuário que não fazem parte do inventário aprovado.

### Integridade de ficheiros
- File Integrity Monitoring (FIM): checar hashes e alertar alteração em massa de arquivos críticos.
- Monitorar folders sensíveis (Documentos, Desktop, shares) para mudanças atípicas.

### Honeypots e armadilhas
- Pastas “canary” ou arquivos honeypot com acesso monitorado para detecção precoce de exfiltração ou cifragem.

---

## Contenção e Resposta (IR)
### Playbook de resposta
1. **Identificação:** validar alerta, coletar artefatos (process list, conexões de rede, hashes, timeline).
2. **Isolamento:** remover host da rede ou isolar VLAN para impedir propagação.
3. **Preservação:** coletar evidência (logs, snapshots) antes de reiniciar ou limpar.
4. **Erradicação:** remover persistência e binários maliciosos, aplicar correções.
5. **Recuperação:** restaurar a partir de backups verificados.
6. **Ação pós-incidente:** lições aprendidas, atualização de playbooks e comunicação.

### Quais artefatos coletar (mínimo)
- Listagem de processos, conexões de rede (netstat), horários de modificação de arquivos, logs de EDR, cópias de arquivos suspeitos, event logs do Windows / syslog.

---

## Mitigação específica para keyloggers
- **Bloquear APIs suspeitas e hooks:** controlar uso de APIs que interceptam teclado (monitor via EDR).  
- **Proteção de input sensível:** usar técnicas como credential vaults (cofres) e teclados virtuais em operações críticas.  
- **Restrição de execução de software desconhecido:** AppLocker/whitelisting.  
- **Monitorar processos que instalam drivers ou fazem hooks de baixo nível.**

---

## Mitigação específica para ransomware
- **Minimizar privilégios em shares de rede:** aplicar ACLs restritivas e autenticação forte.  
- **Shadow copies e backups offline:** ter planos de recuperação que não dependam do sistema infectado.  
- **Desativar serviços não necessários** que possam ser usados como vetores laterais (p.ex., serviços remotos inseguros).

---

## Métricas de segurança recomendadas
- Tempo médio para detecção (MTTD) e tempo médio para recuperação (MTTR).  
- Percentual de endpoints com EDR ativo.  
- Número de backups validados com sucesso no último ciclo.  
- Taxa de sucesso em exercícios de phishing (para avaliar treinamento).

---

## Recomendações finais e considerações éticas
- Priorizar proteção de dados sensíveis e manter inventário atualizado de ativos.  
- Investir em awareness: tecnologia sozinha não resolve problemas humanos (phishing, comportamento de risco).  
- Legalidade: toda investigação forense deve respeitar normas e leis aplicáveis — envolver jurídico quando necessário.  
- Transparência e documentação: cada incidente deve gerar um relatório com ações tomadas, lições e alterações no ambiente.

