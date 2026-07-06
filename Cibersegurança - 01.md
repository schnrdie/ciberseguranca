# Fundamentos Gerais de Cibersegurança
## A tríade CIA
A base de tudo em segurança da informação. Toda decisão de segurança gira em torno de proteger um (ou mais) desses pilares.
1. Confidentiality (Confidencialidade): Só quem tem permissão acessa X dado. Vazamento de dados é uma violação desse pilar.
2. Integrity (Integridade): O dado não foi alternado sem permissão. Ataque MITM alterado é um exemplo de violação desse pilar.
3. Availability (Disponibilidade): O dado está disponível quando preciso. Ataque DDoS é um exemplo de violação desse pilar.
# Vulnerabilidade, Ameaça e Risco
1. Vulnerabilidade: uma falha ou fraqueza (senha fraca, software desatualizado, etc)
2. Ameaça: quem ou o que pode explorar essa vulnerabilidade.
3. Risco: a probabilidade, êxito e impacto da ameaça.
# Tipos Fundamentais de Ataque
- Malware: software malicioso. Pode ser um vírus, worm, ransomware, trojan, etc.
- Social Engineering: Engenharia social, manipulação. Phishing, pretexting, etc.
- Network Attacks: Exploração de protocolo/infra. DDoS, MITM.
- Application Attacks: Exploração de software/web. SQL Injection, XSS.
- Credential Attacks: Brute Force, Credential Stuffing.
# AAA - Authentication, Authorization, Accounting
- Authentication: provar quem você é (senha, MFA, etc)
- Authorization: o que tem permissão de fazer depois de autenticado, funções do usuário.
- Accounting: registro do que foi feito (logs).
# Criptografia
- Criptografia simétrica: mesma chave cifra e decifra (rápido, usado em volume de dados).
- Criptografia assimétrica: chave pública e privada (mais lenta, usada em troca de chave e assinatura - RSA)
- Hashing: "impressão digital" do dado.
- TLS: combina os três: assimétrica pra negociar, simétrica pra trafegar e hash pra integridade.