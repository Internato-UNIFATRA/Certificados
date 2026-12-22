# Portal de Validação de Certificados — Internato Médico UNIFATRA

Este repositório hospeda o portal estático de verificação de autenticidade dos certificados e declarações emitidos pela **Coordenação do Internato Médico — Curso de Medicina do Centro Universitário UNIFATRA**.

## Privacidade e Segurança (LGPD)
- Nenhum dado pessoal fica exposto em texto claro ou em lista pública.
- Cada registro em `dados/` é armazenado **criptografado com AES-256-GCM**, usando chave derivada exclusivamente do código de autenticidade impresso no documento e no QR Code.
- A descriptografia acontece localmente no navegador de quem possui o código completo.
- CPFs são sempre exibidos de forma mascarada (`***.XXX.XXX-**`).
