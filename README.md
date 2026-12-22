# Portal de Validação de Certificados — Internato Médico UNIFATRA

Este repositório hospeda o portal estático de verificação de autenticidade dos certificados e declarações emitidos pela **Coordenação do Internato Médico — Curso de Medicina do Centro Universitário UNIFATRA**.

## Privacidade e Segurança (LGPD — Art. 6º, III)
- Nenhum dado pessoal fica exposto em texto claro ou em lista pública.
- Os códigos de autenticidade possuem **80 bits de entropia** (`UNIFATRA-YYYY-XXXX-XXXX-XXXX-XXXX`).
- Cada registro em `dados/` é armazenado **criptografado com AES-256-GCM**, com identificador e chave derivados via **PBKDF2-SHA256 (150.000 iterações)** a partir do código completo.
- **Nenhum CPF** (nem mascarado) é armazenado neste portal público — o CPF consta apenas no PDF emitido e no registro interno da Coordenação.
- A descriptografia acontece localmente no navegador de quem possui o código completo ou escaneia o QR Code.
