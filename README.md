# Auditoria de autenticação: força bruta, password spraying e mitigação

**Projeto adaptado — Bootcamp DIO + Santander | Cibersegurança e IA**

## Resumo
Este projeto estuda ataques de tentativas repetidas de autenticação em FTP, SMB e aplicações web, com foco em prevenção. Para evitar instalação de máquinas virtuais e atender à restrição de prazo, a demonstração prática roda localmente no navegador, em HTML e JavaScript, sem Python, servidor ou dependências externas.

**Limitação metodológica:** a demonstração ilustra contador de falhas e bloqueio temporário. Ela não testa Medusa, FTP, SMB ou DVWA e não comprova vulnerabilidades nesses serviços. Esses cenários são análises documentais. Não declare testes reais como executados.

## Objetivos
- Explicar força bruta, ataque de dicionário e password spraying.
- Analisar riscos em FTP, SMB e formulários web.
- Demonstrar localmente contagem de falhas e bloqueio temporário.
- Relacionar os conceitos a recomendações defensivas.
- Documentar fontes, resultados e limitações.

## Como executar
1. Extraia o ZIP.
2. Abra `demo/index.html` com Edge, Chrome ou Firefox.
3. Use a credencial fictícia exibida na própria página.
4. Faça cinco tentativas incorretas para observar o bloqueio por 30 segundos.
5. Teste o acesso correto e o botão de reinicialização.
6. Registre o que observou em `evidencias/RESULTADOS.md`.

A demonstração é client-side. Portanto, o bloqueio é didático e pode ser contornado por alguém que controle o navegador. Em produção, validação, limitação e registros devem ocorrer no servidor.

## Conceitos
- **Força bruta:** tentativa sistemática de combinações de credenciais.
- **Ataque de dicionário:** tentativa com uma lista de senhas prováveis.
- **Password spraying:** tentativa de uma ou poucas senhas contra várias contas. A detecção deve correlacionar contas, origem, tempo e contexto.

## Análise dos cenários
### FTP
FTP tradicional não protege credenciais em trânsito. Avalie se o serviço é necessário; prefira SFTP ou FTPS corretamente configurado, restrinja o acesso por firewall e monitore autenticações. **Não foi executado teste FTP nem Medusa neste projeto.**

### SMB
Restrinja portas 139/445 às redes necessárias, desabilite SMBv1, limite privilégios, restrinja enumeração anônima e monitore falhas. **Não foi executada enumeração nem password spraying em SMB.**

### Web / DVWA
DVWA é uma aplicação intencionalmente vulnerável para treinamento e deve permanecer isolada. Avalie limitação de tentativas, respostas de login, sessão e registros. **DVWA não foi instalado nem testado neste projeto.**

## Demonstração local
A página inclui uma conta fictícia, contador de falhas, bloqueio temporário após cinco erros e registro visual. Credencial de demonstração: usuário `aluno`; senha `Treino!2026`. Não reutilize essa senha em serviços reais.

A página não envia dados pela rede. Não armazena credenciais reais. O controle no navegador é apenas ilustrativo: uma aplicação real deve validar no servidor, armazenar senhas com hash apropriado e monitorar eventos.

## Mitigações
- MFA sempre que possível.
- Rate limiting e atrasos progressivos no servidor.
- Detecção de password spraying correlacionando contas, origem e tempo.
- Senhas longas e bloqueio de senhas comprometidas.
- Respostas de login que não revelem se uma conta existe.
- Monitoramento e alertas para padrões anormais.
- Segmentação de rede e restrição de serviços desnecessários.
- Política de bloqueio equilibrada para evitar negação de serviço contra usuários legítimos.

## Referências
- DIO — [Slides da aula Medusa e Kali Linux](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- Kali Linux — [Medusa](https://www.kali.org/tools/medusa/)
- Rapid7 — [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/)
- DVWA — [Projeto oficial](https://github.com/digininja/DVWA)
- OWASP — [Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- OWASP — [Credential Stuffing Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
- Microsoft Learn — [SMB security](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-security)
- Nmap — [Manual oficial](https://nmap.org/book/man.html)
- GitHub — [Criar repositório](https://docs.github.com/pt/repositories/creating-and-managing-repositories/quickstart-for-repositories)
- GitHub — [Adicionar arquivos pelo navegador](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

**Status:** demonstração local preparada. FTP, SMB, Medusa, DVWA, Kali e Metasploitable 2 não foram executados/utilizados.
