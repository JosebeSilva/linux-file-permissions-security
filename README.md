# Gerenciamento de Permissões de Arquivos e Diretórios no Linux

Este projeto faz parte do meu portfólio de Cibersegurança e foi desenvolvido durante o curso **Google Cybersecurity Professional Certificate**[cite: 1]. 

Nesta atividade, assumo o papel de Analista de Segurança Cibernética para uma organização, auditando e ajustando permissões de acesso no ambiente Linux para garantir o alinhamento com as diretrizes de segurança da empresa[cite: 1].

---

## O Cenário

A equipe de pesquisa precisava alinhar os direitos de acesso de arquivos e diretórios específicos da pasta `projects` com as políticas internas de segurança[cite: 1]. As configurações anteriores não correspondiam aos níveis de autorização exigidos, representando potenciais riscos de acesso não autorizado[cite: 1].

Minha missão foi inspecionar o ambiente, identificar inconsistências de permissão e aplicar os comandos adequados no Linux para restruturar os acessos dos usuários, grupos e terceiros[cite: 1].

## Ferramentas e Tecnologias Exploradas

*   **Sistema Operacional:** Linux (Bash Shell)[cite: 1].
*   **Comandos de Auditoria:** `ls -la` para listagem detalhada de permissões e arquivos ocultos[cite: 1].
*   **Controles de Acesso:** Comando `chmod` para ajuste fino de permissões de leitura (`r`), escrita (`w`) e execução (`x`)[cite: 1].

---

## A Investigação e Ajustes

Utilizei comandos do terminal Linux para auditar a estrutura atual e realizar as alterações necessárias:

1.  **Auditoria Inicial (`ls -la`):** Inspecionei o diretório `projects` e identifiquei a pasta `drafts`, o arquivo oculto `.project_x.txt` e diversos arquivos do projeto (`project_k.txt`, `project_m.txt`, etc.) com permissões inadequadas[cite: 1].
2.  **Ajuste em Arquivos do Projeto (`chmod o-w`):** Identifiquei que usuários externos ("other") possuíam permissão de escrita no arquivo `project_k.txt`[cite: 1]. Removi o privilégio de edição para manter a conformidade com as diretrizes de segurança[cite: 1].
3.  **Proteção de Arquivos Ocultos e Arquivados (`chmod u-w,g-w,g+r`):** Para o arquivo arquivado `.project_x.txt`, revoguei os direitos de escrita do proprietário e do grupo, garantindo que o conteúdo ficasse restrito à leitura[cite: 1].
4.  **Restrição de Diretórios (`chmod g-x`):** No diretório `drafts`, revoguei as permissões de execução do grupo para isolar e restringir o acesso apenas ao usuário responsável (`researcher2`)[cite: 1].

## Minha Conclusão

Esta atividade reforçou a importância do Princípio do Menor Privilégio (*Least Privilege*) na administração de sistemas de arquivos. A gestão correta das permissões do Linux é a primeira linha de defesa para proteger dados confidenciais contra modificações indevidas ou acessos não autorizados.

**Principais melhorias implementadas:**
*   Remoção de privilégios de escrita de terceiros em arquivos críticos[cite: 1].
*   Bloqueio e blindagem de arquivos ocultos arquivados contra edições[cite: 1].
*   Isolamento de diretórios restritos para usuários autorizados[cite: 1].

> **O que aprendi com isso:** Aprofundei meus conhecimentos sobre a estrutura de permissões no Linux (Owner, Group, Other) e como o uso preciso do comando `chmod` permite manter um ambiente corporativo seguro e em conformidade técnica[cite: 1].

---
*Fique à vontade para explorar os detalhes do projeto e os comandos utilizados disponíveis neste repositório!*
