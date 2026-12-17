# 🎄 Amigo Secreto — App Web

Aplicação web responsiva e instalável (PWA) para organização de **Amigo Secreto**, desenvolvida com foco em simplicidade para os participantes e segurança nas regras do sorteio.

## ✨ Funcionalidades
- **Entrada direta por link:** participantes entram no grupo automaticamente pelo link de convite, direto na tela de cadastro.
- **Lista de desejos flexível:** 2 a 3 sugestões de presentes por pessoa, com **link opcional** (ideal para Pix, dinheiro ou itens físicos).
- **Regras familiares no sorteio:** impede que cônjuges se tirem e permite vínculos de pais/filhos (com acesso parental liberado para crianças menores de 10 anos).
- **Privacidade:** geração automática de **ID Único** (`#AS-XXXX`) + senha escolhida pelo próprio participante.
- **Integração com WhatsApp:** convites pré-sorteio e notificações individuais ou gerais pós-sorteio.
- **Gestão do grupo:** exclusão e realização do sorteio protegidos por senha de administrador (dono do grupo).
- **Sincronização em tempo real:** integração com **Firebase (Firestore + Auth Anônimo)** com fallback local via URL.

## 🛠️ Tecnologias
- HTML5, CSS3 e JavaScript (ES6 Modules)
- Firebase SDK v11 (Firestore & Authentication)
- Suporte a PWA (instalável no Android e iOS)
- Hospedagem via Netlify
