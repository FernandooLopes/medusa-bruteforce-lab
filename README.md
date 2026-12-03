# 🔐 Força Bruta com Medusa e Kali Linux

Laboratório de auditoria de segurança em ambiente controlado (Kali Linux + Metasploitable 2, rede host-only no VirtualBox). Alvos propositalmente vulneráveis. Fins exclusivamente educacionais.

- Kali Linux (atacante): `192.168.56.102`
- Metasploitable 2 (alvo): `192.168.56.101`

## Estrutura

| Pasta | Cenário |
|---|---|
| [`images/ftp/`](images/ftp/) | Reconhecimento (ip a, ping, nmap) + força bruta em FTP |
| [`images/dvwa/`](images/dvwa/) | Automação de tentativas no formulário de login web |
| [`images/nmb/`](images/nmb/) | Ambiente corporativo mal configurado: enumeração de usuários (enum4linux) + password spraying em SMB |
| `usuarios.txt` / `senhas.txt` | Wordlists usadas em todos os cenários |

Cada pasta tem seu próprio README com comando, resultado real e print.

## Resultado resumido

- **FTP** → comprometido: `msfadmin / msfadmin`
- **SMB** → comprometido via password spraying: `msfadmin / msfadmin`
- **DVWA** → ataque com `-M http` gerou falso positivo (SUCCESS) em 100% das combinações testadas

## Mitigações

- Eliminar credenciais padrão e exigir senhas fortes (o `msfadmin/msfadmin` reutilizado em FTP e SMB é o problema central aqui).
- Bloqueio de conta (lockout) e rate limiting.
- MFA — mesmo com a senha certa, não entra.
- **FTP:** trocar por SFTP/FTPS (FTP trafega credenciais em texto puro).
- **Web:** CAPTCHA, mensagem de erro genérica, token anti-CSRF.
- **SMB:** desabilitar SMBv1 e null sessions (foi o que permitiu a enumeração sem autenticação), lockout policy, segmentação de rede.
- fail2ban / SIEM para banir IPs com excesso de tentativas de login.

## Conclusão

FTP e SMB caíram pela mesma causa: credencial padrão nunca trocada. No SMB usei password spraying (1 senha × N usuários) para não disparar lockout, diferente da força bruta clássica aplicada no FTP. No DVWA, o módulo `http` do Medusa não interpretou os parâmetros do formulário corretamente e reportou sucesso em todas as combinações — um lembrete prático de que validar o resultado de uma ferramenta automatizada é tão importante quanto rodá-la.

## Referências

[Kali Linux](https://www.kali.org) · [DVWA](https://github.com/digininja/DVWA) · [Medusa](http://foofus.net/goons/jmk/medusa/medusa.html) · [Nmap](https://nmap.org/book/)
