🔐 Projeto de Segurança: Ataques de Força Bruta com Kali Linux e Medusa

Este repositório documenta um projeto prático desenvolvido para o desafio da DIO – Digital Innovation One, envolvendo a simulação de ataques de força bruta em ambiente completamente controlado.
Foram utilizadas máquinas virtuais, ferramentas de auditoria e aplicações vulneráveis com o objetivo de compreender técnicas ofensivas e reforçar boas práticas de segurança.

 1. Configuração do Ambiente

🔹 Máquinas Utilizadas

Kali Linux — Máquina atacante

Metasploitable 2 — Máquina vulnerável

DVWA (Damn Vulnerable Web Application) — Aplicação web vulnerável

🔹 Configuração da Rede

Modo da rede: Host-Only (VirtualBox)

Garante isolamento e evita qualquer comunicação com a internet.

As máquinas se comunicam apenas entre si e com o host.

🔹 Passos Realizados

Instalação das VMs (Kali Linux e Metasploitable 2).

Criação da rede interna “Host-Only”.

Conexão de ambas as máquinas à mesma rede.

Teste de comunicação:

ping <IP da outra VM>
 2. Ataques Simulados de Força Bruta
🔹 2.1 Força Bruta em FTP (Metasploitable 2)

Objetivo:
Analisar a fragilidade de um serviço FTP sem políticas de bloqueio após múltiplas tentativas de autenticação.

Processo (conceitual):

Identificar o IP do alvo.

Verificar se o serviço FTP estava ativo.

Realizar tentativas automatizadas usando listas simples de usuários e senhas.

Registrar acessos bem-sucedidos.

Resultados:

Credenciais padrão foram aceitas.

Diretórios críticos puderam ser acessados.

🔹 2.2 Automação de Tentativas em Formulário Web (DVWA)

Objetivo:
Demonstrar a fragilidade de um formulário de login sem proteção contra tentativas repetidas.

Processo:

Configuração do DVWA no modo Low Security.

Análise da ausência de validações e limites de tentativas.

Envio de combinações automatizadas de usuário/senha.

Registro do login bem-sucedido.

Resultados:

Acesso obtido com uma senha fraca.

Evidência da necessidade de mecanismos de proteção, como rate limiting e CAPTCHA.

🔹 2.3 Password Spraying em SMB

Objetivo:
Evidenciar como usuários diferentes podem reutilizar senhas fracas em ambientes corporativos.

Processo:

Identificação de usuários ativos no serviço SMB.

Envio de uma única senha para múltiplas contas.

Análise dos acessos autorizados.

Resultados:

Contas comprometidas devido ao uso de senhas repetidas.

Acesso indevido a compartilhamentos SMB.

 3. Documentação do Processo
🔹 Wordlists Utilizadas

Lista simples criada para o projeto (senhas fracas e comuns).

Wordlists padrão do ambiente (ex.: rockyou).

🔹 Tipos de Comandos Executados (descrição ética)

Identificação de portas abertas.

Verificação de serviços e versões.

Automação de tentativas de autenticação.

Validação de respostas dos serviços.

🔹 Resultados Obtidos

FTP com senhas fracas facilmente quebradas.

DVWA sem qualquer bloqueio de tentativas.

SMB com contas reutilizando a mesma senha.

Reflexões:

Falta de políticas de bloqueio facilita ataques.

Serviços antigos sem hardening aumentam a superfície de ataque.

Wordlists simples já podem ser suficientes para comprometer sistemas inseguros.

 4. Objetivos de Aprendizagem

Ao concluir este projeto, foi possível:

Entender na prática como ataques de força bruta funcionam em diferentes serviços (FTP, Web, SMB).

Utilizar ferramentas de auditoria como Kali Linux e Medusa em ambiente controlado.

Documentar processos técnicos com clareza e organização.

Reconhecer vulnerabilidades comuns e compreender sua exploração.

 5. Medidas de Mitigação

Recomendações essenciais para ambientes reais:

Uso de senhas fortes e únicas.

Bloqueio de tentativas após falhas sucessivas.

Implementação de MFA/2FA.

Hardening dos serviços expostos.

Monitoramento contínuo de logs e acessos suspeitos.

Redução da superfície de ataque desativando serviços desnecessários.

 6. Tecnologias e Ferramentas

Kali Linux

Medusa

VirtualBox

Metasploitable 2

DVWA

Wordlists personalizadas e listas padrão (rockyou.txt)

 7. Autora

Projeto desenvolvido por Ana Paula Deon, como parte do desafio da DIO – Digital Innovation One.

📌 Este repositório tem finalidade exclusivamente educacional e foi realizado em ambiente seguro e isolado.
